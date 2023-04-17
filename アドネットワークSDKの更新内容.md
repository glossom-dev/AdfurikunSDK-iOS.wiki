# アドネットワークSDKの更新内容

## Adfurikun 3.18.0

### AppLovin

#### 11.8.2
* Redesign native ad templates.
* Ensure MAAd in didPayRevenueForAd: callback is up-to-date with latest ad data.
* Minor bug fixes and improvements.

#### 11.8.1
* Fix app hangs from -[ALVideoPlayer durationSeconds].
* Minor bug fixes and improvements.

#### 11.8.0
* Add support for Direct Sold native ad VAST videos.
* Creative Debugger will now include user id for ad reports, to be used for Ad Review User Journey.
* Fix native banners not centered.
* Add support for passing extra info from adapters to ad callbacks.

#### 11.7.1
* Add back Xcode 13.2.1 support.
* Add support for native ad star ratings for manual integrations (docs).
* Add support for star rating for ALX native ads.
* Reduce disk writes.
* Fix SDK's initialization callback not firing when there is no connectivity.
* Fix Creative Debugger unable to close.

#### 11.7.0
* The consent flow (ALConsentFlowSettings) is officially deprecated and will be removed in the next SDK release.
* Add support for native ad star ratings for manual integrations (docs).
* Fix EXC_BAD_ACCESS crash.
* Add support to Mediation Debugger to be able to share the correct SKAdNetwork Info.plist XML if currently invalid.
* Fix various app-ads.txt Mediation Debugger issues.
* Other performance enhancements and fixes.

#### 11.6.1
* Fix Mediation Debugger app-ads.txt error.
* Fix edge case on first sessions only where loadAd() may not return a callback depending on network conditions.
* Fix incorrect/larger -[MAAd requestLatency] values.
* Memory leak fixes.

### Five

#### 20230215
* 内部ロジックを改善しました。

#### 20221226
* サポートする下限iOSバージョンを11に引き上げました。
* 非推奨APIのFADDelegateを削除しました。移行が済んでいない方はマイグレーションガイド (opens new window)を参考に移行してください。
* 内部ロジックを改善しました。

### IronSource

#### 7.3.0
* Test suite (beta) support
* Support XCode 14.2 for iOS
* Change the minimum supported iOS version to iOS 10
* Remove core location framework from ironSourceSDK podspec
* Add APS to the integration helper
* Add crash protections and bug fixes
* Adapters Compatibility Breakage
* Find all deprecated and removed APIs here.
* Important! This SDK version requires you to update all your network adapters to the latest version

#### 7.2.7
* Support for banner callbacks per instance which will allow multiple loads of different instances under third party mediations
* Bug fix for banner display under third party mediations
* Add the ability to support async token for mediated networks

### Mintegral

#### 7.3.4
* Fixed bug

#### 7.3.3
* SDK optimization

#### 7.3.1
* SDK optimization

#### 7.3.0
* Performance improvements

#### 7.2.9
* COPPA API support

#### 7.2.8
* Performance improvements

#### 7.2.7
* Performance improvements

#### 7.2.6
* Fix the problem that admob integrated MTGMediaView will not be able to display image

#### 7.2.5
* Performance improvements

### Nend

#### 8.0.0
* XCFrameworkに変更
* SKAdNetwork 4.0 対応
* NADView の nendSpotID プロパティをNSNumber型に変更
* 動画広告でエンドカードのレイアウトが想定外となる場合がある不具合を修正
* 動画ネイティブでnadNativeVideoViewDidStartPlay() が複数回呼び出される不具合を修正
* 動画リワードでnadRewardVideoAdDidClose() が複数回呼び出される不具合を修正
* 非推奨となっていたプロパティ, メソッドの削除
 * 全般的にspotId(String型)を削除
 * 全般的にisOutputLogを削除
 * NADInterstitialDelegateプロトコルを削除
 * delegateプロパティを削除
 * 動画広告でのUserFeature, UserIDを削除
* その他、内部処理の修正

### Pangle

#### 4.8.1.0
* dsp 横画面表示の例外を修正
* その他のバグが修正されました

#### 4.8.0.9
* dsp html の時折のロード失敗の問題を修正
* その他のバグが修正されました

####4.8.0.7
* CoreLocation と MapKit の依存関係を削除する
* アラビア語地域の横画面プレーヤーの全画面ボタンの間隔を修正
* その他のバグが修正されました

#### 4.8.0.6
* SKStoreProductViewController のクラッシュの問題を修正
* Pangle sdk と unity sdk を同時に統合することで発生するクラッシュの問題を修正
* その他のバグが修正されました
　https://www.pangleglobal.com/integration/integrate-pangle-sdk-for-ios
* Banner広告のランディングページを閉じた後、音が消えない問題を修復
* Native広告が横向きに表示する場合、ランディングページに閉じるボタンがない問題を修復
* その他のバグが修正されました

### UnityAds

#### 4.6.1
* Restored Xcode 13 support.

#### 4.6.0
* Updated the support library version to maintain demand performance.
* Optimized Swift performance.
* Improved Banner life cycle performance.
* Fixed an issue to allow you to use a previous version of the Unity Ads SDK.

#### 4.5.0
* Reduced number of requests that take place during initialization
* Adjust request retry logic under certain known error conditions

### Vungle

#### 6.12.3
* Bug fixes

#### 6.12.2
* Performance optimizations & bug fixes

## Adfurikun 3.15.2

### AppLovin

#### 11.5.4
* Improved native ads demand for AppLovin exchange.
* Fix lag with some video ads.
* Re-show options view for any AL native test ad.
* Fix NSInvalidArgumentException crash in ALConnectionManager.
* Fix -[NSDictionary al_stringForKey:] NSInvalidArgumentException crash.
* Fix -[ALAdReviewManager registerCreativeIdentifierDelegate:] crash.
* Deprecate -[MA*RewardedAdDelegate didStartRewardedVideoForAd:] and -[MARewardedAdDelegate didCompleteRewardedVideoForAd:]. These callbacks will be removed in a future SDK release.
* Fix Mediation Debugger init status incorrectly showing ""Not Initialized"".

#### 11.5.3

* Fix crash related to the React Native plugin.

#### 11.5.2

* Update min Xcode version to 13.2.1 from 13.0.
* Fix SDK Swift Package Manager distribution.
* Fix several warnings from Main thread checker.
* Deprecate -[ALSdkConfiguration consentDialogState].

#### 11.5.1

* Fix -[MANativeAd mediaContentAspectRatio] API returning a nan.
* Fix view alignment for native ad medium templates when app icon is missing.
* Fix graphic-only rewarded ads potentially not rewarding on click.
* Display network-specific error code and message for ad load errors in Mediation Debugger.

#### 11.5.0

* App Open ads release.
* Fix iOS 15.7 -[ALStoreKitProductViewController sceneDisconnected:] crashes. Note that this crash only occurs when user exits the app so UX is not affected.

#### 11.4.4

* Update min Xcode version to 13.0 from 12.5.
* Fix cached SKOverlay not being cleared when an ad is dismissed quickly after the StoreKit is shown.
* Fix Ad Review creative ID not available in the ad hidden callback.
* Ad Placer fixes.
* Fix double some placements having URL-unsafe characters being double-encoded.
* Display Init Ad Unit IDs (Selective Init IDs) if available.
* Show live network name when live network is selected.
* Explicitly disable adaptive banners.
* Better native ads test mode support.
* Better Amazon TAM testing support.
* Add support for live native ads configured for manual integration

### maio

#### 1.6.3
* 排他制御の問題で、一部予期せぬクラッシュが発生する問題に対応しました。

### Nend

#### 7.4.0
* iOS 16 で SKAdNetwork の広告のロードが失敗する不具合の修正
* iOS 16 で 広告の回転制御が正常に行えない場合がある不具合の修正
* バナー広告で意図しないレイアウトで表示される場合がある不具合の修正
* 動画広告を閉じる際にまれにクラッシュする不具合の修正
* 動画広告再生時に releaseVideoAd() を呼び出した場合、広告が正常に閉じられない不具合を修正
* 動画広告と動画ネイティブ広告のオプション設定からユーザーIDとユーザー属性の設定を廃止
* Minimum Deployment Targetを iOS 10.0 に変更
* その他、内部処理の修正

### Tapjoy

#### 12.11.0
* Podspec および EasyApp から PassKit への依存を削除しました。
* EasyApp UI をアップデートしてノッチへ対応しました。
* iOS 15.7 で発生する AppStore に関する sceneDisconnected クラッシュを修正しました。

### UnityAds

#### 4.4.1
* Generate gmae session id and save to storage
* Add sdkVersion and sdkVersionName to minimal device reader
* Fix a build error when using SDK public api via swift

#### 4.4.0
* Network performance improvements

#### 4.3.0

* Introduce UnityAdsShowError.TIMEOUT when not able to show under specified time frame.
* Fixed bug when show failed callback was fired when ad was closed at the start of show

## Adfurikun 3.15.1

### ironSource

#### 7.2.5

* Support Banners in external mediations


## Adfurikun 3.15.0

### AdColony

#### 4.9.0

* Added adColonyAdViewDidShow: api to AdView delegate
* Fixed crash (SIGSEGV/fwrite)

### AppLovin

#### 11.4.3

* Add support for recognizing WebView clicks based on interaction - to fix JS tags / DS ads opening click destinations within WebView.
* Add public API +[ALUtils isSimulator] which uses the same logic as our internal SDK when automatically enabling test ads for simulators.
* Ad Placer fixes.
* Support sharing ad response via Creative Debugger when a mail app is not installed.
* Fix Fatal Exception: UIApplicationInvalidInterfaceOrientation Supported orientations has no common orientation with the application, and [ALStoreKitProductViewController shouldAutorotate] is returning YES crash.
* Fix setting of ALX native ad image data on main queue even if it is cached.
* Fix Mediation Debugger displaying ""Not Initialized"" for AppLovin. This was a cosmetic issue.
* Alert mediated SDK error code and message on ad display failures.

#### 11.4.2

* Add APIs for getting the fullscreen ad display error code and message. This will be available under [MAError mediatedNetworkErrorCode] and -[MAError mediatedNetworkErrorMessage], in the -[MAAdDelegate didFailToDisplayAd:withError:] callback.
* Add API -[MANativeAd mainImage] to retrieve the main image (media content). Note that this should use for ancillary purposes such as decor, but you must continue to render ads through MANativeAdLoader.
* Fix native ads impression not fired if main image (media view) is not used.
* Fix manual impressions not firing for subsequent ads when reusing their native ad views.
* Fix concurrency crash with -[ALSdkSettings extraParameters].
* Fix app hangs due to networking call for some ALX VAST ads.

#### 11.4.1

* Remove AppLovin Exchange native ads clicking through on touch, including through the options view.
* Add measures against AppLovin Exchange banner/MREC ads automatically expanding without user interaction.
* Fix native ads nativeAdLoader.revenueDelegate = self not deallocating self due to retain cycle. #110

#### 11.4.0

* Official release of native ads Ad Placer API. Please refer to our docs here.
* Create first-class API -[MAAd DSPName] and -[MAAd DSPIdentifier] for getting DSP name for AppLovin Exchange ads.
* Add support for BidMachine.
* Optimizations for integrations with different custom SDK adapters.
* Support for more native ad AppLovin Exchange DSPs.
* Official release for Ad Placer (see above).
* Support for more native ad AppLovin Exchange DSPs.
* Remove native ad asset requirement for manual native ads for AppLovin adapter. Template native ads still require title.
* Add aspect ratio API for the adapters that support it via -[MANativeAd mediaContentAspectRatio].
* Fix Direct Sold revenue events not firing.
* Fix Direct Sold clicks not opening up in Safari.
* Fix SKPaymentQueue crash.
* Fix revenue callback not firing in test mode on iOS.
* Fix ALDataCollector crash.

### Five

#### 20220630

* StoreKitを開いた直後に閉じると操作不能になることがあるバグを修正しました。
* 動画広告にロードインジケーターを追加しました。ロードインジケーターは初回ロード時、ストール時に表示されます。

#### 20220607

* リサイズ時に広告表示が崩れる問題を修正しました。
* SDKの初期化を非メインスレッドでも実行可能にしました。
* 内部ロジックを改善しました。

### maio

#### 1.6.2

* プレイアブル広告におけるアプリ内ストア表示の振る舞いについて、一部修正しました。

## Adfurikun 3.14.0

### AdColony

#### 4.8.0

* Changed configure interface, deprecated old one
* Allow banner ad request to be made without UIViewController at the time of request
* Updated OM SDK to v1.3.30 (fix javascript crash)
* Fixed SDK overwriting app audio session category
* Fixed ad freeze due to untimely setting of audio session
* Fixed app freeze if user manages to close the ad while store view is being loaded
* Fixed NSInvalidArgumentException '[__NSPlaceholderDictionary initWithObjects:forKeys:count]: attempt to insert nil'

### AppLovin

#### 11.3.3
* Minor optimizations and fixes.

#### 11.3.2
* Initial support for native ads Ad Placer API. (docs)
* Fix AppLovin Exchange native ads +[ALNativeAd openURL:] crash.

#### 11.3.1
* Fix +[ALUtils topViewControllerFromKeyWindow] crash.
* Redesign privacy icon redesign for ALX native ads.

#### 11.3.0
* Various native ad fixes and optimizations.
* Mediation Debugger updates.

#### 11.2.1
* Add new API for passing in view controller to present fullscreen ads.
* Fix Mediation Debugger error logs related to custom networks.
* Fix AppLovin native ads rendering duplicate privacy icons.
* Fix -[ALSdk sharedWithKey:Settings: ] crash.

#### 11.2.0
* Add native ads late view binding API - to be able to pre-load the native ad and render it later.
* Refactor {CUSTOM_DATA} and {USER_ID} APIs from ad load to impression level.

#### 11.1.2
* If auto-refresh is stopped, do not schedule error refresh and just call the ad load failure callback since publishers were expecting an ad load failure callback from their loadAd call.
* Fix SDK not firing ad load failure callback if auto-refresh is enabled and ad fails to load.
* API via -[MAAd size] for returning underlying ad view size due to the variable dimensions of Google's adaptive banners. Min AdMob adapter version 8.13.0.7 & min GAM adapter version 8.13.0.6.
* Update OMID SDK verison to 1.3.30
* Fix discrepancy issues with AppLovin Exchange native ads impression tracking.
* Fix WKWebview crash relating to JS Tags.
* Ignore cleartext traffic errors to an incomplete integration/warning so we do not block publishers from testing via MD.

### maio

#### 1.6.1
* 多数のゾーンを利用しているメディアにおいて、広告リソースを多重にダウンロードしてしまう場合がある問題を修正しました。

### Nend

#### 7.3.0
* SKAdNetwork Version 3.0 に対応

### Pangle

#### 4.3.1.9
* BUUnionEnviornmentに関わるクラッシュを修正しました。
* timeoutの問題を修正しました。
* 日本語場合にFeedback画面崩れバグを修正しました。

#### 4.3.0.5
* XcodeでRBSAssertionErrorDomain関連ビルドエラーを修正しました。
* BUUSettingService関連クラッシュを修正しました。
* その他のバグが修正されました

#### 4.3.0.4
* アプリオープン広告をサポート
* 画像のローディング方式を改善
* BUUserAgentHelper関連クラッシュ問題を修正しました。
* その他のバグが修正されました

### Tapjoy

#### 12.10.0

* setUserId メソッドは非推奨となりました。 setUserIdWithCompletion()をお使いください。
* バグ修正。

### UnityAds

#### 4.2.1
* Fix crash related to UADSTimer

#### 4.2.0
* Add check for AppDelegate supportedInterfaceOrientationsForWindow

#### 4.1.0
* Add callback for getToken public API (beta)
* Improved token availability

### Vungle

#### 6.11.0
* Added support for Native Ads format for non-HB placements (closed beta)
* Support for custom App Store product pages
* COPPA API support (advanced setting)
* Support of deep-linking URLs into other apps
* In-app bidding enhancements
* Caching improvements for HB placements
* Fixed an issue to prevent HB banners from auto refreshing in mediated scenarios
* Removed the unused VungleSDKNativeAds public header

## Adfurikun 3.13.0

### AppLovin

#### 11.1.1

* Add setZipCode: API for Direct Sold targeting.
* Add convenience API parameters.getCustomParameters() for custom SDK adapters to retrieve custom parameters set in the UI.
* Fix nil reward being returned if test mode is on and ad display failure occurs.

#### 11.1.0 

* Add APIs for native ad privacy icons.
* Add APIs for returning Ad Unit waterfall name and Ad Unit experiment name. Code snippet examples can be found in our docs here.
* Minor memory leak fixes and optimizations.
* Fix crash in -[ALSdk setUserIdentifier:].
* Fix default tag value (0) causing the native ad asset views without a tag to be mapped to the root view.

#### 11.0.0
* Native ads for MAX and AppLovin Exchange, as well as various adapters. Mediation Debugger has support for testing native test ads, but not native ads from live waterfall yet.
* VAST 4.0/4.2 support.
* Added the OMID SDK directly into our SDK for viewability measurement.
* Amazon Publisher Services integration support for external publishers.
* JS Tag Ads via MAX.
* Direct Sold ads and ""Deep Link+"".
* TCFv2 for pubs using standard consent frameworks - SDK will retrieve IABTCF_gdprApplies and IABTCF_TCString and remove flagged mediated networks from the waterfall and flagged DSPs from bidding.
* 1P data passing - APIs to pass in YoB, gender, maximum ad content rating, email (hashed), phone number (hashed), keywords list, interest lists.
* Location collection - If the permission is already granted by the app, the SDK will pass up the lat/long. This is disable-able via an API
Ad closeability improvements.
* Support for compiling the now-open source'd adapters. (iOS only, Android is compilable already)
* Add RevenuePrecision API to associate ad revenue with the precision.
* Add support for pubs to pass “custom data” to be replaced in ILRD postbacks via the URL’s {CUSTOM_DATA} macro.
* Add support for passing in “local extra parameters” from the integration to the adapters. This is a very useful API for publishers who want to add extra functionality into the now open source’d adapters. This is used for Amazon integrations as well.
* Fix [ALUtils topViewControllerFromKeyWindow] crash.

### Five

#### 20220225
* 特定の案件配信時にiOS15ユーザーで発生しておりましたバグを修正しました。

#### 20220216
* SDK内部の実装を一部改善しました。 media user attributeを非推奨化しました。

### maio

#### 1.6.0

* SKAdNetwork View Through トラッキングに必要な対応を実施しました。
* アプリケーションがバックグラウンドに入った際の通信量を削減する対応を実施しました。
* 開発環境の都合により、 Xcode13 以降をサポート対象とします。

### Nend

#### 7.2.0
* nendSDK内で使用しているWKWebViewのconfigurationのプロパティを共有するクラスを追加
* 動画広告のロードで稀にクラッシュする不具合を改修
* 開発環境を Xcode 13 以降に変更

### Pangle

#### 4.2.5.6
* その他のバグが修正されました

#### 4.2.5.4
* BUBaseRequest原因のクラッシュ問題を修正

#### 4.2.5.3
* その他のバグが修正されました
* BUZipArchiveとシステムクラスの名前の競合問題を解決

#### 4.2.0.4
* その他のバグが修正されました
* BUZipArchiveとシステムクラスの名前の競合問題を解決

### Tapjoy

#### 12.9.0

* Swiftのサポートを改善するための様々な改良(nil値フラグ、戻り値の型の修正を含む)。
*  SDKからのリクエストにパラメータが追加されました。詳細は Tapjoyにどのような情報が送信されますか? を参照してください。
*  バグ修正。
*  EasyAppでATTプロンプトを呼ぶ処理を修正しました。
*  Xcode 13 にてビルドしました。

### UnityAds

#### 4.0.1
* Add try/catch block when callback is not found
* Fix duplicated callbacks and invocations ids

#### 4.0.0

* Cleanup public API
* Fix crash that occurs when commiting to metadata storage from multiple threads
* Unity Ads SDK 4.0 removes deprecated APIs that no longer provide value. For a full list please see: https://docs.unity.com/ads/DeprecatedAPIClasses.htm

### Vungle

#### 6.10.6
* Integrated iOS Publisher SDK v6.10.6
* Integrated Android Publisher SDK v6.10.3
* Integrated Windows Publisher SDK v6.10.1

#### 6.10.5
* Addressed a race condition occurring on iOS 15.1 that was preventing SDK from initializing.
* Addressed instances where adMarkup can be nil for VungleSDKHBDelegate callbacks
* SDK compiled using Xcode 12.5

#### 6.10.4
*  Fixed crashes related to SDK upgrades.
*  Fixed an issue where the publisher dashboard mute setting was getting reset at the SDK level.
*  Other minor bug fixes and stability improvements.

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