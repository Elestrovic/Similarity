# Similarity ドキュメント

更新: 2026-12-01

| 現行資料 | 内容 |
| --- | --- |
| [language-design.md](language-design.md) | 階層番号構文、変数、構造体、関数、ポインタ |
| [memory-management.md](memory-management.md) | 固定長・可変長配置、allocate / release / size、Echoの安全性 |
| [old/](old/) | 以前の資料を原文のまま保存したアーカイブ |

現在の検討箇所: **PTR-010-02 — Use After Free**。メモリの配置方式は現行方針を維持し、Echoの安全性検査方法を研究する。

確定・方針合意・構文案・未決定を区別する。設計上の合意は実装や性能・安全性証明の完了を意味しない。

旧資料は2026-10-31以前の状態のまま保存。旧索引: [old/README.md](old/README.md)。旧コンパイラ状況・セルフホスティング計画も履歴として保存し、旧構文や旧アーキテクチャを現行に自動適用しない。

今回の更新はGitHubのドキュメントのみ。Codebergやコンパイラ実装には変更を加えない。
