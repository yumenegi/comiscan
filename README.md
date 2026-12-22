# ComiScan!
**English** | [日本語](#日本語)

## Table of Content
- [ComiScan!](#comiscan)
  - [Table of Content](#table-of-content)
  - [Description](#description)
  - [Installation](#installation)
  - [Usage](#usage)
- [日本語](#日本語)
  - [概要](#概要)
  - [インストール](#インストール)
  - [使い方](#使い方)


## Description
ComiScan is a Tampermonkey script that scrolls through your Twitter/X following page for artists who have announced they are participating Comiket by doing a bunch of regex checks. It then presents you with a list of them. Works pretty well!

## Installation
1. Install [Tampermonkey](https://www.tampermonkey.net/) browser plugin.
2. [Click here to install the script from the repo.](https://raw.githubusercontent.com/yumenegi/comiscan/main/comiscan.user.js)
3. This page should show, click "Install"
![Tampermonkey Install Page](assets/install.png)
4. The script is now installed!

The panel follows your browser language by default. Use the **日本語 / English** button in the top-right corner of the panel to switch.

## Usage
1. Open your Twitter/X following page.
![Following](assets/following.png)
2. Set the current Comiket number. At the time of writing, it is C109.
![Set Number](assets/set.png)
3. Click scan and wait!
![Scan](assets/scan.png)
4. **Download CSV** saves the Comiket matches. **Download all following** saves every account you follow (handle, name, location, bio, link), whether or not they mention Comiket. Let the scan finish first, since it only includes accounts the scan has seen.

---

# 日本語
[English](#comiscan) | **日本語**

## 概要
ComiScanは、X（旧Twitter）のフォロー一覧を自動でスクロールし、正規表現でプロフィールをチェックしてコミケ参加を告知しているアーティストを探すTampermonkeyスクリプトです。見つかったアーティストを一覧で表示します。けっこう使えます！

## インストール
1. ブラウザに[Tampermonkey](https://www.tampermonkey.net/)をインストールします。
2. [ここをクリックしてリポジトリからスクリプトをインストールします。](https://raw.githubusercontent.com/yumenegi/comiscan/main/comiscan.user.js)
3. 次のような画面が表示されるので、「インストール」をクリックします。
![Tampermonkey インストール画面](assets/install.png)
4. これでインストール完了です！

パネルの表示言語は、初期状態ではブラウザの言語設定に合わせます。パネル右上の **日本語 / English** ボタンで切り替えられます。

## 使い方
1. X のフォロー一覧ページを開きます。
![フォロー一覧](assets/following.png)
2. 今回のコミケの回数を入力します。執筆時点ではC109です。
![回数を入力](assets/set.png)
3. 「スキャン」をクリックして待ちます！
![スキャン](assets/scan-ja.png)
4. **CSVをダウンロード** はコミケ参加者のみ、**フォロー中を全件ダウンロード** はコミケへの言及に関係なくフォロー中の全アカウント（ID、名前、場所、自己紹介、リンク）を保存します。スキャンで確認したアカウントだけが対象なので、完了してから押してください。
