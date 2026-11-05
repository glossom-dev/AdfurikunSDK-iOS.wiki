# WebViewアプリにおけるアドフリくん広告SDK連携マニュアル

このマニュアルでは、WebViewアプリでアドフリくんの動画リワード広告を表示させる連携方法を説明します。

> [!CAUTION] 
> セキュリティに関する注意事項（WKWebView を使用する場合）<br>
> 
> 本SDKでは、WKWebView内のJavaScriptとiOSアプリ間でデータをやり取りするための連携方法を案内しています。<br>
> JavaScriptとネイティブ間の連携は便利な反面、信頼できないWebページや外部スクリプトを読み込む場合に意図しない通信や不正な呼び出しを受ける可能性があります。<br>
> そのため、本手順を利用する場合は、以下にご注意ください。<br>
> - WKWebView に読み込むHTML／JavaScriptは、自社が管理する信頼済みコンテンツのみを使用してください。<br>
> - 外部サイトなど第三者が制御可能なページを読み込む場合は、本連携方式を使用しないでください。<br>
> 
> 本機能の使用はアプリ開発者の判断・責任のもとで行ってください。

# アドフリくんiOS SDKの導入

[アドフリくんSDKの導入](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/アドフリくんSDKの導入)ページを参考にアドフリくんiOS SDKを導入します。

# Web→iOS連携方法

Web側からiOS側の機能（アドフリくんSDKの関数呼び出しなど）を連携するには、JavaScript Channelを使用します。

## Web側の実装

Web側では、`webkit.messageHandlers`を使用してiOS側にメッセージを送信します。

```html
    <script>
        function OnLoadClick() {
            // iOS側にloadHandlerメッセージを送信
            webkit.messageHandlers.loadHandler.postMessage("");
        }
        function OnPlayClick() {
            // iOS側にplayHandlerメッセージを送信
            webkit.messageHandlers.playHandler.postMessage("");
        }
    </script>
```

上記サンプルでは、`OnLoadClick()`関数で`loadHandler`チャネルに、`OnPlayClick()`関数で`playHandler`チャネルにメッセージを送信しています。

## iOS側の実装

iOS側では、`WKUserContentController`の`add`関数を使用して、Web側からのメッセージを受信します。

```swift
let webCfg: WKWebViewConfiguration = WKWebViewConfiguration()
let userController: WKUserContentController = WKUserContentController()
userController.add(self, name: "loadHandler")
userController.add(self, name: "playHandler")
webCfg.userContentController = userController
webview = WKWebView(frame: self.view.bounds, configuration: webCfg)
```

WKScriptMessageHandler.userContentController(_ userContentController: WKUserContentController,
didReceive message: WKScriptMessage) 関数を実装して受信したメッセージに対しての処理を実装します。

```swift
func userContentController(_ userContentController: WKUserContentController, didReceive message:
WKScriptMessage) {
    if(message.name == "loadHandler") {
        movieReward?.load()
    }
    if(message.name == "playHandler") {
        movieReward?.play()
    }
}
```

このコードでは、`loadHandler`と`playHandler`という2つのJavaScript Channelを設定し、それぞれでアドフリくんの動画リワード広告の読み込み、再生を行なっています。アドフリくんの動画リワード広告実装の詳細は[動画リワード実装方法](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/動画リワード実装方法)を参考にして下さい。

# iOS→Web連携方法

iOS側からWeb側にメッセージを送信する（アドフリくんSDKからのコールバック通知など）には、`WKWebView`の`evaluateJavaScript`関数を使用します。

## iOS側の実装

下記サンプルコードでは、アドフリくんSDKからのコールバックイベントに応じてWebページのタイトルを変更しています。

```swift
extension ViewController: ADFmyMovieRewardDelegate {
    func adsFetchCompleted(_ appID: String, isTestMode isTestMode_inApp: Bool, isManualMode: Bool) {
        // Web側のsetTitle関数に引数'広告取得成功'を送信
        webview?.evaluateJavaScript("setTitle('広告取得成功');");
    }
    
    func adsFetchFailed(_ appID: String, error: Error, adnetworkError: [AdnetworkError]) {
        // Web側のsetTitle関数に引数'広告取得失敗'を送信
        webview?.evaluateJavaScript("setTitle('広告取得失敗');");
    }
    // ... その他のコールバック処理
}
```

## Web側の実装

Web側では、JavaScript関数を定義してiOS側からのメッセージを受け取ります。

```html
    <script>
        // 連携テスト用にh1タグのテキストコンテンツを更新
        function setTitle(val) {
            var h1 = document.getElementById("title");
            h1.textContent = val;
        }
        // ... その他の関数
    </script>
```

この`setTitle`関数は、iOS側から渡された値でh1タグのテキストコンテンツを更新します。

# 全体のサンプルコード

上記で説明したWeb側とiOS側の実装を組み合わせたものが、以下の全体サンプルコードになります。

## Web側の実装

```html
<!DOCTYPE html>
<html lang="ja">
    <script>
        function setTitle(val) {
            var h1 = document.getElementById("title");
            h1.textContent = val;
        }
        function OnLoadClick() {
            webkit.messageHandlers.loadHandler.postMessage("");
        }
        function OnPlayClick() {
            webkit.messageHandlers.playHandler.postMessage("");
        }
    </script>
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width">
        <link rel="stylesheet" type="text/css" href="css/style.css">
    </head>
    <body>
        <h1 id="title">タイトル</h1>
        <script type="text/javascript" src="javascript/js.js"></script>
        <input type="button" value="動画ロード" onclick="OnLoadClick();"/><br />
        <input type="button" value="動画再生" onclick="OnPlayClick();"/><br />
    </body>
</html>
```

## iOS側の実装

```swift
import UIKit
import WebKit
class ViewController: UIViewController {
    var webview: WKWebView?
    var movieReward: ADFmyMovieReward?
    override func viewDidLoad() {
        super.viewDidLoad()
        if let url = URL(string: "Web側のURL") {
            let webCfg: WKWebViewConfiguration = WKWebViewConfiguration()
            let userController: WKUserContentController = WKUserContentController()
            userController.add(self, name: "loadHandler")
            userController.add(self, name: "playHandler")
            webCfg.userContentController = userController
            webview = WKWebView(frame: self.view.bounds, configuration: webCfg)
            self.view.addSubview(webview!)
            webview?.load(URLRequest(url: url))
            movieReward = ADFmyMovieReward.getInstance("アドフリくんの広告枠ID", delegate: self)
        }
    }
    deinit {
        movieReward?.dispose()
    }
}
extension ViewController: WKScriptMessageHandler {
    func userContentController(_ userContentController: WKUserContentController, didReceive message:
WKScriptMessage) {
        if(message.name == "loadHandler") {
            movieReward?.load()
        }
        if(message.name == "playHandler") {
            movieReward?.play()
        }
    }
}
extension ViewController: ADFmyMovieRewardDelegate {
    func adsFetchCompleted(_ appID: String, isTestMode isTestMode_inApp: Bool, isManualMode: Bool) {
        webview?.evaluateJavaScript("setTitle('広告取得成功');");
    }
    func adsFetchFailed(_ appID: String, error: Error, adnetworkError: [AdnetworkError]) {
        webview?.evaluateJavaScript("setTitle('広告取得失敗');");
    }
    func adsDidShow(_ appID: String, adnetworkKey: String) {
        webview?.evaluateJavaScript("setTitle('広告再生開始');");
    }
    func adsDidCompleteShow(_ appID: String) {
        webview?.evaluateJavaScript("setTitle('広告再生終了');");
    }
    func adsPlayFailed(_ appID: String, adnetworkError: AdnetworkError) {
        webview?.evaluateJavaScript("setTitle('広告再生失敗');");
    }
    func adsDidHide(_ appID: String, isRewarded: Bool) {
        if isRewarded {
            webview?.evaluateJavaScript("setTitle('広告を閉じた(報酬付与対象)');");
        } else {
            webview?.evaluateJavaScript("setTitle('広告を閉じた(報酬付与対象外)');");
        }
    }
}
```

