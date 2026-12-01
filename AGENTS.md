# AGENTS.md

このリポジトリをフォークして開発する人、およびその AI コーディングエージェント向けのメモです。仕様の正本は [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md) です。

## プロジェクト概要

常時表示向けの卓上カレンダーです。予定管理や Google カレンダー連携は行いません。広告・課金はありません。UI は日本語のみです。ライセンスは **MIT**（[`LICENSE`](LICENSE)）。改変・再配布は可能ですが、ライセンス全文と既存の著作権表示を残してください。

| 項目 | 内容 |
|------|------|
| 表示名（ランチャー） | 卓常カレンダー（`app/src/main/res/values/strings.xml` の `app_name`） |
| 正式名称／ストア名 | 卓常カレンダー 祝日付き |
| applicationId / namespace | `com.kmmm_engineering.alwayscalendar`（`app/build.gradle.kts`） |
| スタック | Kotlin / Jetpack Compose、AGP 8.7.x、Kotlin 2.0.x、Compose BOM 2024.10.01、DataStore Preferences、Material 3 |
| 対象 | Android 10（API 29）以上、compileSdk / targetSdk 36 |

主な機能: 没入型の黒背景カレンダー（当月＋前後月）、日本の祝日・六曜・祝日名、日付色（カスタム休日／平日を含む）、週始まり・輝度・全画面・強制横表示、誤操作抑止、充電器取り外し時の終了、任意の Discord Webhook（バッテリーしきい値通知、その月最初／最後の平日通知）。

## ディレクトリ構成

ルートプロジェクト名は `AlwaysCalendar`（モジュールは `:app` のみ）。

- `app/src/main/java/com/kmmm_engineering/alwayscalendar/`
  - `MainActivity.kt` / `AlwaysCalendarApp.kt` — エントリと設定・祝日・平日通知の監視
  - `ui/` — `CalendarScreen`（レイアウト）、`MonthCalendar`（日付セル）、`SettingsScreen`、`UnlockSlider`、`CustomDayEditor`、`CustomDayTransferUi`、`theme/`
  - `data/` — `DayClassifier`（日付色・平日判定。画面色と平日通知で共用）、`SettingsRepository` / `UserSettings`、`CustomDayRule`、`CustomDayTransfer`（JSON 入出力）
  - `holiday/` — `HolidayRepository`（holidays-jp）、`KoyomiRepository`（暦 API・六曜）、`HolidayMerge`（祝日集合の統合）
  - `notify/` — `WeekdayNotifyPlanner`（純ロジック）、`WeekdayNotifyScheduler`、`WeekdayNotifyReceiver`（AlarmManager・再起動再スケジュール）
  - `discord/` — `DiscordNotifier`、`ThresholdAlertEvaluator`、`ThresholdFireTracker`
  - `battery/BatteryMonitor.kt`、`network/ConnectivityMonitor.kt`、`util/DiscordIconSaver.kt`
- `app/src/test/.../notify/WeekdayNotifyPlannerTest.kt` — 単体テスト（計装テスト用の `androidTest` は現状なし）
- `docs/REQUIREMENTS.md`、`docs/CUSTOM_DAYS_IMPORT.md`、`docs/reference/`（デザイン確認用 PNG）
- `PRIVACY.md`、`keystore.properties.example`、`design/`

## ビルド／テスト

JDK 17 以上と Android SDK 36 が必要です。必要なら `JAVA_HOME` を JDK 17 に合わせてから実行してください。

```bash
# デバッグ APK（設定画面は「<versionName> debug001」。末尾は -PappDebug= で上書き可）
./gradlew :app:assembleDebug
# 出力: app/build/outputs/apk/debug/

# ストア用 AAB（設定画面は「ver.<versionName>」。下記の自分用署名が必要）
./gradlew :app:bundleRelease -PappDebug=

# 単体テスト（コミット前に実行する）
./gradlew :app:testDebugUnitTest
```

`versionCode` / `versionName` は `app/build.gradle.kts` の `defaultConfig` にあります。

## 署名（自分の鍵を使う）

リリース署名は **自分で用意したアップロード鍵** を使います。元リポジトリの鍵は含まれていません。

1. `keystore.properties.example` を `keystore.properties` にコピーする。
2. 自分の `.jks`（または同等のキーストア）を用意し、`storeFile` / `storePassword` / `keyAlias` / `keyPassword` を記入する。
3. `keystore.properties` とキーストアファイルはコミットしない（`.gitignore` 済み）。

`keystore.properties` が無い場合、release ビルドは debug 鍵で署名されます（ストア提出には使えません）。

## 独自に配布する場合

Google Play は `applicationId` でアプリを識別します。独自ビルドを公開するなら、元アプリと衝突しないよう次を変更してください。

- `app/build.gradle.kts` の `applicationId`（必須）
- 表示名（少なくとも `app/src/main/res/values/strings.xml` の `app_name`）

`namespace` は現在 `applicationId` と同じ値です。変更する場合は Kotlin のパッケージ移動が必要です。`applicationId` だけ変えることもできます。

[`PRIVACY.md`](PRIVACY.md) は **元アプリの** プライバシーポリシーです。独自配布するなら、自分の連絡先・アプリ名・実際の通信内容に合わせて書き換えてください。

## 外部通信

端末外への通信は次のとおりです（詳細は `PRIVACY.md`）。

- 祝日: `https://holidays-jp.github.io/api/v1/<年>/date.json`（holidays-jp、MIT）
- 六曜・祝日（「六曜を表示」オン時、または holidays-jp 失敗時のフォールバック）: `https://koyomi.zingsystem.com/api/`（暦 API）
- 任意の Discord Webhook: 利用者が入力した URL への HTTP POST のみ。独自の通知サーバーはありません。

通信先やデータの扱いを変えたら、配布用のプライバシーポリシーも更新してください。

## バージョン運用

- `versionCode` は更新のたび（内部配布／テスト／本番を問わず）必ず +1 する。`versionName` から換算しない。
- Google Play に一度アップロードした `versionCode` は、同じ `applicationId` では再利用できない。
- `versionName` は表示用で、別管理してよい。

## コミットしてよいもの／いけないもの

コミットしないもの: `keystore.properties`、`*.jks` / `*.keystore` などの署名鍵、`local.properties`、APK / AAB などのビルド成果物、実在の Webhook URL・トークン・パスワード・メールアドレス。

挙動を変えたら [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md) も更新する。カスタム休日／平日の JSON 形式は [`docs/CUSTOM_DAYS_IMPORT.md`](docs/CUSTOM_DAYS_IMPORT.md)。

元リポジトリのコミットメッセージは `<versionName>: 内容`（日本語）が多いですが、フォーク先の運用は自由です。
