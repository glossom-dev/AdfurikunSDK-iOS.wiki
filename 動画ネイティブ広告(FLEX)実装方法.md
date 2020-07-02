# 動画ネイティブ広告(FLEX)

## 実装準備
プロジェクトにSDKを追加していない場合、以下のいずれかの方法でSDKを追加してください。
* [[手動で追加する場合]]
* [[CocoaPodsを利用する場合]]

## アドフリくんのインポート
<details open>
<summary><u><b>Swift</b></u></summary>

```swift
import ADFMovieReward
```

</details>

<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
#import <ADFMovieReward/ADFmyMovieNativeAdFlex.h>
```

</details>

## 動画ネイティブ広告(FLEX)の初期化
`ADFmyMovieNativeAdFlex`クラスの`initializeWithAppID:`メソッドを呼び出して初期化を行います。<br>
“アドフリくん管理画面で発行された広告枠 ID” を引数に指定して下さい。<br>
`application:didFinishLaunchingWithOptions:`ライフサイクル等、アプリの開始直後に極力呼び出して下さい。

<details open>
<summary><u><b>Swift</b></u></summary>

```swift
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {


    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        ADFmyMovieNativeAdFlex.initialize(withAppID: 広告枠ID)
        
        return true
    }

〜〜〜〜〜〜〜〜〜
}
```

</details>

<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
@implementation AppDelegate


- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    [ADFmyMovieNativeAdFlex initializeWithAppID:広告枠ID];
    return YES;
}

```

</details>



## 動画ネイティブ広告(FLEX)のロード
`ADFmyMovieNativeAdFlex`クラスの`getInstance:delegate:`メソッド(static)を呼び出し、`ADFmyMovieNativeAdFlex`クラスのインスタンスを受けとります。<br>
`load`メソッドを呼ぶことでロードが開始されます。<br>
ロードの成功、失敗の結果は`ADFmyMovieRewardDelegate`デリゲートコールバックで確認できます。<br>

<details open>
<summary><u><b>Swift</b></u></summary>

```swift
class ViewController: UIViewController {

    private var nativeFlex: ADFmyMovieNativeAdFlex?

    override func viewDidLoad() {
        super.viewDidLoad()

        nativeFlex = ADFmyMovieNativeAdFlex.getInstance(広告枠ID, delegate: self)
        nativeFlex?.load()
    }
}

extension ViewController: ADFmyMovieRewardDelegate {
    func adsFetchCompleted(_ appID: String, isTestMode isTestMode_inApp: Bool) {
        //広告ロード成功
    }

    func adsFetchFailed(_ appID: String, error: Error?) {
        //広告ロード失敗
    }
}
```

</details>

<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
@interface ViewController () <ADFmyMovieRewardDelegate>
@property (nonatomic) ADFmyMovieNativeAdFlex * nativeFlex;
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    self. nativeFlex = [ADFmyMovieNativeAdFlex getInstance:広告枠ID delegate:self];
    [self. nativeFlex load];
}

- (void)AdsFetchCompleted:(NSString *)appID isTestMode:(BOOL)isTestMode_inApp {
    //広告取得成功時に呼ばれます
}

- (void)AdsFetchFailed:(NSString *)appID error:(NSError *)error {
    //広告取得失敗時に呼ばれます
}

@end

```

</details>


## 動画ネイティブ広告(FLEX)の表示
デリゲートで広告ロード成功通知を受け取った後、動画再生開始メソッドを呼びます。

<details open>
<summary><u><b>Swift</b></u></summary>

```swift
if nativeFlex.isPrepared() {
    nativeFlex.play(withPresenting: self)
}
```

</details>

<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
if ([self.nativeFlex isPrepared]) {
    [self.nativeFlex playWithPresentingViewController:self];
}
```

</details>



・再生準備が完了したアドネットワークの中から、1つ動画が選択されます。<br>
・再生が完了(あるいは失敗)したアドネットワークは、自動的に次の動画読み込みが行われます。

## デリゲートメソッドを実装する

<details open>
<summary><u><b>Swift</b></u></summary>

```swift
extension ViewController: ADFmyMovieRewardDelegate {
    //広告ロード成功時に呼ばれます。
    func adsFetchCompleted(_ appID: String!, isTestMode isTestMode_inApp: Bool) {
    }
    //広告ロード失敗時に呼ばれます。
    func adsFetchFailed(_ appID: String!, error: Error!) {
    }
    //広告表示開始時に呼ばれます。
    func adsDidShow(_ appID: String!, adNetworkKey: String!) {
    }
    //広告表示失敗時に呼ばれます。
    func adsPlayFailed(_ appID: String!) {
    }
    //広告を最後まで視聴した時に呼ばれます。
    func adsDidCompleteShow(_ appID: String!) {
    }
    //広告を閉じた時に呼ばれます。
    func adsDidHide(_ appID: String!) {
    }
}
```


</details>

<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
//広告ロード成功時に呼ばれます。
- (void)AdsFetchCompleted:(NSString *)appID isTestMode:(BOOL)isTestMode_inApp {
}
//広告ロード失敗時に呼ばれます。
- (void)AdsFetchFailed:(NSString *)appID error:(NSError *)error {
}
//広告表示開始時に呼ばれます。
- (void)AdsDidShow:(NSString *)appID adNetworkKey:(NSString *)adNetworkKey {
}
//広告表示失敗時に呼ばれます。
- (void)AdsPlayFailed:(NSString *)appID {
}
//広告を最後まで視聴した時に呼ばれます。
- (void)AdsDidCompleteShow:(NSString *)appID {
}
//広告を閉じた時に呼ばれます。
- (void)AdsDidHide:(NSString *)appID {
}
```

</details>
