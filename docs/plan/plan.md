# ss-bg Phase Plan

## 目的

Windows 専用の Chrome 拡張。パスワードマネージャーが無効化された環境で、Windows Hello（WebAuthn PRF）による暗号化を用いた情報管理・自動入力と、スクリーンショット撮影を行う。

## Phase 管理について

この文書は全 Phase（完了済み・進行中・未着手）を管理する場所である。Phase はプロジェクト自身の仕様書（docs/design/decision/01-technical-specification.md §8）が定義している。再構成ではない。各 Phase に状態・完了条件・根拠（完了時）または残件（未完了時）を記録する。

## Phase 1: コア機能（MVP）— 認証、暗号化、パスワード CRUD、自動入力、URL マッチング

- 状態: 完了
- 完了条件: §8 の Phase 1 項目（認証、暗号化、パスワード CRUD、自動入力、URL マッチング）が実装されていること
- 根拠: 仕様書 §8 の定義に対し、Phase 1・2 の機能は実装済みであること、バージョン 0.1.1 の changelog（docs/changelog/0.1.1.md）が確定済みであること

## Phase 2: スクリーンショット — 基本撮影、ダウンロード保存

- 状態: 完了
- 完了条件: §8 の Phase 2 項目（基本撮影、ダウンロード保存）が実装されていること
- 根拠: Phase 1 と同じく、Phase 2 の機能は実装済みで v0.1.1 に含まれていること

## Phase 3: 高度な機能 — トリミング、データのエクスポート／インポート、設定画面の充実、GPG/pass 同期（将来的）

- 状態: 進行中
- 完了条件: §8 の Phase 3 項目が利用可能な状態になること。ただし GPG/pass 同期は仕様上「将来的」と位置付けられており、完了条件に含めるかは未確定である
- 根拠（現在地）: Phase 3 の一部機能（お気に入り、ダークモード、トースト通知、追加フィールド、パスワード生成）が PR #10〜17 で入っている。設定画面の充実は options 画面の実装で進行中。使い方文書（PR #18）は dev に取り込み済み（squash 9fbcdaf）。Chrome Web Store 向けの掲載文とプライバシーポリシー（docs/chrome-store/）は用意されているが、ストア公開済みかどうかを示す記録は無い
- 残件:
  - トリミング: src と usage 文書のどちらにも見当たらず、未実装
  - データのエクスポート／インポート: 利用者機能として src 内で確認できていない
  - GPG/pass 同期: nativeMessaging の実装が無く未着手（仕様書でも「将来的」と明記）
  - Chrome Web Store 公開状態の記録が無い

## 根拠（参照したプロジェクト文書）

- docs/design/decision/01-technical-specification.md §8（Phase 定義）
- docs/changelog/0.1.1.md（リリース確定）
- docs/chrome-store/（掲載文・プライバシーポリシー）
- PR #10〜17（Phase 3 周辺機能の追加）、PR #18（使い方文書、dev 取り込み済み）
