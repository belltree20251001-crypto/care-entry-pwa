# CARE ENTRY PWA

学生・求職者向けと施設管理者向けの2つのPWA入口です。

## フォルダ
- `student/` : 学生・求職者向け入口
- `admin/` : 施設管理者向け入口

## GitHub Pages
GitHubリポジトリの Settings → Pages で、Deploy from a branch / `main` / `/(root)` を選択して保存してください。

公開後の入口URL（リポジトリ所有者名が `Belltree20251001-crypto` の場合）:
- https://belltree20251001-crypto.github.io/care-entry-pwa/student/
- https://belltree20251001-crypto.github.io/care-entry-pwa/admin/

## 重要
このPWAはGASで動作する既存CARE ENTRYへの入口です。求人・施設データや認証機能は引き続きGoogle Apps Scriptとスプレッドシート側で管理します。
管理者PIN、利用者情報、個人情報、秘密情報をこの公開リポジトリに保存しないでください。
管理者向け入口のURLを知っているだけで管理機能を使える設計にはせず、GAS側の認証を維持してください。

## スマートフォンへの追加
- iPhone: Safariで各入口URLを開き、「共有」→「ホーム画面に追加」
- Android: Chromeで各入口URLを開き、メニューから「アプリをインストール」または「ホーム画面に追加」
