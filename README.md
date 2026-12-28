# Quantelia

日本語 | [English](README.en.md)

Quanteliaは、[Cerune](https://github.com/Cerune-Lang/Cerune)向けの実験的な汎用数値計算ライブラリです。

**Numerical computing you can observe.**

計算結果だけでなく、計算の規則・数値的な挙動・実行経路を理解し、検証できることを目指します。

現在は初期開発段階です。小さなTensor表現から始め、基本演算・線形代数・統計処理を段階的に追加します。

## 設計原則

### 汎用性と独立性

Quanteliaは機械学習専用ではありません。[Nerune](https://github.com/Cerune-Lang/Nerune)などから利用できますが、Neruneの存在や型・学習処理・依存関係を知りません。

ニューラルネットワーク、Autograd、Optimizer、学習ループはQuanteliaの責務に含めません。

### 観測可能な数値計算

- 入力・出力の型、shape、演算の規則を明確にします。
- 浮動小数点の丸め、演算順序、誤差、境界条件を検証できるようにします。
- 同じソースについて、Ceruneが提供するIR・VM・生成経路と照合できる小さな例を用意します。
- 観測の有無によって計算の意味を変えず、観測と計算への介入を分けます。

### 計算と計測の分離

Quanteliaは数値演算とその契約を提供します。

実行時間、繰り返し計測、バックエンド間の性能・結果比較は、必要に応じてCeruneの実行基盤や[Whitebase](https://github.com/Hokutaka/Whitebase)などの外部ツールで扱います。時間計測や特定の実行バックエンドはQuanteliaの必須依存としません。

### 小さく段階的に

実装済みの範囲、未実装の機能、将来の構想を明確に区別します。演算を追加するときは、期待結果・失敗条件・可能な実行経路での比較を一組として確認します。

## 現在の範囲

`f32` / `f64` の一次元データ配列とshapeによるTensor表現に加え、回復可能なshape検証と観測可能な数値計算プリミティブを実装しています。APIと内部表現は実験段階で変更される可能性があります。

実装済み:

- `src/shape.ceru`: 負の次元、要素数の上限超過、データ長の不一致を知らせる `ShapeCheck`
- `src/tensor_f32.ceru` / `src/tensor_f64.ceru`: `TensorF32` / `TensorF64` と入口での `validate`
- `src/linalg.ceru`: 決定論的ループ順による `f64` ノルム・内積・行ノルム・アフィン行列ベクトル積・行列積
- `src/interval.ceru`: 対称超立方体 $[-R, R]^d$ 上のアフィン区間境界と多段ボックス区間伝播
- `src/error_tier.ceru`: IEEE 754 `f64` 誤差階層分類（`ExactZero` / `MachinePrecision` / `WithinTolerance` / `ExceedsTolerance`）

今後の候補:

- 要素ごとの四則演算・集約
- 線形連立方程式ソルバ
- 基本統計
- 数値的な挙動の追加検証例

Tensorの所有・値コピー・評価順・停止の意味はCeruneの言語仕様に従います。

## Tensor の要素数を確かめる

`from_data` にデータと各軸の長さを渡して Tensor を作り、`validate` で確かめます。たとえば 2 行 3 列の表なら `shape` は `[2, 3]` です。データが 6 個なら `Valid{numel: 6}`、5 個なら `LengthMismatch{expected: 6, actual: 5}` が返ります。

[大きな次元を試す例](examples/shape_limits.ceru)では、`[4611686018427387904, 2]` の積が `i64` の上限を 1 超えます。新しい `ProductOverflow` は、軸番号（0 始まり）、掛ける直前の積、その軸の長さを返します。`ShapeCheck` を `match` で列挙している場合は、この分岐を追加してください。

`numel` は検証済みの Tensor に使います。入力を受け取ったときは、[検証の順序と結果](docs/design/architecture.ja.md)を参考に `validate` が返す `Valid` から要素数を読み取れます。

## 小さな値と大きな値で長さを測る

`l2_norm_f64` でベクトルの長さを求めます。たとえば `[3e-200, 4e-200]` の長さは約 `5e-200` です。最初に各成分を最大の絶対値で割ると、二乗したときに両方がゼロになるのを防げます。[試験例と計算手順](docs/design/observability.ja.md)では、行列の1行にも同じ計算を適用します。

## 試す

Ceruneをインストールしたうえで、リポジトリのルートから実行します。各例は `run` / `run-mir` / `run-mir --ssa` / `run-vm` の 4 実行経路で同一出力を確認できます。

```sh
cerune check examples/basic_tensor.ceru
cerune run examples/basic_tensor.ceru
cerune run examples/shape_limits.ceru
cerune run examples/norm_limits.ceru
cerune check examples/observable_numerics.ceru
cerune run examples/observable_numerics.ceru
cerune run-mir examples/observable_numerics.ceru --ssa
cerune run-vm examples/observable_numerics.ceru
```

## 関連プロジェクト

- [Cerune](https://github.com/Cerune-Lang/Cerune): 言語・型・中間表現・実行経路
- [Nerune](https://github.com/Cerune-Lang/Nerune): Quanteliaを利用できる機械学習ライブラリ
- [Whitebase](https://github.com/Hokutaka/Whitebase): 計測・比較・検証
- [Tint*](https://github.com/Cerune-Lang/Tint-St): コンパイル過程の観測

## 名前

Quanteliaは、数量・定量を表す「Quant」と椿の「Camellia」を組み合わせた造語です。

## License

MIT License
