# Similarity

Similarityは、**安全性・速度・シンプルさを同時に高い水準へ近づける**ことを目指す、研究段階のシステムプログラミング言語です。

**No GC · No Ownership · No Compiler Guessing · No C/C++ dependency（研究目標）**

- GCやRust方式の所有権規則を前提とせず、安全性検査を研究します。
- 型を明示し、コンパイラが曖昧な意味を独断で決定することを避けます。
- 言語・標準ライブラリ・将来のネイティブコード生成をC/C++に依存させないことを目指します。OSのABIやブートストラップは別途設計します。

## 現在の状態

2026-12-11: 階層番号方式・メモリ管理に加え、条件分岐、論理演算、汎用探索構文exploreの設計を整理しました。GitHubのmainには新コンパイラの実装はまだありません。旧試作はGit履歴に残っています。設計資料の例は実装済み・コンパイル可能であることを示しません。

## 設計と開発の資料

- [ドキュメント一覧](docs/README.md)
- [現行の言語設計](docs/language-design.md)
- [制御フロー仕様](docs/control-flow.md)
- [メモリ管理・Echo安全性](docs/memory-management.md)
- [旧資料のアーカイブ](docs/old/README.md) — 旧設計・議事録・旧実装状況・セルフホスティング計画

現在の検討箇所は探索中のデータ取得（CTRL-005-04）です。解放後アクセス（PTR-010-02）は制御フロー設計を先行するため保留しています。

## 開発拠点

Codeberg: https://codeberg.org/Elestrovic

この更新はGitHubのElestrovic/Similarityのみを対象とし、Codeberg側は変更していません。

## ライセンス

[LICENSE](LICENSE)と[NOTICE](NOTICE)を参照してください。
