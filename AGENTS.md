# RCSS — Codex / ChatGPT

## Working in RCSS

Read [POLICY.md](POLICY.md) and the relevant section of [PORTING.md](PORTING.md). Treat historical handoff messages as context.

Parse a rule with duplicate declarations. Compare declaration order and errors before checking the computed style in a browser.

Report parsing and browser layout coverage separately.

同じプロパティを複数回宣言した規則を解析します。宣言順とエラーを比較してからブラウザーの計算済みスタイルを確認します。

構文解析とブラウザーのレイアウトの検証範囲を区別します。

Keep API changes backward compatible and versionless. Do not introduce REST. Report checks run and checks skipped. Keep existing translations aligned. Ask before adding README.japan.md.

## RCSS — proposal review / 設計案の確認

Check style leakage, missing dynamic classes and compressed CSS size before selecting a default.

スタイルの漏れ、動的クラスの欠落、圧縮後の CSS サイズを調べてから標準方式を決めます。

Check [PORTING.md](PORTING.md) and [POLICY.md](POLICY.md). Keep proposals separate from measured results. / 設計案と実測結果を区別します。 Maintain existing README translations together. / 既存の各言語版 README を同期します。

[Reaxt](https://github.com/aon-co-jp/Reaxt/blob/main/HYBRID.md) · [Rnpm](https://github.com/aon-co-jp/Rnpm)

## Open choice / 未決の選択肢

Compare a single approach with a hybrid and selective reuse. Explain the added maintenance cost for solo and team projects. Keep the following trial provisional. / 単独採用、併用、長所だけを取り入れる案を比較し、個人・チーム別に保守負担を示します。以下は未決の試行案です。

Trial utilities for layout and scoped rules for custom motion. Compare compressed size and visual regressions.

配置はユーティリティ、固有の動きはスコープ付きで試し、圧縮サイズと表示崩れを比較します。
