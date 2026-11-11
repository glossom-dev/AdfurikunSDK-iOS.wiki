# AdMobメディエーションを利用した実装方法
 AdMobメディエーションを経由して、アドフリくんの広告を配信するための実装手順です。<br>
 以下の手順に従って各広告の導入を進めてください。<br>
 詳細な仕様については、[AdMob公式ガイド](https://developers.google.com/admob/ios/mediate)も併せてご参照ください。

## 1. AdMob管理画面でのメディエーション作成
[[AdMob管理画面でメディエーションを作成]]のページを参考に、配信枠の作成と設定を行ってください。

## 2. AdMob SDKの実装
アプリケーションへのAdMob SDKの組み込みは、公式のマニュアルに沿って実施してください。<br>
参考: [AdMobの実装マニュアル](https://developers.google.com/admob/ios/quick-start?hl=ja)

## 3. AdMob メディエーションでのアドネットワーク導入
[[AdMobメディエーションでのSDK導入方法]]のページを参考に導入してください。<br>
同ページの手順を実施することで、以下の必要なSDK・アダプタの導入がすべて完了します。
- アドフリくんSDK
- 各アドネットワークSDK（および メディエーションアダプタ）

## 4. 広告のロード

### ① オプションの生成とリクエストへの付与
`AdfurikunAdnetworkExtra` のインスタンスを生成し、`GADRequest` の追加パラメーターとして設定します。

```swift
let extra = AdfurikunAdnetworkExtra()
// ※各プロパティの個別設定は任意です（詳細は手順②を参照）
// extra.loadTimeout = 3.0
let req = GADRequest()
req.register(extra)
```

### ② 拡張プロパティの設定（任意）
アドフリくん独自の機能（プライバシー設定やデバッグモードなど）を利用する場合は、生成した `AdfurikunAdnetworkExtra` インスタンスに対して以下のパラメータを任意で設定してください。

<details>
<summary><u><b>利用可能なプロパティ一覧</b></u></summary>

```objc
bool enagleDebugLog
```
Debug Logの出力有無を設定します。アドフリくんの動作を確認する際は `true` に設定してください。
```objc
float loadTimeout
```
広告読み込みのタイムアウト時間を設定します（単位：秒）。
```objc
NSNumber *hasUserConsent
```
GDPR関連の設定を行います。EU圏内のユーザーにのみ設定が必要で、それ以外の場合は設定不要または `nil` を指定します。
|設定値|説明|
 | :-: | :-: |
 |0|EU圏内のユーザーが個人情報使用について同意してない|
 |1|EU圏内のユーザーが個人情報使用について同意している|
```objc
NSNumber *childDirected
```
COPPA関連の設定を行います。対応が必要な場合のみ設定してください。
|設定値|説明|
 | :-: | :-: |
 |0|COPPAの対象外になるため、個人情報を使っての広告再生ができる|
 |1|COPPAに準じて個人情報を使わず広告を流すように設定|
```objc
bool setUserIsMinor
```
未成年（18歳未満）ユーザーに対する広告配信制限を設定します。<br>
`true` に設定すると、各アドネットワークの利用規約に従って配信を制限、または無効化します。<br>
詳しくは[[こちら | Privacy設定について#未成年ユーザーに対する特定アドネットワークの配信制限無効化について]]を参照してください。
```objc
NSDictionary *customParameter
```
再生時に送信する分析用データを設定します。ご利用の際はアドフリくん担当者までご相談ください。
```objc
NSNumber *soundState
```
広告の音声出力について設定します。<br>
※ デフォルトでは動画リワード・インタースティシャルは「音あり」、ネイティブは「音なし」です。
|設定値|説明|
 | :-: | :-: |
 |0|再生時にMute状態にする|
 |1|音が出るようにする|
```objc
NSDictionary<NSString *, NSNumber *> *adnetworkInformation
```
広告枠に設定済みのアドネットワークのうち、指定したものだけを指定した比率で配信します。<br>
[[開発サポート機能|開発サポート機能#配信情報修正機能]]の `ADFDebugUtility.setAdnetworkInformation` を、AdMobメディエーション経由で利用するためのものです。<br>
指定した値の意味は同ページをご確認ください。ここでは、AdMobメディエーション経由で利用する場合の差分のみ記載します。

- 広告枠IDの指定は不要です（AdMob管理画面でメディエーションに設定した広告枠が対象になります）。
- AdMob側がテストモードで動作している場合（テストリクエスト時）のみ有効です。
- ※ 本番のリリースビルド時には、必ず削除やコメントアウトをお願いいたします。

```swift
// AppLovin(6000)の配信比率を10、UnityAds(6001)の配信比率を20に設定する場合
extra.adnetworkInformation = ["6000": 10, "6001": 20]
```
</details>

### ③ パラメータを利用した広告の読み込み
手順①でオプションが付与された`GADRequest`インスタンス（下記例では「req」変数）を利用して、広告のロード処理を行います。

```swift
GADRewardedAd.load(withAdUnitID: rewardId, request: req) { (ad, error) in
    if let error = error {
        Utility.addLog("GADRewardedAd load error \(error)", into: self.textView)
    } else {
        self.reward = ad
        self.reward?.fullScreenContentDelegate = self
        Utility.addLog("\(self.reward?.responseInfo.adNetworkInfoArray.first?.adNetworkClassName ?? "") ロード成功", into: self.textView)
    }
}
```

## 5. アドフリくん広告の表示確認手順
[[AdMobメディエーション広告表示確認手順]]のページを参考に、広告の表示確認を行ってください。

## 6. 補足

### テストモードに関する補足
AdMob側がテストモードで動作している場合、アドフリくん側のSDKも自動的に連動してテストモードとして動作する仕様になっています。

### ネイティブ広告に関する注意

Google Mobile Ads (GMA) SDK 12.6.0以降で、AdMobメディエーション経由でアドフリくんのネイティブ広告を表示した場合、インプレッション計測時のコールバック (`NativeAdDelegate` の `nativeAdDidRecordImpression(_:)`) が呼ばれません。

なお、インプレッションはAdMob管理画面で正常に計測されます。

そのため、このコールバック内には、アプリの動作に必要な処理を実装しないでください。
