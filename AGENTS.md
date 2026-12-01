# AGENTS.md

AI コーディングエージェント向けの作業メモ。仕様の正本は [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md)。

## プロジェクト概要

常時表示向けの卓上カレンダー。予定管理や Google カレンダー連携は行わない。広告・課金なし。UI は日本語のみ。

| 項目 | 内容 |
|------|------|
| 表示名（ランチャー） | 卓常カレンダー |
| 正式名称／ストア名 | 卓常カレンダー 祝日付き |
| applicationId | `com.kmmm_engineering.alwayscalendar` |
| スタック | Kotlin / Jetpack Compose、AGP 8.7.x、Kotlin 2.0.x、Compose BOM 2024.10.01、DataStore Preferences、Material 3 |
| 対象 | Android 10（API 29）以上、compileSdk / targetSdk 36 |

主な機能: 没入型の黒背景カレンダー（当月＋前後月）、日本の祝日・六曜・祝日名、日付色（カスタム休日／平日を含む）、週始まり・輝度・全画面・強制横表示、誤操作抑止、充電器取り外し時の終了、任意の Discord Webhook（バッテリーしきい値通知、その月最初／最後の平日通知）。

## ディレクトリ構成

ルートプロジェクト名は `AlwaysCalendar`（モジュールは `:app` のみ）。

- `app/src/main/java/com/kmmm_engineering/alwayscalendar/`
  - `MainActivity.kt` / `AlwaysCalendarApp.kt` — エントリと設定・祝日・平日通知の監視
  - `ui/` — `CalendarScreen`（レイアウト）、`MonthCalendar`（日付セル）、`SettingsScreen`、`UnlockSlider`、`CustomDayEditor`、`CustomDayTransferUi`、`theme/`
  - `data/` — `DayClassifier`（日付色・平日判定、画面色と平日通知で共用）、`SettingsRepository` / `UserSettings`、`CustomDayRule`、`CustomDayTransfer`（JSON 入出力）
  - `holiday/` — `HolidayRepository`（holidays-jp）、`KoyomiRepository`（暦 API・六曜）、`HolidayMerge`（祝日集合の統合）
  - `notify/` — `WeekdayNotifyPlanner`（純ロジック）、`WeekdayNotifyScheduler`、`WeekdayNotifyReceiver`（AlarmManager・再起動再スケジュール）
  - `discord/` — `DiscordNotifier`、`ThresholdAlertEvaluator`、`ThresholdFireTracker`
  - `battery/BatteryMonitor.kt`、`network/ConnectivityMonitor.kt`、`util/DiscordIconSaver.kt`
- `app/src/test/.../notify/WeekdayNotifyPlannerTest.kt` — 単体テスト（計装テスト用の `androidTest` は現状なし）
- `docs/REQUIREMENTS.md`、`docs/CUSTOM_DAYS_IMPORT.md`、`docs/reference/`（デザイン確認用 PNG）
- `PRIVACY.md`、`keystore.properties.example`、`design/`

## ビルド／テスト

JDK 17 以上と Android SDK 36 が必要。必要なら `JAVA_HOME` を JDK 17 に合わせてから実行する。

```bash
# デバッグ APK（設定画面は「<versionName> debug001」。末尾は -PappDebug= で上書き可）
./gradlew :app:assembleDebug
# 出力: app/build/outputs/apk/debug/

# ストア用 AAB（設定画面は「ver.<versionName>」。keystore.properties が必要。見本は keystore.properties.example）
./gradlew :app:bundleRelease -PappDebug=

# 単体テスト
./gradlew :app:testDebugUnitTest
```

`versionCode` / `versionName` は `app/build.gradle.kts` の `defaultConfig`。`keystore.properties` が無い場合、release ビルドは debug 鍵で署名される。

## バージョン運用

- `versionCode` は更新のたび（debug／クローズドテスト／本番を問わず）必ず +1 する。`versionName` から換算しない。
- Google Play で一度使った `versionCode` は再利用できない。
- `versionName` は別管理（表示用）。コードと名前を同時に変えなくてよい。

## 秘密情報

公開リポジトリである。次はコミットしない（`.gitignore` 済み）:

- `keystore.properties`、`*.jks`、`*.keystore`、その他署名鍵
- `local.properties`
- APK / AAB などのビルド成果物

実在のメールアドレス、Webhook URL、トークン、パスワードをソース・ドキュメント・コミットメッセージに書かない。コミットの author / committer は GitHub の noreply（`ユーザー名@users.noreply.github.com`）を使う。

## コミットと push

現行のメッセージ形式は **`<versionName>: 内容`**（日本語）。例: `1.0.0: versionCode 21（Playが20を既使用のため）`。バージョンを上げないドキュメントのみの変更は、内容が分かる日本語（例: `AGENTS.md を追加`）でよい。

force push は禁止。

## 仕様の正本

挙動の正本は [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md)。仕様や挙動を変えたら同ファイルも更新する。カスタム休日／平日の JSON 形式は [`docs/CUSTOM_DAYS_IMPORT.md`](docs/CUSTOM_DAYS_IMPORT.md)。

要件の細部が未指定なら、充電時計（Charge Clock）および既存コードの流儀に合わせつつ、実装前に「こう決めます」と具体案を提示して確認する。

通信先やデータの扱いを変えたら [`PRIVACY.md`](PRIVACY.md) も整合させる（祝日・六曜の取得先、任意の Discord Webhook、権限、バックアップ対象など）。
