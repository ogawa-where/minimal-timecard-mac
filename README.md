# MinimalTimecard

Mac向けの超シンプルなメニューバー常駐型タイムカードアプリ。

出勤・退勤・休憩の打刻のみに特化し、極限まで摩擦を減らした設計です。完全オフライン・ローカル完結で動作します。

<table align="center">
  <tr>
    <th>出勤前</th>
    <th>勤務中</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/state-before.png" alt="出勤前のメニューバーとメニュー" width="300"></td>
    <td align="center"><img src="docs/images/state-working.png" alt="勤務中のメニューバーとメニュー" width="300"></td>
  </tr>
  <tr>
    <td align="center">メニューバーの時計は<b>白抜き</b><br><kbd>出勤</kbd> でタイマー開始</td>
    <td align="center">打刻すると時計が<b>黒</b>に変わる<br><kbd>休憩</kbd> と <kbd>退勤</kbd> が押せる</td>
  </tr>
</table>

## Features

- **メニューバー常駐** - Dockに表示されず、メニューバーからワンクリックで操作
- **3つのアクションのみ** - 出勤 / 休憩 / 退勤。余計な機能なし
- **リアルタイムタイマー** - 実働時間をカウントアップ表示（休憩時間は自動除外）
- **状態復元** - アプリを再起動しても勤務状態とタイマーを正確に復元
- **月次レポート出力** - ワンクリックで今月の勤務表をCSVで出力
- **完全ローカル** - サーバー通信なし。データはCSVファイルとして `~/Documents/Timecard/` に保存

## Install

### Homebrew (推奨)

```bash
brew install ogawa-where/tap/minimal-timecard
```

> **Note:** 署名なしアプリのため、初回起動時に Gatekeeper でブロックされることがあります。その場合は [Troubleshooting](#troubleshooting) を参照してください。

### その他のインストール方法

<details>
<summary>GitHub Releases からダウンロード</summary>

[Releases](https://github.com/ogawa-where/minimal-timecard-mac/releases) から `MinimalTimecard.zip` をダウンロードし、解凍した `MinimalTimecard.app` を `/Applications` に移動してください。

</details>

<details>
<summary>ソースからビルド</summary>

```bash
git clone https://github.com/ogawa-where/minimal-timecard-mac.git
cd minimal-timecard-mac
swift build -c release
./scripts/package-app.sh release
open build/MinimalTimecard.app
```

</details>

## Usage

### 基本操作

1. メニューバーの時計アイコンをクリック
2. `出勤` を押すとタイマー開始
3. `休憩` → `再開` で休憩を挟める（何度でも可）
4. `退勤` を押すと記録完了

### 月次レポート

`今月の勤務表を出力` をクリックすると、`~/Documents/Timecard/YYYY-MM_report.csv` が生成されます。

出力後、ログファイルの削除を選択できます。ログを残せば何度でも再出力可能です。

### データ形式

打刻ログ (`log.csv`):

```
Date,Time,Action
2026/02/18,10:00:00,出勤
2026/02/18,12:00:00,休憩
2026/02/18,13:00:00,再開
2026/02/18,19:00:00,退勤
```

月次レポート (`YYYY-MM_report.csv`):

```
日付,出勤,退勤,休憩時間,実働時間
2026/02/18,10:00,19:00,01:00:00,08:00:00
```

## Requirements

- macOS 15.0 (Sequoia) or later

## Troubleshooting

### 起動できない / 「ゴミ箱に入れる」と表示される

署名なしアプリのため、Gatekeeper の quarantine 属性により起動がブロックされることがあります。

```bash
xattr -cr /Applications/MinimalTimecard.app
```

### `xattr: No such file` と出る / アプリが見当たらない

`brew install` 済みなのに `/Applications/MinimalTimecard.app` が存在しない場合、Homebrew Cask のメタデータと実体がズレています（Finder や `rm` でアプリを削除した場合などに発生します）。以下で再配置してください:

```bash
brew reinstall --force ogawa-where/tap/minimal-timecard
xattr -cr /Applications/MinimalTimecard.app
```

> アンインストールする際は Finder からのドラッグや `rm` ではなく `brew uninstall --cask minimal-timecard` を使ってください。

### メニューバーにアイコンが表示されない

過去にメニューバーからアイコンを Cmd+ドラッグで取り除いた、または System Settings の Control Center で非表示にしていた場合、その設定が残っていてアイコンが表示されません。以下のコマンドで設定をリセットしてください:

```bash
# アプリ自身の非表示記録を削除（残っているとアプリが起動直後に終了します）
defaults delete com.ogawa-where.MinimalTimecard "NSStatusItem VisibleCC Item-0"

# アプリを起動
open -a MinimalTimecard
```

それでもアイコンが表示されない場合は、System Settings → Control Center → 「Menu Bar Only」セクションから `MinimalTimecard` を探し、「Show in Menu Bar」に切り替えてください。

## License

MIT
