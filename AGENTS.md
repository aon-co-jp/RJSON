# RJSON — Codex / ChatGPT

## RJSON — proposal review / 設計案の確認

Test a literal `</script>`, invalid UTF-8 and truncated input. Keep tokens and raw struct padding out of serialized data.

文字列 `</script>`、不正な UTF-8、途中で切れた入力を試します。トークンと構造体のパディングを直列化しません。

Check [PORTING.md](PORTING.md) and [POLICY.md](POLICY.md). Keep proposals separate from measured results. / 設計案と実測結果を区別します。 Maintain existing README translations together. / 既存の各言語版 README を同期します。

[Reaxt](https://github.com/aon-co-jp/Reaxt/blob/main/HYBRID.md) · [Rnpm](https://github.com/aon-co-jp/Rnpm) · [RStd](https://github.com/aon-co-jp/RStd/blob/main/MEMORY.md)

## Open choice / 未決の選択肢

Compare a single approach with a hybrid and selective reuse. Explain the added maintenance cost for solo and team projects. Keep the following trial provisional. / 単独採用、併用、長所だけを取り入れる案を比較し、個人・チーム別に保守負担を示します。以下は未決の試行案です。

Compare peak memory and throughput. Borrow within a request and copy only fields retained beyond it.

最大メモリ量と処理量を比較し、リクエスト内は借用、それ以降も保持する項目だけコピーする案を試します。
