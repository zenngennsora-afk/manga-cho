まんが発売日帖：GitHub Pagesで公開する手順

1. GitHubで新しいリポジトリを作る（例: manga-cho、Public）
2. このフォルダの中身をすべてアップロードする（Add file → Upload files）
3. Settings → Pages → Branch を main / (root) にして Save
4. 数分後、https://ユーザー名.github.io/manga-cho/ を開く
5. ホーム画面に追加：iPhoneはSafariの共有 →「ホーム画面に追加」、AndroidはChromeのメニュー →「ホーム画面に追加」

楽天ブックスAPI（任意）
1. https://webservice.rakuten.co.jp/ でアプリを登録し、許可するWebサイトに ユーザー名.github.io を指定する
2. 発行されたアプリケーションIDとアクセスキーを、アプリの「設定」に入力する
キーはリポジトリに書き込まないでください。

注意
・データは使っているブラウザに保存されます。ときどきJSONで書き出してください。
・iPhoneでは、ホーム画面から開いたアプリとSafariでデータが別になる場合があります。追加してから登録を始めてください。
・アプリを閉じている間のプッシュ通知はありません。「カレンダーに書き出す」で通知してください。
