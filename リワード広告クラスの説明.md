# ADFmyMovieReward
## クラスメソッド

```objc
+ (BOOL)isSupportedOSVersion;
```
サポート対象のiOSバージョンの場合trueを返します。

---
```objc
+ (void)initializeWithAppID:(NSString *)appID;
+ (void)initializeWithAppID:(NSString *)appID option:(NSDictionary*)option;
```
パラメータ | 説明
:--- | :---
`appID` | 対象の広告枠ID

アドフリくん動画リワードの初期化を行います。
(既に読込開始している広告枠を指定した場合は、既存の読込が継続されます。)

---

```objc
+ (ADFmyMovieReward *)getInstance:(NSString *)appID delegate:(id<ADFmyMovieRewardDelegate>)delegate;
```
パラメータ | 説明
:--- | :---
`appID` | 対象の広告枠ID
`delegate` | デリゲート(後述)を実装したクラスのインスタンス

アドフリくん動画リワードのインスタンスを受け取ります。

---

```objc
+ (void)disposeAll;
```
アドフリくんSDKに保存されているADFmyMovieRewardインスタンスを全て破棄します。(disposeAll、インスタンスごとにdispose関数を呼ばない場合、メモリリークの原因になります。)

## インスタンスメソッド
```objc
-(void)load;
```
各アドネットワークの広告ロードを開始します。

---

```objc
-(BOOL)isPrepared;
```
広告が表示できる状態の場合trueを返します。

---

```objc
-(void)play;
-(void)playWithCustomParam:(NSDictionary*)param;
-(void)playWithPresentingViewController:(UIViewController *)viewController;
-(void)playWithPresentingViewController:(UIViewController *)viewController customParam:(NSDictionary*)param;
```

パラメータ | 説明
:--- | :---
`appID` | 対象の広告枠ID
`param ` | イベントにparam情報が送信されます
`viewController ` | アプリ最前面viewのUIViewController、基本的に「self」

広告を表示します。再生準備が完了したアドネットワークの中から、1つ動画が選択されます。
引数の無いplay関数を使うとアドフリSDKで一番上にあるViewControllerを取得して使用します。

---

```objc
-(void)dispose;
```
アドフリくんSDKに保持されたADFmyMovieRewardインスタンスを破棄します。ADFmyMovieRewardインスタンスを使わなくなった場合、dispose関数を呼び出して下さい。

---

# ADFmyMovieRewardDelegate

```objc
- (void)AdsFetchCompleted:(NSString *)appID isTestMode:(BOOL)isTestMode_inApp;
```
パラメータ | 説明
:--- | :---
`appId` | 広告枠ID
`isTestMode_inApp` | (この機能は現在未実装で、常にYESを返します)

広告のロード成功時に呼ばれます。

---

```objc
- (void)AdsDidShow:(NSString *)appID adNetworkKey:(NSString *)adNetworkKey;
```
パラメータ | 説明
:--- | :---
`appID` | 広告枠ID
`adnetworkKey` | 再生を開始したアドネットワークのアドネットワークキー

広告の再生開始時に呼ばれます。

---

```objc
- (void)AdsDidCompleteShow:(NSString *)appID;
```
パラメータ | 説明
:--- | :---
`appID` | 広告枠ID

広告を最後まで視聴した時に呼ばれます。(アドネットワークによって呼ばれるタイミングが異なる場合がございます)

---

```objc
- (void)AdsDidHide:(NSString *)appID;
```
パラメータ | 説明
:--- | :---
`appID` | 広告枠ID

広告を閉じた時に呼ばれます。

---

```objc
- (void)AdsFetchFailed:(NSString *)appID error:(NSError *)error;
```

パラメータ | 説明
:-- | :--
`appID` | 広告枠ID
`error` | エラー情報

error.code | 説明
:-- | :--
ADF_FETCH_ERROR_CODE_OUTOFSTOCK | ADNWから在庫が返却されなかった場合
ADF_FETCH_ERROR_CODE_NOADNETWORK | 配信設定において利用可能なADNWが一つもなかった場合
ADF_FETCH_ERROR_CODE_ALREADY_LOADING | 前回のLoadingがまだ完了してない場合

広告ロード失敗時に呼ばれます。

---

```objc
- (void)AdsPlayFailed:(NSString *)appID;
```
パラメータ | 説明
:--- | :---
`appID` | 広告枠ID

動画の再生が失敗した場合に呼ばれます。