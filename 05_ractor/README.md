# 05. Ractor - Rubyの並列実行モデル

## 概要

Ractor（Ruby Actor）はRuby 3.0で導入された並列実行のための機構です。従来のThreadモデルではGVL（Global VM
Lock）により真の並列実行が制限されていましたが、RactorはこのRuby制約を打破し、マルチコアCPUの性能を最大限に活用できます。

## GIL/GVLの制限とRactorの必要性

### GVL（Global VM Lock）とは

Ruby（CRuby/MRI）にはGVL（旧称GIL: Global Interpreter
Lock）が存在します。これは同時に1つのスレッドしかRubyコードを実行できないようにするロック機構です。

```text

┌─────────────────────────────────────────────┐
│              Rubyプロセス                     │
│                                              │
│  ┌──────┐  ┌──────┐  ┌──────┐               │
│  │Thread│  │Thread│  │Thread│   ← 複数存在   │
│  │  1   │  │  2   │  │  3   │               │
│  └──┬───┘  └──┬───┘  └──┬───┘               │
│     │         │         │                    │
│     └────┬────┘─────────┘                    │
│          ▼                                   │
│    ┌──────────┐                              │
│    │   GVL    │  ← 同時に1つのThreadのみ通過  │
│    └──────────┘                              │
│                                              │
└─────────────────────────────────────────────┘

```

### GVLの影響

| 処理タイプ | GVLの影響 | Thread並列化の効果
| ----------- | ---------- | ------------------
| CPU-bound（計算処理） | 常にGVLを保持 | 効果なし（逐次実行と同等）
| I/O-bound（ネットワーク・ファイル） | I/O待ち中はGVL解放 | 効果あり
| C拡張（ネイティブコード） | 実装依存でGVL解放可 | 実装による

### Ractorが解決する問題

Ractorは各インスタンスが独自のGVLを持つため、複数のRactorが真に並列に実行できます。

```text

┌──────────────────────────────────────────────────────────┐
│                 Rubyプロセス（メモリ空間は共有）              │
│                                                           │
│  ┌─────────────────┐    ┌─────────────────┐               │
│  │   Ractor 1      │    │   Ractor 2      │               │
│  │  ┌───────────┐  │    │  ┌───────────┐  │               │
│  │  │   GVL 1   │  │    │  │   GVL 2   │  │  ← 独立      │
│  │  └───────────┘  │    │  └───────────┘  │               │
│  │  Ractor固有の    │    │  Ractor固有の    │               │
│  │  オブジェクトテーブル │    │  オブジェクトテーブル │               │
│  └─────────────────┘    └─────────────────┘               │
│         ↕ メッセージパッシング(send/Port)                    │
│         ↕ shareableオブジェクトのみ参照共有可能                │
└──────────────────────────────────────────────────────────┘

```

注意: Ractorは**同一プロセス内で動作**します。OSプロセスのような独立した仮想メモリ空間を持つわけではなく、プロセスのメモリは共有されています。Ractor間で分離されているのは「どのオブジェクトに到達できるか（オブジェクトの可視性）」であり、shareableオブジェクト（深くfrozenな値、Class、Module、Ractorオブジェクト自体、`Ractor.make_shareable`で変換した値など）は複数Ractorから直接参照できます。それ以外のオブジェクトはcopy/moveでメッセージとしてやり取りします。

## Ractorが有効なケース

### 適しているケース

1. CPU-bound処理の並列化

   - 大量の数値計算（暗号処理、画像処理、データ変換）
   - 素数判定、フィボナッチ計算などの数学的処理
   - JSON/XMLの大量パース処理

2. Fan-out/Fan-inパターン

   - 独立した計算タスクを複数ワーカーに分散します
   - MapReduceスタイルのデータ処理に使います

3. パイプライン処理

   - データ変換の各ステージを独立したRactorとして構築します
   - ストリーム処理パターンに使います

### 適さないケース

1. I/O-bound処理にはThreadで十分です
2. 共有状態が多い処理はRactorの分離ルールと相性が悪いです
3. 既存ライブラリに依存する処理は多くのgemがRactor非対応です

## Thread / Ractor / Processの比較

| 特性 | Thread | Ractor | Process
| ------ | -------- | -------- | ---------
| メモリ空間 | 共有 | 分離（メッセージパッシング） | 完全分離
| GVL | 共有（1つ） | 各Ractor独立 | 各Process独立
| CPU並列実行 | 不可（CRuby） | 可能 | 可能
| I/O並列実行 | 可能 | 可能 | 可能
| 通信コスト | 低（共有メモリ） | 中（コピー/移動） | 高（IPC）
| 生成コスト | 低 | 中 | 高
| データ競合リスク | 高（要Mutex） | なし（設計で排除） | なし
| デバッグ容易性 | 難（競合状態） | 中（分離保証） | 易（独立性）
| ライブラリ互換性 | 高 | 低（experimental） | 高
| 適用シーン | I/O多重化 | CPU-bound並列化 | プロセス分離

## 通信パターン

### Push型（send/receive）

外部からRactorにデータを送り込むパターンです。プロデューサー・コンシューマーモデルに適しています。

```ruby

ractor = Ractor.new do
  msg = Ractor.receive  # メッセージを待ち受ける
  "処理結果: #{msg}"
end

ractor.send("データ")   # メッセージを送信
result = ractor.value    # ブロックの戻り値を取得
```

### Pull型（Ractor::Port）

Ractorが結果を公開し、外部から取り出すパターンです。ジェネレーターパターンに適しています。

```ruby
port = Ractor::Port.new

Ractor.new(port) do |out|
  out << "結果1"
  out << "結果2"
end

first = port.receive   # "結果1"
second = port.receive  # "結果2"
```

`Port#receive`を呼べるのは、そのPortを作成したRactorだけです。複数のRactorの終了を待つときは、`Ractor.select`にRactorまたはPortを渡します。Ractorを渡すと、終了したRactorと`Ractor#value`の値を返します。

### Ruby 3.xからの変更

Ruby 3.xのPull型は`Ractor.yield`と`Ractor#take`でした。Ruby 4.0ではこれらと`Ractor#close_incoming`、`Ractor#close_outgoing`が削除され、`Ractor::Port`と`Ractor#value`、`Ractor#join`に置き換わりました。

| 3.x | 4.0 |
| ---- | ---- |
| `Ractor.yield(x)` | `port << x`（Portは引数で渡します） |
| `ractor.take`（yieldされた値） | `port.receive` |
| `ractor.take`（ブロックの戻り値） | `ractor.value` |
| `Ractor.select`にRactor以外を渡す | RactorとPortだけを渡せます |

## 分離ルールと共有可能オブジェクト

### 共有可能（Shareable）なオブジェクト

- 数値（Integer, Float, Rational, Complex）
- Symbol
- true, false, nil
- Frozen文字列
- Frozen配列・ハッシュ（要素もすべてshareable）
- Ractorオブジェクト自体
- `Ractor.make_shareable`で変換されたオブジェクト

### 通信時のセマンティクス

| 方式 | 動作 | 用途
| ------ | ------ | ------
| コピー（デフォルト） | ディープコピーを作成 | 安全だがメモリ・速度コストがあります
| 移動（`move: true`） | 所有権を移転し、元はアクセス不可になります | 大きなオブジェクトの効率的な受け渡しに使います
| 共有（shareableオブジェクト） | 参照を共有します | immutableデータの効率的な共有に使います

## プロダクション利用の現状

### ステータス

RactorはRuby 4.1でもexperimental（実験的）です。APIは今後のバージョンで変わる可能性があります。`Ractor.new`が出していた`Ractor API is experimental`の警告は、Ruby 4.1でなくなりました。

### Ruby 4.1での変更

- GCがRactorごとに動きます。通常のGCはほかのRactorを止めないため、オブジェクトを多く作る処理も並列度に応じて速くなります。引数なしの`GC.start`、shareableなオブジェクトの増加、終了したRactorのヒープの回収では、すべてのRactorが止まります
- shareableな値のクラス変数は、メイン以外のRactorからも読めます。書き込みと、shareableでない値の読み取りは、そのクラスを作ったRactorのほかでは`Ractor::IsolationError`になります
- `Ractor#value`で値を受け取れるのは1回だけです。2回目は`Ractor::Error`になります
- クラスを変更できるのは、そのクラスを作ったRactorだけです。ほかのRactorから変更すると`Ractor::IsolationError`になります
- `Ractor#monitor`が送る値は、`:exited`から`[ractor, :exited]`に変わりました
- メイン以外のRactorを長く動かしてGCが多いときは、環境変数`RUBY_GC_RACTOR_HEAP_INIT_BYTES`でヒープの初期サイズを上げられます。既定は256KBです。メインRactorのヒープは`RUBY_GC_HEAP_INIT_BYTES`で決まります

### プロダクション利用の課題

1. gem互換性の不足

   - 多くのgemがRactorに対応していません
   - グローバル変数を使用するgemや、メインRactorで作ったクラスのクラス変数を書き換えるgemはRactor内で動作しません
   - ActiveRecord等のRailsコンポーネントはRactor非対応です

2. APIの安定性

   - 今後のバージョンでAPI変更の可能性があります
   - エラーメッセージやエラークラスが変更される可能性があります

3. デバッグツールの不足

   - Ractor対応のデバッガやプロファイラがまだ発展途上です
   - スタックトレースの解読が困難な場合があります

4. パフォーマンス特性

   - オブジェクトのコピーコストが無視できない場合があります
   - Ractor生成コストがThreadより高いです
   - 小さなタスクでは並列化のオーバーヘッドが利点を上回ります

### 推奨される利用方針

- 学習・実験目的: 積極的に活用し、並列プログラミングの概念を理解します
- 社内ツール・バッチ処理: 限定的な範囲で試験的に導入できます
- 本番Webアプリケーション: 現時点では慎重に判断してください。Railsとの統合はまだ現実的ではありません
- CPU-bound特化のマイクロサービス: 最も適した利用シーンです

## 実行方法

```bash

# テストの実行

bundle exec rspec 05_ractor/ractor_spec.rb

# 個別のテスト実行

bundle exec rspec 05_ractor/ractor_spec.rb --format documentation

```

## 参考資料

- [Ruby公式ドキュメント - Ractor](https://docs.ruby-lang.org/en/master/ractor_md.html)
- [Ruby
  3.0リリースノート](https://www.ruby-lang.org/ja/news/2020/12/25/ruby-3-0-0-released/)
- [Koichi Sasada -
  Ractor設計ドキュメント](https://github.com/ruby/ruby/blob/master/doc/ractor.md)
