# アドネットワークSDKの更新内容

## Adfurikun 3.12.0

### AppLovin

#### 10.3.7
* Fix iPad 14.7 / 14.8 crash in ALTaskProcessAdResponse.
* Increase stability of users being granted AppLovin rewards.
* Increase stability of test mode.
* Other bug fixes and stability improvements.

### Five

#### 20211028
* FADInterstitial に close API を追加しました。

### Nend

#### 7.1.0
* インタースティシャル広告で dismiss() メソッドで広告を閉じた場合クラッシュする不具合を修正
* NADInterstitialLoadingDelegate プロトコルと NADInterstitialClickDelegate プロトコル内の一部メソッドのオプショナルの設定を修正

### Pangle

#### 4.1.0.2
* BUVideoAdView内のplayerSeekToTimeメソッドの削除
* IV＆RV動画のローディング時間の短縮
* 広告動画再生完了後にアプリ音声が再生されない問題の修正 
* 動画広告と音楽の音声干渉問題の改善

#### 4.0.0.5
* 既知のクラッシュ修正

#### 4.0.0.2
* クラッシュ モニターの追加
* 支える SKAN 3.0
* 画面回転モジュールの再構築
* その他のバグが修正されました

### Vungle

#### 6.10.5
* Addressed a race condition occurring on iOS 15.1 that was preventing SDK from initializing.
* Addressed instances where adMarkup can be nil for VungleSDKHBDelegate callbacks
* SDK compiled using Xcode 12.5

#### 6.10.4
* Fixed crashes related to SDK upgrades.
* Fixed an issue where the publisher dashboard mute setting was getting reset at the SDK level.
* Other minor bug fixes and stability improvements.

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