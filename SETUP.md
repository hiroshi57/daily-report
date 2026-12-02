# 手元のパソコンへの取り込み手順

これまでのHTMLが入っている `C:\Users\hiroshi_takizawa\daily-report` はそのまま残し、このリポジトリは**別名のフォルダ**に新しくクローンします。これで既存のファイルと混ざりません。

## 初回だけ（クローン）

Windows PowerShell で次を実行します。

```powershell
cd C:\Users\hiroshi_takizawa
git clone https://github.com/hiroshi57/daily-report daily-report-auto
```

これで `C:\Users\hiroshi_takizawa\daily-report-auto` にこのリポジトリが入ります。

## 毎回（最新を受け取る）

自動化が新しいレポートをコミットしたあと、次を実行すると最新が手元に届きます。

```powershell
cd C:\Users\hiroshi_takizawa\daily-report-auto
git pull
```

生成されたレポートは `reports\` フォルダの中に `日付_用語.html` という名前で入っています。ダブルクリックすればブラウザで開けます。

## 補足

- フォルダ名は `daily-report-auto` でなくても構いません。好きな名前に変えてもクローンできます。
- 既存の `daily-report` フォルダには触れません。もし将来そちらを使いたい場合は、その中が `git clone` されたものか（`.git` フォルダがあるか）を確認してください。
