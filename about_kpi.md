# KPI集計について

アドフリくんでは、アプリケーションのアクションをEventとして送信して、KPI分析のデータとして活用することができます。下記の機能についての詳細内容はお問い合わせください。

## Method説明
```objc
ADFEventSender Class

+ (void)sendApplicationLogWithDefinition:(ApplicationLog)log;
+ (void)sendApplicationLogWithDefinition:(ApplicationLog)log appId:(NSString * _Nullable)appId;
```

ADFEventSenderクラスのClass Methodとして**sendApplicationLogWithDefinition**という関数があります。enum typeのApplicationLog Typeで定義されているアプリケーションのアクションをパラメータとして呼び出すとアドフリくんSDKはKPI分析用のデータを送信します。

当APIを使う前に、必ず広告枠IDに対して、初期化処理を行ってください。

ApplicationLogについては下記のテーブルをご参考ください。

### アプリケーションアクションの定義について

|ApplicationLog|説明|
| :--: | :-- |
|ApplicationLogShowCMPopup|広告を再生するボタンが表示された時|
|ApplicationLogClickCMPopup|ユーザーが再生ボタンをタッチした時|
|ApplicationLogNotReadyAlert|広告の準備が間に合わなくて、アプリケーションの方でユーザーに広告の準備ができなかったことをポップアップで表示した時|
|ApplicationLogRewardCompleted|広告再生完了後、アプリケーションで報酬付与を成功した時|
|ApplicationLogRewardError|広告再生完了後、アプリケーションで報酬付与を失敗した時|
|ApplicationLogBeforeShowCMPage |広告視聴するポップアップが表示される1つ前の画面（UIViewController）が表示された時|
|ApplicationLogOnShowCMPage|アプリ側で広告設置しているページが表示された時|

## Sample Code

```Swift
    private let appId = "000000000"
    
    override func viewDidLoad() {
        super.viewDidLoad()

        ADFmyMovieReward.initialize(withAppID: appId)
        ADFEventSender.sendApplicationLog(withDefinition: .onShowCMPage, appId: appId)
    }
     
    @IBAction func clickCMPopupButtonTouched(_ sender: Any) {
        ADFEventSender.sendApplicationLog(withDefinition: .clickCMPopup, appId: appId)
    }


```

## 再生時の追加情報送信

再生情報の中にアプリケーションのユーザー情報など追加情報を設定することでKPI分析を行う際により正確・多様な分析ができるようになります。

再生関数のCustom Parameterという引数を使って追加情報送信ができます。

```Swift
  let customParam = ["user_hash": "abcdef"]
  movieReward.play(withPresenting: self, customParam: customParam)
```

Custom ParameterはDictionaryタイプでキーは別途決められたものはありませんので、実装の前にGlossomの担当者とご相談下さい。また、よく使われるキーは下記になります。

|キー|説明|
| :--: | :-- |
|user_hash|アプリケーションに登録されているユーザーID、またはそれに相当するHash値|

## DAUの計測

アプリケーション起動時に`AdfurikunSdk.logApplicationLaunched`関数を呼び出す事で、より正確なDAUを計測できます。


```Swift
    let appIdList = ["000000000", "111111111", "222222222"]
    let userId = "sample_user_id"
    AdfurikunSdk.logApplicationLaunched(appIdList, userId: userId)
```

|パラメータ|説明|
| :--: | :-- |
|appIdList|DAUを計測する全ての広告枠IDを含む配列|
|userId|アプリケーション側で発行する、ユーザーを一意に識別するID。`nil`を指定した場合は、アドフリくんSDK側で自動的に発行されるIDが使用されます|
