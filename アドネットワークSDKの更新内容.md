# アドネットワークSDKの更新内容

## Adfurikun 3.11.1

### AdColony

#### 4.7.2
* Added additional SKOverlay controls for creatives.

#### 4.7.1
* Fixed NSInvalidArgumentException exposed in 4.7.0

#### 4.7.0
* Internal communication adjustments to improve CPU usage and battery life
* Additional ad request safety to avoid potential timeouts
* Fixed issue where interstitial ad show attempts would fail without feedback when a network filter mismatch occurred
* Optimized data returned via collectSignals()
* Fixed edge case ad playback issues due to SKStoreProductController
* Internal file directory refactoring to reach parity with Android behavior
* Fixed race condition where asynchronous collectSignals() would return an empty String
* Removed public block interface and native ad view API
* Mac M1 emulator support
* Various other bug fixes and performance improvements

#### 4.6.1
* SKAdNetwork view-through attribution support
* Build requires Xcode 12.5

### AppLovin

#### 10.3.6
* Un-deprecate AppLovin MREC API.
* Fix ALDataCollector crash in custom mediation setup.
* Fix issue when showing StoreKit in landscape with no internet.

#### 10.3.5
* Add -[MAAd networkPlacement] API which represents the underlying ad's placement id.
* Fix ALStoreKitProductViewController crash.
* Fix ALRequestEncodingUtils crash.
* Fix isInitialized compilation warning.

#### 10.3.4
* Fix ALRequestEncodingUtils crash.

### Five 

#### 20210903
* FIVE iOS SDK の大幅なアップデートを行いました。

### Pangle

#### 3.9.0.8
* その他のバグが修正されました

#### 3.9.0.4
* テンプレート広告のパフォーマンスが向上しました
* バナーはリストビューで使用できます
* Playableドライブページを追加する
* Bannerのサポートは閉鎖されました
* 更新playableKit, 再生可能なクラッシュの問題を修正しました。
* その他のバグが修正されました

#### 3.8.1.0
* インセンティブ広告とフルスクリーン広告のネイティブ動的サポート
* Bidding呼び出しインタフェースは初期化が成功したかどうかを検出する
* debugモードでは、広告要求と広告から返された情報を出力します、インターフェイスの追加 
* 着地ページの広告効果の最適化
* SDKフルスクリーン、インセンティブシーンでのビデオスケール表示調整
* 偶々問題が解決する

## Adfurikun 3.10.1

### AppLovin

#### 10.2.0

* Add support for Terms of Service URL in the MAX consent flow as an optional value.
* Add support for Chinese traditional for the MAX consent flow.
* Use pod_target_config for PodSpec in lieu of user_target_xcconfig which is deprecated.
* Minor bug fixes and stability improvements.

#### 10.2.1
* MAX Consent flow updates.
* The SDK requires minimum Xcode version 12.0 to build.
* Mediation Debugger improvements.

#### 10.3.0
* Distribute SDK as a .xcframework to reduce binary size under < 100MB.
* Various MAX consent flow updates.
* Update error callback APIs to return first-class MAError object. * The new callback is - (void)didFailToLoadAdForAdUnitIdentifier:(NSString *)adUnitIdentifier withError:(MAError *)error;.
* Add new - (void)didPayRevenueForAd:(MAAd *)ad callback.
* Fix crash coming from our ALVASTVideoViewController class.

#### 10.3.1
* Fix user audio not resuming after an AppLovin fullscreen ad is finished.

#### 10.3.2
* Fix video pausing for ads that have playables with audio - issue introduced in 10.3.1

#### 10.3.3
* Add support for fixing various audio issues with fullscreen ads.
* Minor bug fixes and stability improvements.

### Nend

#### 7.0.5

* 動画広告のロードで稀にクラッシュする不具合を改修
* 動画広告のロードで稀にレスポンスが返らなくなる不具合を改修
* CoreLocation.framework, CoreMotion.framework を使用した情報取得処理を削除

#### 7.0.6
* 動画広告で誤った広告IDを設定してもロードが成功してしまう不具合を改修
* その他、内部処理の修正

### Tapjoy

#### 12.8.1
* SKAdNetwork 2.2 および View-Through Attribution をサポートしました (Xcode 12.5でビルドされたアプリについて).
* MRAID 広告で SKAdNetwork をサポートしました。
* SDK がサーバに送るリクエストのパラメータを追加。
* バグ修正と機能の向上

### UnityAds

#### 3.7.2
* Fixed warning when trying to access UIKit from background thread

#### 3.7.4
* Support for XCFramework code distribution
* Remove some warning messages

#### 3.7.5
* Improving .xcframework and .framework packaging

## Adfurikun 3.10.0.1

### Pangle

#### 3.7.0.6

* フルスクリーンとリワード動画のアプリバックグラウンド遷移によるエンドカード表示後のリワード取得可能問題の修正
* [network stringEncodingWithRequest]によるクラッシュ問題の修正
* メインスレッドのデッドロック問題の修正