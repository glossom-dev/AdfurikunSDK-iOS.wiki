# KPI集計について

動画Rewardに対して、アプリケーションのアクションをEventとして送信して、KPI分析のデータとして活用することができます。下記の機能についての詳細内容はお問い合わせください。

---
```objc
-(void)showAdPlayButton;
```

アプリケーションが広告を再生しようとする際、広告の準備が間に合わなかった時にアドフリくんのイベントとして送信することができます。当機能は必要に応じて呼び出すことで、必要性についてはお問い合わせください。

イベント送信に成功した場合trueを返します。

```objc
-(BOOL)rewardCompleted:(BOOL)result;
```

パラメータ | 説明
:--- | :---
`result` | Reward処理に成功したかどうか

広告再生後、成果報酬としてReward処理がアプリケーションで完了した場合、この関数を呼び出すことでアドフリくんのイベントとして送信することができます。当機能は必要に応じて呼び出すことで、必要性についてはお問い合わせください。

イベント送信に成功した場合trueを返します。

---
```objc
-(BOOL)notReadyAlert;
```

アプリケーションが広告を再生しようとする際、広告の準備が間に合わなかった時にアドフリくんのイベントとして送信することができます。当機能は必要に応じて呼び出すことで、必要性についてはお問い合わせください。

イベント送信に成功した場合trueを返します。

---

```objc
-(void)dispose;
```
アドフリくんSDKに保持されたADFmyMovieRewardインスタンスを破棄します。ADFmyMovieRewardインスタンスを使わなくなった場合、dispose関数を呼び出して下さい。

---

# ADFmyMovieRewardDelegate

```objc
- (void)AdsFetchCompleted:(NSString *)appID isTestMode:(BOOL)isTestMode_inApp;
- (void)AdsFetchCompleted:(NSString *)appID isTestMode:(BOOL)isTestMode_inApp isManualMode:(BOOL)isManualMode;

```
パラメータ | 説明
:--- | :---
`appId` | 広告枠ID
`isTestMode_inApp` | (この機能は現在未実装で、常にYESを返します)
`isManualMode` | 広告枠のロードモードが手動モードの場合YESを返します。

広告のロード成功時に呼ばれます。

ロードモードについては、[ロードモードの説明](リワード広告実装のベストプラクティス.md)を参考してください。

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