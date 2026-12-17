# RCSS — Codex / ChatGPT

## Working in RCSS

Read [POLICY.md](POLICY.md) and the relevant section of [PORTING.md](PORTING.md). Treat historical handoff messages as context.

Parse a rule with duplicate declarations. Compare declaration order and errors before checking the computed style in a browser.

Report parsing and browser layout coverage separately.

同じプロパティを複数回宣言した規則を解析します。宣言順とエラーを比較してからブラウザーの計算済みスタイルを確認します。

構文解析とブラウザーのレイアウトの検証範囲を区別します。

Keep API changes backward compatible and versionless. Do not introduce REST. Report checks run and checks skipped. Keep existing translations aligned. Ask before adding README.japan.md.
