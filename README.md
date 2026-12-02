# ConnectField (社内・現場向けスレッド掲示板)

[![GitHub Pages Deployment](https://img.shields.io/badge/status-active-success.svg)](https://your-username.github.io/repository-name/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

本社（マネジメント層）と現場（スタッフ）のコミュニケーションを円滑にするための、スレッド形式の掲示板Webアプリケーションです。現場の状況や業務連絡をリアルタイムで共有し、スムーズな情報連携をサポートします。

サイトURL
https://connect-field-57utzhads-izumiiiin6.vercel.app/
<br>

![アプリ画像](https://github.com/Izumiiiin6/Kenta-portfolio/blob/abd40bf9ac73ba9a4e0fd68824c5a69596dedc74/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202026-11-14%203.47.49.png?raw=true)

---

## 使用技術
* **Frontend**: HTML5, CSS3, JavaScript (ES6+)
* **Styling**: Flexbox / Grid, CSS Variables
* **Data Persistence**: LocalStorage (ブラウザ内保存)
* **Deployment**: GitHub Pages
* **Tools**: Visual Studio Code, Git / GitHub, Chrome DevTools（デバッグ・レイアウト確認）
* **CI/CD**: GitHub Actions（自動テスト・デプロイ管理）

---

## 設計ドキュメント
[要件定義・基本設計・詳細設計の一覧_Googleスプレッドシート](https://docs.google.com/spreadsheets/d/1i7DOnJ9CFhkBPoWcVtjXXY7sPhLzKb-uCwrG_HVcuJI/edit?gid=74722085#gid=74722085)

---

## 設計ドキュメント (Design Documents)

本アプリケーションの設計図（ワイヤーフレームおよびER図）は、以下の `docs/` フォルダ内に格納しています。

*  **`image0.jpeg`**: 画面遷移およびレイアウト構成を表すワイヤーフレーム
*  **`ER図.drawio.png`**: データベースのテーブル構造およびリレーションを表すER図

---

##  主な機能 (Features)
* **スレッド投稿・削除機能**
  * タイトル、本文、画像（任意）を入力して新しいスレッドを作成できます。

---

## 使用した生成AIツール
* **ChatGPT**: 設計相談・エラー解決・コードレビュー
* **GitHub Copilot**: コーディング中のコード補完

---
 
## テスト・修正の設計及び実施書
* **作成時期**: Week11
* **内容**: テスト設計・バグ修正の実施記録
* **ドキュメント**: [ テスト・修正の設計及び実施書を見る](https://docs.google.com/spreadsheets/d/15It8irYJy-1DZZv1TxVRlEjvDHjMDgn7SsjBViFnFaA/edit?usp=sharing)

---

## アプリの改善案
* **作成時期**: Week12
* **内容**: アプリの課題整理・今後の改善方針
* **ドキュメント**: [ アプリの改善案を見る](https://docs.google.com/spreadsheets/d/1ChD_p-qZ13nusVSm10jj8JpgAPPZN9bKsJ89Iy-GVsU/edit?usp=sharing)

---

## GitHub Actions 実行結果
* **用途**: 自動テスト・デプロイ管理
* **実行結果**: [ GitHub Actions を見る](https://github.com/Izumiiiin6/Kenta-portfolio/actions)

---

## ディレクトリ構成 (Directory Structure)
```text
repository-name/
├── index.html          # トップ画面（全投稿一覧・検索）
├── create.html         # 投稿作成画面
├── profile.html        # プロフィール編集画面
├── notifications.html  # 通知一覧画面
├── style.css           # 共通スタイルシート
├── script.js           # アプリケーションのロジック・DOM操作
├── docs/               # 設計ドキュメント格納フォルダ
│   ├── wireframe.png   # ワイヤーフレーム画像
│   └── er-diagram.png  # ER図画像
├── assets/
│   └── images/         # アプリ画面のスクリーンショット画像
└── README.md
