# AdMobメディエーションを利用した実装方法
 AdMobメディエーションを利用してアドフリくんの広告を表示することができます。<br>
 実装手順に従い、各広告を導入してください。<br>
 追加情報については、[AdMob公式ガイド](https://developers.google.com/admob/ios/mediate)を参照してください。


 ## AdMob管理画面でメディエーションを作成<a id="admob-01"></a>
 ※ 詳細は[Google AdMob ヘルプ](https://support.google.com/admob/answer/13407144?hl=ja)を参照してください。
 #### 1. メニューからメディエーションを選択して「メディエーショングループを作成」を行います。<br>
 ![AdMob_Custom](images/AdMobMediation/1-1-1.png)
 
 #### 2. 広告フォーマットとプラットフォームを選択します。
 ![AdMob_Custom](images/AdMobMediation/1-1-2.png)
 ### 広告種類によるAdMobの広告フォーマット

 |広告種類|AdMobの広告フォーマット|
 | :-: | :-: |
 |動画リワード|リワード|
 |インタースティシャル|インタースティシャル|
 |アプリ起動時広告|アプリ起動|
 |ネイティブ|ネイティブアドバンス|
 |レクタングル|バナー|
 |モバイルバナー|バナー|

 #### 3. 必要な情報を入力し、広告ユニットを追加します。
  ![AdMob_Custom](images/AdMobMediation/1-1-3.png)
- 「名前」には任意の文字を入力してください。
- 「セグメント分割」の「IDFA使用の可否」には「すべて」を選択で問題ありません。

 #### 4. 広告のソースから「カスタムイベントを追加」を行います。<br>
 ![AdMob_Custom](images/AdMobMediation/1-1-4.png)

 #### 5. カスタムイベントの「ラベル」と「eCPM」を設定します。<br>
 ![AdMob_Custom](images/AdMobMediation/1-1-5.png)
 - 「ラベル」には任意の文字を入力してください。
 - 「手動 eCPM」に設定する値についてはお問い合わせください。
 
 #### 6. 「マッピングを追加」を選択します。
 ![AdMob_Custom](images/AdMobMediation/1-1-6.png)
 
 #### 7. 以下の「広告種類によるClass nameとParameter」を参考に、広告ユニットのマッピングから「Class name」と「Parameter」を設定します。
 
 ### 広告種類によるClass nameとParameter
 
 * Class nameは[Android](https://github.com/glossom-dev/AdfurikunSDK-Android/wiki/AdMobメディエーション実装方法#広告種類によるclass-nameとparameter)と異なるのでご注意下さい。


 |広告種類|Class name|Parameter|
 | :-: | :-: | :-: |
 |動画リワード|AdfurikunAdMobReward|アドフリくんの広告枠ID|
 |インタースティシャル|AdfurikunAdMobInterstitial|アドフリくんの広告枠ID|
 |アプリ起動時広告|AdfurikunAdMobAppOpenAd|アドフリくんの広告枠ID|
 |ネイティブ|AdfurikunAdMobNativeAd|アドフリくんの広告枠ID|
 |レクタングル|AdfurikunAdMobRectangle|アドフリくんの広告枠ID|
 |モバイルバナー|AdfurikunAdMobBanner|アドフリくんの広告枠ID|
 
 ![AdMob_Custom](images/AdMobMediation/1-1-7.png)
 - 「マッピング名」には任意の文字を入力してください。
 - 「ネットワーク eCPM」は空欄のままで問題ありません。
 
 #### 8. 「Done」を選択し、マッピング情報を適応します。
 ![AdMob_Custom](images/AdMobMediation/1-1-8.png)

 ## AdMobMediationAdapterフォルダをプロジェクトに追加
 
 ### CocoaPodsで導入
 
AdfurikunSDK-iOSを導入して全てのアドネットワークが導入されてもDefaultではAdMobMediationAdapterは導入されません。ですので、次のように明示的にAdfurikunSDKのSubspecとして導入を行なってください。
 
 ```
pod 'AdfurikunSDK-iOS/AdMobMediationAdapter'
 ```
 
 ### 手動導入
 
 もし、アドフリくんSDKを手動で導入する場合にはAdMobMediationAdapterも手動で導入をしてください。
 
 1. adnetworkフォルダにある「AdMobMediationAdapter」をXcodeプロジェクトに追加します。<br>
 
 2. SwiftのProjectの場合にはBridging HeaderでAdfurikunAdnetworkExtraファイルのPathを追加する必要があります。
 
 ```
 #import "../../MovieRewardSample/adnetworks/AdMobMediationAdapter/AdfurikunAdnetworkExtra.h"
 ```

Path情報は一例なので各自のProjectに合わせて指定をしてください。

 ## AdMobの実装
 
AdMobの実装方法通りにアプリケーションの方で実装をしてください。<br>
[AdMobの実装マニュアル](https://developers.google.com/admob/ios/quick-start?hl=ja)<br>
 
 ## アドフリくんSDKの機能設定

AdMobメディエーションでアドフリくんSDKがサポートする機能を使う場合には、AdfurikunAdnetworkExtra Classを使うことで実装ができます。

1. AdfurikunAdnetworkExtra Objectを生成して必要なPropertyを設定します。

```swift
let extra = AdfurikunAdnetworkExtra()
extra.enagleDebugLog = true;
extra.loadTimeout = 3.0
```

アドフリくんの機能とPropertyは次のようになっています。

---

```objc
bool enagleDebugLog
```
Debug Log出力有無を設定します。アドフリくんの動作を確認するためにはTrueに設定してください。

---

```objc
float loadTimeout
```
広告読み込みのタイムアウトを設定します。単位は秒になっています。

---

```objc
NSNumber *hasUserConsent
```
GDPR関連の設定を行います。EU圏内のユーザーの場合のみ設定が必要で、それ以外の地域では設定を行わないか、nil を指定してください。

|設定値|説明|
 | :-: | :-: |
 |0|EU圏内のユーザが個人情報使用について同意してない|
 |1|EU圏内のユーザが個人情報使用について同意している|

---

```objc
NSNumber *childDirected
```
COPPA関連内容を設定します。COPPA対応が必要な場合のみ設定をしてください。

|設定値|説明|
 | :-: | :-: |
 |0|COPPAの対象外になるため、個人情報を使っての広告再生ができる|
 |1|COPPAに準じて個人情報を使わず広告を流すように設定|

---

```objc
bool applicationIsForChild
```
アプリケーションが子供向けの場合、特定のAdnetworkが動作しないようにします。

現在のアドフリくんSDKでは次のアドネットワークが対象になります。

停止されるアドネットワーク | 
:--- | 
AppLovin | 

---

```objc
NSDictionary *customParameter
```
再生時に送信する分析用のデータを設定します。設定が必要な場合は、アドフリくん担当者と相談のうえでご利用ください。

---

```objc
NSNumber *soundState
```
広告の音を出力設定をします。デフォルト設定ではリワード、インタースティシャルは音有り、ネイティブは音無しです。

|設定値|説明|
 | :-: | :-: |
 |0|再生時にMute状態にする|
 |1|音が出るようにする|

---

AdMobがTest Modeとして動作すると、アドフリくんも同じくTest Modeとして動作します。Test Modeをオンにする方法についてはAdMobのマニュアルを参考してください。

2. 生成したObjectをGADRequest Objectに設定します。

前の手順で生成したAdfurikunNetworkExtra ObjectをGADRequest Objectに設定します。

```swift
        let req = GADRequest()
        req.register(extra)
```

3. 各広告タイプの読み込みを行う際にGADRequestをパラメータとして設定します。

広告の読み込みを行うときのパラメータとしてGADRequestを設定します。

```swift
        GADRewardedAd.load(withAdUnitID: rewardId,
                           request: req) { (ad, error) in
            if let error = error {
                Utility.addLog("GADRewardedAd load error \(error)", into: self.textView)
            } else {
                self.reward = ad
                self.reward?.fullScreenContentDelegate = self
                Utility.addLog("\(self.reward?.responseInfo.adNetworkInfoArray.first?.adNetworkClassName ?? "") ロード成功", into: self.textView)
            }
        }
```
