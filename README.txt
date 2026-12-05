# 鳥取音美 公式サイト

静的HTML/CSS/JavaScriptで作成しています。GitHubにpushするとVercelに反映されます。

## ページ
- index.html — ホーム／開催概要
- news.html — お知らせ
- circle.html — 参加サークル（外部GASをiframe表示）
- artview.html — 美術作品（外部GASをiframe表示）
- pamphlet.html — 美術部門デジタルパンフレット（画像で全39ページを表示）
- musicflow.html — 演奏会（外部GASをiframe表示）
- past.html — 過去の音美（島根音美・広島音美の公式サイトへのリンク）
- registration.html — 各種登録（サークル登録・出品作品登録フォームへのリンク）
- about.html — 鳥取音美について

## フォルダ
- assets/ — ポスター画像（poster.png）など。style.css から参照
- pamphlet/pages/ — パンフレットの各ページ画像（p01.jpg〜p39.jpg）と目次用サムネイル（t01.jpg〜t39.jpg）
- pamphlet/tottori-onbi2026-art-pamphlet.pdf — ダウンロード用PDF（約13MB）

## パンフレットを差し替えるとき
Canvaの元PDFは約112MBあり、GitHubの1ファイル上限（100MB）を超えるため、そのままでは置けません。
ページ画像（幅1600px・JPEG）に変換し、同じファイル名で pamphlet/pages/ を上書きしてください。
ページ数が変わる場合は pamphlet.html の目次とページ一覧も直してください。

## メニュー
メニューは全ページのHTMLにそれぞれ書かれています。項目を増減するときは全ページをそろえて直してください。
