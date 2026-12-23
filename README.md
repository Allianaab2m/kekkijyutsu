# kekkijyutsu

[Blood](https://github.com/anomalyco/blood) のパッケージ集．1 フォルダが 1 パッケージ．

```sh
blood pkg add github:Allianaab2m/kekkijyutsu@TAG --path snapshot
```

| パッケージ | 中身 |
|---|---|
| `snapshot` | insta の `.snap` を読んで比べる snapshot テスト |

Emela の Blood 移植（emela-lang/emela の `experimental/bloody-emela` ブランチの `bloody/pkg/`）で育てたものを `git subtree split` で取り込んでいる．パッケージ本体はそちらで直してから取り込む．このリポジトリで直接直すのはルートのファイル（この README，`workspace.blood`）だけ．
