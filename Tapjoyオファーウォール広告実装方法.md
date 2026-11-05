# アドフリくん管理画面で広告枠を発行
アドフリくん管理画面で広告枠の追加をする際に、バナー種類「オファーウォール」を選択します。<br>
追加した広告枠の設定画面に入り、「オファーウォール利用申請」を選択する事でTapjoyオファーウォールの広告枠が発行されます。

# Tapjoyオファーウォール広告を実装
Tapjoy SDKの導入、オファーウォール広告表示の実装を行います。詳細は、[公式ドキュメント](https://docs.unity.com/en-us/grow/offerwall/ios)を参考にして下さい。<br>
また、サーバー間の成果通知の実装については、[こちら](https://docs.unity.com/ja-jp/grow/offerwall/monetization/virtual-currency/self-managed-currency)を参考にして下さい。<br>
※ 本ドキュメントの動作確認TapjoySDKバージョン: 13.4.1

## Tapjoy SDK導入

### CocoaPodsを利用する場合
Tapjoy を利用する場合には、Podfile に下記のように付け加えます

```
pod 'TapjoySDK'
```

### Swift Package Managerを利用する場合
「File > Add Packages Dependancies」を開きます。 上部右の検索バーに以下レポジトリ をペーストし、「Add Package」を選択します。

```
https://github.com/Tapjoy/swift-packages.git
```

## Tapjoyオファーウォール広告表示の実装
### 1. Tapjoy Connectを実装
Tapjoy connect をアプリに実装します｡ これにより、アプリからTapjoy SDK を"起動"します。
Tapjoy SDK Keyはアドフリくん管理画面で発行された「sdk_key」を使用して下さい。
Tapjoy connect関数の呼び出しは、アプリケーションのデリゲートファイルの application:didFinishLaunchingWithOptions メソッドで呼び出して下さい。

実装例

<details open>
<summary><u><b>Swift</b></u></summary>

```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

    NotificationCenter.default.addObserver(self, selector: #selector(AppDelegate.tjcConnectSuccess(notif:)), name: NSNotification.Name(rawValue: TJC_CONNECT_SUCCESS), object: nil)

    NotificationCenter.default.addObserver(self, selector: #selector(AppDelegate.tjcConnectFail(notif:)), name: NSNotification.Name(rawValue: TJC_CONNECT_FAILED), object: nil)

    NotificationCenter.default.addObserver(self, selector: #selector(AppDelegate.tjcConnectWarning(notif:)), name: NSNotification.Name(rawValue: TJC_CONNECT_WARNING), object: nil)
    
    //デバッグログを出力。開発用途にのみ有効にします｡ パブリッシュする前に必ず無効にして下さい｡
    Tapjoy.loggingLevel = .debug

    //Self‑Managed 通貨を使用する場合は、connect フラグを使ってユーザー ID を設定する必要があります。
    let connectFlags = [TJC_OPTION_USER_ID : "<USER_ID_HERE>"]
    
    Tapjoy.connect("SDK_KEY_GOES_HERE", options: connectFlags)
    
    return true
}

@objc func tjcConnectSuccess(notif: NSNotification) {
    NSLog("Tapjoy connect succeeded")
}

@objc func tjcConnectFail(notif: NSNotification) {
    if let error = notif.userInfo?[TJC_CONNECT_USER_INFO_ERROR] as? NSError {
        let code = error.code
        let message = error.localizedDescription
        if let underlyingError = error.userInfo[NSUnderlyingErrorKey] as? NSError {
            let underlyingErrorMessage = "\nUnderlying Error: \(underlyingError.code) - \(underlyingError.localizedDescription)"
            NSLog(underlyingErrorMessage);
        }
    }
}

@objc func tjcConnectWarning(notif: NSNotification) {
    var message = "Tapjoy Connect Warning"
    if let error = notif.userInfo?[TJC_CONNECT_USER_INFO_ERROR] as? NSError {
        message.append("\nError: \(error.code) - \(error.localizedDescription)")
        if let underlyingError = error.userInfo[NSUnderlyingErrorKey] as? NSError {
            message.append("\nUnderlying Error: \(underlyingError.code) - \(underlyingError.localizedDescription)")
        }
    }
}
```

</details>

<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(tjcConnectSuccess:) name:TJC_CONNECT_SUCCESS object:nil];
    [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(tjcConnectFail:) name:TJC_CONNECT_FAILED object:nil];
    [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(tjcConnectWarning:) name:TJC_CONNECT_WARNING object:nil];

    //デバッグログを出力。開発用途にのみ有効にします｡ パブリッシュする前に必ず無効にして下さい｡
    [Tapjoy setLoggingLevel:TJLoggerLevelDebug];
    
    //Self‑Managed 通貨を使用する場合は、connect フラグを使ってユーザー ID を設定する必要があります。
    NSDictionary *connectFlags = @{TJC_OPTION_USER_ID : @"<USER_ID_HERE>"};
    
    [Tapjoy connect:@"SDK_KEY_GOES_HERE" options:connectFlags];

    return YES;
}

- (void)tjcConnectSuccess:(NSNotification *)notifyObj 
{
    NSLog(@"Tapjoy connect succeeded");
}

- (void)tjcConnectFail:(NSNotification *)notifyObj 
{
    NSError *error = notifyObj.userInfo[TJC_CONNECT_USER_INFO_ERROR];
    NSInteger code = error.code;
    NSString *message = error.localizedDescription;
    NSString *underlyingErrorMessage = underlyingError != nil ? [NSString stringWithFormat:@" - %li %@", underlyingError.code, underlyingError.localizedDescription] : @""; 
    NSLog(@"%@", underlyingErrorMessage);
}

- (void)tjcConnectWarning:(NSNotification *)notifyObj 
{
    NSError *error = notifyObj.userInfo[TJC_CONNECT_USER_INFO_ERROR];
    NSError *underlyingError = error.userInfo[NSUnderlyingErrorKey];
}
```

</details>

コンパイルを行い、アプリを実行して下さい｡ 実装が正しい場合は下記のようなログが出力されます。

```
2020-01-29 16:01:55.422 Storyteller Roller[25869:1433019] [TJLog level: 4] Connect success with type:0
```

### 2. プレイスメントをリクエストする実装

ファイル先頭で TJPlacement.h をインポートします｡

<details>
<summary><u><b>Swift</b></u></summary>

```objc
// ブリッジング ヘッダーによりインポートは自動的に行われています｡
```

</details>
<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
#import <Tapjoy/TJPlacement.h>
```

</details>

TJPlacementクラスにプレイスメント名を指定して初期化してインスタンスを作成します｡ プレイスメント名はアドフリくん管理画面で発行された「placement_id」を使用して下さい。 また、デリゲートを実装してコールバックを受け取れます(以下で説明します)。

<details open>
<summary><u><b>Swift</b></u></summary>

```swift
let p = TJPlacement(name: "プレイスメント名", delegate: self)
p?.requestContent()
```

</details>

<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
TJPlacement *p = [TJPlacement placementWithName:@"プレイスメント名" delegate:self];
[p requestContent];
```

</details>

※ コンテンツをリクエストする前に、Tpajoy connectコールが成功しているようにして下さい｡ TJC_CONNECT_SUCCESS通知を受ける前にコンテンツをリクエストしないようにして下さい。

### 3. TJPlacementのコールバックを実装
コンテンツリクエストのステータスのフィードバックを得るには、下記の TJPlacementDelegate のメソッドを実装します｡

<details open>
<summary><u><b>Swift</b></u></summary>

```swift
func requestDidSucceed(_ placement: TJPlacement!) {} // プレイスメント送信自体が成功した時にコールされます。表示する広告有無ではありません。
func requestDidFail(_ placement: TJPlacement!, error: Error!) {}
func contentIsReady(_ placement: TJPlacement!) {} //コンテンツが表示可能になって時にコールされます。
func contentDidAppear(_ placement: TJPlacement!) {}
func contentDidDisappear(_ placement: TJPlacement!) {}
```

</details>

<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
- (void)requestDidSucceed:(TJPlacement*)placement{}  // プレイスメント送信自体が成功した時にコールされます。表示する広告の有無ではありません。
- (void)requestDidFail:(TJPlacement*)placement error:(NSError*)error{}
- (void)contentIsReady:(TJPlacement*)placement{} //コンテンツが表示可能になって時にコールされます。
- (void)contentDidAppear:(TJPlacement*)placement{} 
- (void)contentDidDisappear:(TJPlacement*)placement{}
```

</details>

### 4. プレイスメントの表示
コンテンツを表示するには、show メソッドを呼び出します。

<details open>
<summary><u><b>Swift</b></u></summary>

```swift
if (p.isContentReady) {
    p.showContent(with: nil)
} else {
  //handle situation where there is no content to show, or it has not yet downloaded.
}
```

</details>

<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
if (p.isContentReady) {
   [p showContentWithViewController: nil];
}
else {
  //handle situation where there is no content to show, or it has not yet downloaded.
}
```

</details>
