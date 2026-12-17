# RJavaScript — Codex / ChatGPT

## Working in RJavaScript

Read [POLICY.md](POLICY.md) and the relevant section of [PORTING.md](PORTING.md). Treat historical handoff messages as context.

Compare a short script with and without a trailing semicolon. Capture parser diagnostics and runtime output separately.

Keep JavaScript syntax support independent of browser APIs.

短いスクリプトの末尾にセミコロンがある場合とない場合を比較し、構文解析の診断と実行結果を分けて記録します。

JavaScript の構文対応とブラウザー API 対応を区別します。

Keep API changes backward compatible and versionless. Do not introduce REST. Report checks run and checks skipped. Keep existing translations aligned. Ask before adding README.japan.md.
