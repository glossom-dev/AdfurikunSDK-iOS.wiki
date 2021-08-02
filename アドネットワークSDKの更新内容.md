# アドネットワークSDKの更新内容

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