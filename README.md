# Capture Viewer

キャプチャーボードやカメラの映像・音声をWindowsでプレビューできます。入力形式を選んで全画面表示したり、映像と音声を独立したソースとしてOBSへ追加したりできます。

**[Windows用ZIPをダウンロード（v0.3.2 candidate05）](https://github.com/akyn171/CaptureViewer/releases/tag/v0.3.2-candidate05)**。Windows x64と [.NET 10 Desktop Runtime（x64）](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) を使用します。

1. ZIPをすべて展開し、同梱の「はじめに_利用規約.txt」を確認します。
2. `app/CaptureViewer.exe` を開きます。「起動.cmd」からも同じアプリを起動できます。
3. 映像・音声入力を選び、「プレビュー開始」を押します。F11または映像の左ダブルクリックで全画面、Escで元の表示に戻ります。
4. OBSで同じ入力を使うときは先にプレビューを止めます。OBSへの直接追加にはOBS WebSocket v5を使います。

### この候補版の確認範囲

配布ZIPのEXEで自己テスト96件と、機器を使用しない画面・全画面試験を通過しました。実機の映像品質・音声遅延・長時間動作は今回未検証です。本体は未署名です。Windowsの保護機能で起動が拒否される環境では保護設定を維持してください。

個人・法人とも無料で、収益化した配信でも利用できます。ツールの販売は個別ライセンスが認める場合を除いて事前にご相談ください。利用規約全文と個別の条件はダウンロード前にご確認ください。[利用規約](https://akyn-stream-tools.akyn171.chatgpt.site/terms.html) ／ [相談・エラー報告](https://akyn-stream-tools.akyn171.chatgpt.site/support.html)
