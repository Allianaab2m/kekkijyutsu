# kekkijyutsu

[Blood](https://github.com/anomalyco/blood) のパッケージ集．1 フォルダが 1 パッケージ．

```sh
blood pkg add github:Allianaab2m/kekkijyutsu@TAG --path snapshot
```

| パッケージ | 中身 |
|---|---|
| `snapshot` | insta の `.snap` を読んで比べる snapshot テスト，fixture の場所探し |
| `cmark` | Markdown を HTML にする．`pulldown-cmark` 0.13 と同じ HTML を出す |
| `cst` | 言語に依存しない具象構文木（arena と index の handle．Rust の `rowan` 相当） |
| `rsfmt` | Rust の `{:?}`，`escape_debug`，Unicode の空白判定と同じ文字列を作る |
| `unify` | 値つき union-find．snapshot と rollback つき（Rust の `ena` 相当） |
| `fxmap` | Rust の `FxHashMap`／`FxHashSet`（rustc-hash 2.1 と hashbrown 0.17，aarch64）と同じ反復順を持つ map と set |
| `line_index` | バイトオフセットと行・列の変換．UTF-16／UTF-32 の列にも対応（`line-index` 相当） |
| `unicode_width` | 端末での表示幅（`unicode-width` 0.2.2，Unicode 17 と同じ答え） |
| `lsp` | Language Server Protocol の型，`Content-Length` の framing，サーバーのループ（`lsp-types` と `lsp-server` と同じ wire format） |
| `pretty` | Wadler 系の pretty printer．`pretty` 0.12 と同じレイアウトを選ぶ |
| `diag` | ソースつき診断の描画．`ariadne` 0.6 と同じ文字列を出す（色ありと色なしの両方） |
| `wasm` | WebAssembly のエンコーダー，リーダー，検証器（`wasm-encoder` とバイト単位で同じ出力，`wasmparser` と同じエラー） |

Emela の Blood 移植（emela-lang/emela の `experimental/bloody-emela` ブランチの `bloody/pkg/`）で育てたものを `git subtree split` で取り込んでいる．パッケージ本体はそちらで直してから取り込む．このリポジトリで直接直すのはルートのファイル（この README，`workspace.blood`）だけ．
