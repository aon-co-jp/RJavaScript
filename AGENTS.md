# RJavaScript — Codex / ChatGPT

## Working in RJavaScript

Read [POLICY.md](POLICY.md) and the relevant section of [PORTING.md](PORTING.md). Treat historical handoff messages as context.

Compare a short script with and without a trailing semicolon. Capture parser diagnostics and runtime output separately.

Keep JavaScript syntax support independent of browser APIs.

短いスクリプトの末尾にセミコロンがある場合とない場合を比較し、構文解析の診断と実行結果を分けて記録します。

JavaScript の構文対応とブラウザー API 対応を区別します。

Keep API changes backward compatible and versionless. Do not introduce REST. Report checks run and checks skipped. Keep existing translations aligned. Ask before adding README.japan.md.

## RJavaScript — proposal review / 設計案の確認

Verify that mounting twice after disposal leaves only one listener. Flag browser-only dependencies.

破棄と再配置を繰り返した後もリスナーが1つだけ残ることを確認し、ブラウザー専用依存を明記します。

Check [PORTING.md](PORTING.md) and [POLICY.md](POLICY.md). Keep proposals separate from measured results. / 設計案と実測結果を区別します。 Maintain existing README translations together. / 既存の各言語版 README を同期します。

[Reaxt](https://github.com/aon-co-jp/Reaxt/blob/main/HYBRID.md) · [Rnpm](https://github.com/aon-co-jp/Rnpm)
