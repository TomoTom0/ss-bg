# ss-bg Phase Plan

## 目的

Windows 専用の Chrome 拡張。パスワードマネージャーが無効化された環境で、Windows Hello（WebAuthn PRF）による暗号化を用いた情報管理・自動入力と、スクリーンショット撮影を行う。

## Phase 一覧

Phase はプロジェクト自身の仕様書（`docs/design/decision/01-technical-specification.md` §8）が定義している。再構成ではない。

| Phase | 内容 | 状態 |
|---|---|---|
| 1 | コア機能 MVP（認証・暗号化・CRUD・自動入力・URL マッチ） | 完了 |
| 2 | スクリーンショット | 完了 |
| 3 | 高度な機能（トリミング、export/import、設定画面の充実、GPG/pass 同期） | 途中 |

## 現在の Phase

Phase 3 の途中。

v0.1.1 が確定済みで、Phase 1・2 は完了している。Phase 3 の一部機能は PR #10〜17 で追加済みである。

## 現在の Phase の完了条件

仕様書 §8 の Phase 3 項目（トリミング、export/import、設定画面の充実、GPG/pass 同期）が全て利用可能な状態になること。ただし GPG/pass 同期は仕様上「将来的」と位置付けられており、完了条件に含めるかは未確定である。

## 次の Phase への残件

Phase 3 の残件：

- トリミング：未実装。
- export/import：利用者機能として実装されているか未確認。
- GPG/pass 同期：未着手（仕様上「将来的」）。
- Chrome Web Store の公開状態について記録が無い。

## 根拠（参照したプロジェクト文書）

- `docs/design/decision/01-technical-specification.md` §8（Phase 定義）
- リリース記録 v0.1.1
- PR #10〜17（Phase 3 の一部機能の追加）
