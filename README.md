# Capture Viewer

キャプチャーボードやカメラの映像・音声をWindowsでプレビューできます。入力形式を選んで全画面表示したり、映像と音声を独立したソースとしてOBSへ追加したりできます。

**[Windows用ZIPをダウンロード（v0.3.3-candidate07-public1）](https://github.com/akyn171/CaptureViewer/releases/tag/v0.3.3-candidate07-public1)**。Windows x64と [.NET 10 Desktop Runtime（x64）](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。

1. リリースの `CaptureViewer-v0.3.3-candidate07-public1.zip` を新しいフォルダーにすべて展開し、「はじめに.txt」と「はじめに_利用規約.txt」を確認します。
2. 展開先の `CaptureViewer_v0.3.3_candidate07_unsigned-candidate/app/CaptureViewer.exe` を開きます。
3. 映像・音声入力を選び、「プレビュー開始」を押します。F11または映像の左ダブルクリックで全画面、Escで元の表示に戻ります。
4. OBSで同じ入力を使うときは先にプレビューを止めます。OBSへの直接追加にはOBS WebSocket v5を使います。

### 更新と問い合わせ

更新版は [GitHub Releases](https://github.com/akyn171/CaptureViewer/releases) で配布します。手動で更新するときは、今使っているフォルダーを残し、新しいZIPを別のフォルダーへ展開してください。

相談や不具合の報告は [GitHub Issues](https://github.com/akyn171/CaptureViewer/issues) で受け付けています。報告には、使った版・Windowsのバージョン・再現手順を添えてください。

### この候補版の確認範囲と利用条件

配布したEXEの自己テスト146件が成功しました。実機の映像・音声、OBSとの連携、長時間動作は今回未検証です。本体は未署名です。Windowsの保護機能で起動が拒否される環境では保護設定を維持してください。

個人・法人とも無料で、収益化した配信でも利用できます。ツールの販売は個別ライセンスが認める場合を除いて事前にご相談ください。利用規約の全文は配布ZIP直下の「はじめに_利用規約.txt」で確認できます。
