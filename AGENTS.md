# Repository Guidelines

このファイルは Codex と Claude の両方が読む。`CLAUDE.md` は `@AGENTS.md` を import するスタブなので、指示の編集は AGENTS.md だけで行う。

## ビルドとテスト

CLI のビルドは `xcodebuild -project BodyLapse.xcodeproj -scheme BodyLapse -destination 'platform=iOS Simulator,name=iPhone 16' -packageAuthorizationProvider netrc build`。単体テストは同じコマンドに `-only-testing:BodyLapseTests` を足し、`build` を `test` に替える（PR CI も同じ BodyLapseTests を走らせる）。ローカルでは `-packageAuthorizationProvider netrc` を外さない。外すと SwiftPM が GoogleMobileAds などのバイナリを落とす前にキーチェーンを読みに行き、macOS の許可ダイアログ待ちで「Resolve Package Graph」のまま無言で止まる（CPU 0%）。

- テストのメソッド名は `test<Feature><Behavior>()`
- 再発防止のテストは同じ箇所を 2 回目に直すときに足す（共通の指示）。CloudBackup などの既存のテストは壊さない
- App Store Connect や entitlement の設定変更が要る PR は、本文でそのことを明記する

## 設計の前提

- コア機能（撮影・保存・動画生成・顔ぼかし）は端末内で処理し、自前のサーバーへ送らない。写真と動画はアプリの Documents に置き、端末の外へ出るのはユーザーが共有したときと Pro の iCloud バックアップ（ユーザー自身の iCloud）だけにする
- 永続化は設定が UserDefaults、写真・動画・体重・メモが Documents 配下のファイル（Core Data / SwiftData は使っていない）
- iPhone 専用（iPad 非対応・全画面）

## 課金と機能の線引き

- ティアは Free（広告あり）/ Standard（広告削除のみ）/ Pro（iCloud 自動バックアップ＋共有画像の透かしなし＋広告なし）。判定は `SubscriptionManagerService` の `isPremium`（Standard 以上）と `isPro` で行う
- 公開済みの無料機能（体重記録・チャート・タイムラプス動画の透かしなし・Apple ヘルスケア連携 など）を後から有料にしない。ヘルスケア連携は設定の `healthKitEnabled` だけで判定し、`isPremium` を条件に入れない（2025-08 に全員へ開放したとき、カレンダーの体重入力と起動時の同期に Premium の条件が残っていた）。透かしの再導入やゲートの付け直しを提案しない
- ストリーク・実績・進捗インサイト・目標は全ユーザー無料に保つ（続けるための機能なので壁にしない）
- Pro の価値は新しい機能を足して作る。未実装の機能（「高度な動画」など）をペイウォールや説明文で訴求しない
- 文脈ペイウォールは種類ごとに原則 1 回きり（撮影 30 日達成時のクラウド誘導と、初回の比較共有時の透かし誘導。`PaywallPromptManager`）。新しく足すときも同じ作法でしつこくしない
- Pro の iCloud バックアップは CloudKit のプライベート DB に、動画を含めて 1 日 1 回・Wi-Fi 接続時に、まだ上げていない分だけを自動で上げる（`CloudBackupService`）
- 本番の CloudKit スキーマは変えない。レコード型は既存の `Backup`、フィールドは既存の `bundle`（Asset）と `createdAt`（Date）だけを使う。型やフィールドを足すときは、CloudKit Console で Development から Production へスキーマを反映してから出す（反映しないと本番の保存が失敗する）
- 端末は自分が保存・復元した目録の recordChangeTag を覚え、クラウドの tag と違う（別の端末やまっさらな端末）ときは自動で上書きせず、復元するか置き換えるかを選んでもらう（`CloudBackupPlanner.decide`）。この判定を外したり、自動バックアップで force にしたりしない
- App Store Connect のサブスクグループでは Pro（月額・年額）がレベル 1、Standard がレベル 2（アップグレードの按分が効く順）。商品を足すときもこの順を崩さない

## 人物ビジュアル（オンボーディング・ストア画像・LP）

- 人物はアプリアイコンと同じ全身黄色の 3D 人型で描く。性別が分からない造形、大人の頭身、服は同じ黄色の素材のタンクトップと短パン
- 実写調・リアル寄りの体型表現・男女の 3D キャラクター・手描き SVG のイラストは使わない（体型はセンシティブなため）。`bodylapse-marketing/` にある古いマーケ素材も人物の参考にしない
- 日数ごとの変化の絵は、1 日目の画像を元に Gemini の画像モデルで編集して作る。変化は「X%」のような割合でなく段階の描写で指示する（割合で書くと途中を飛ばしていきなり引き締まる）
- 今の素材は `BodyLapse/Assets.xcassets` の `OnboardingFigureDay01` / `30` / `60` / `90`。元画像と生成スクリプトは gitignore 済みの `bodylapse-marketing/onboarding-yellow-figure/` にあり、クローンには含まれない
