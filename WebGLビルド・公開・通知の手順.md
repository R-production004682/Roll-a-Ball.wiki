Unity のボタンからゲームを公開し、Discord にプレイ URL を知らせる手順です。

## 最初の一度だけ

1. Unity Hub で、Unity **6000.3.20f1** に **Web Build Support** を追加し、Unity を一度閉じて開き直します。  
※ Web Build Support の入れ方 : https://earth-shop.net/install-webgl-build-support/  
[GitHub CLI](https://cli.github.com/) もインストールします。
2. Discord の **サーバー設定 → 連携サービス → Webhook** で、通知先チャンネルの **Webhook URL をコピー**します。
3. **サーバー設定 → ロール → roll-a-ball** で、**誰でもこのロールにメンションできる**を有効にします。通知を受ける人に、このロールを付けます。
4. PowerShell を開き、Unity で開いているプロジェクトの `Tools` フォルダーがある場所へ移動します。次は、この PC での例です。


```powershell
Set-Location -LiteralPath 'C:\UnityGames\Roll-a-Ball'（または、cd C:\UnityGames\Roll-a-Ball）
gh auth login --hostname github.com --git-protocol https --web
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Tools\PublishWebGL.ps1 -ConfigureWebhook
```
<img width="1102" height="408" alt="image" src="https://github.com/user-attachments/assets/a1541fbb-a129-4203-8600-de6cef9d4bc0" />


ブラウザーで GitHub にログインします。最後のコマンドで入力待ちになったら、コピーした Webhook URL を貼り付けて Enter を押します。**「暗号化保存しました」**と出たら登録完了です。すでに GitHub CLI にログインしている場合、`gh auth login` は省略できます。

公開する人には、リポジトリへの書き込み権限が必要です。このリポジトリの GitHub Pages は設定済みです。管理者が [Settings → Pages](https://github.com/R-production004682/Roll-a-Ball/settings/pages) を確認する場合は、公開元を **Deploy from a branch / webgl-builds / (root)** にします。

## 毎回の操作

1. Unity の再生を止め、読み込みやコンパイルが終わるまで待ちます。
2. **Tools → Roll-a-Ball → Build WebGL and Publish** を開きます。
3. 次の値を確認し、**WebGL ビルド・公開・通知**を押します。

| 項目 | 値 |
|---|---|
| GitHub リポジトリ | `R-production004682/Roll-a-Ball` |
| roll-a-ball ロール ID | `1538587867746668554` |

4. 未保存シーンの確認が出たら保存し、完了まで Unity を開いたまま待ちます。ビルド → 公開 → URL の確認 → Discord 通知の順で進みます。
5. **「公開・@roll-a-ball 通知完了」**が出たら、Discord の URL をクリックしてゲームを確認します。

Windows 版も確認する場合は、**Tools → Roll-a-Ball → Build Windows** の **Windows ビルド**を押します。

## 設定がないと表示されたとき

**「公開スクリプトまたは Discord Webhook 設定がありません」**と出たら、Unity で開いているプロジェクトと同じ場所で、上の `-ConfigureWebhook` コマンドを実行してください。

Webhook の設定は PC・Windows ユーザー・プロジェクトの場所ごとに必要です。別の場所にコピーしたプロジェクトでは、もう一度登録します。

## WebGL がサポートされていないと表示されたとき

**Build target 'WebGL' not supported** と出たら、シーンを保存して Unity を閉じ、開き直してください。モジュールを追加した後は再起動が必要です。その後、**WebGL ビルド・公開・通知**をもう一度押します。

Console にこのエラーが残っている場合、ビルドの完了表示だけでは成功と判断できません。
