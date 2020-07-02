# MoPubメディエーションを利用した実装方法
 MoPubメディエーションを利用してアドフリくんの広告を表示することができます。<br>
 実装手順に従い、各広告を導入してください。<br>
 追加情報については、[MoPub公式ガイド](https://developers.mopub.com/publishers/ui/networks/#add-a-custom-unsupported-network)を参照してください。<br>

 ## MoPubメディエーション作成<a id="admob-01"></a>
  ![MoPub-Custom](images/MoPubMediation/1-1-1.png)
 ① メニューから「Orders」→ 「Create Order」を選択します。<br>
 ② Order name、Advertiserを設定し、「Save & create line item」を選択します。<br>
 ③ 「Type & priority」で「Network line item」を選択、「Network」で「Custom SDK network」を選択します。<br>
 ④ 「Custom SDK network」、「Custom event data」を以下表を参考に設定します。<br>

### 広告種類によるCustom event classとCustom event data
 |広告種類|Custom event class|Custom event data|
 | :-: | :-: | :-: |
 |動画リワード|AdfurikunMoPubReward|{"appid": "アドフリくんの広告ID"}|
 |インタースティシャル|AdfurikunMoPubInterstitial|{"appid": "アドフリくんの広告ID"}|
 |ネイティブ|AdfurikunMoPubNativeAd|{"appid": "アドフリくんの広告ID"}|
 |レクタングル|AdfurikunMoPubRectangle|{"appid": "アドフリくんの広告ID"}|
 |モバイルバナー|AdfurikunMoPubBanner|{"appid": "アドフリくんの広告ID"}|
 

 ## MoPubMediationAdapterフォルダをプロジェクトに追加
 ① adnetworkフォルダにある「MoPubMediationAdapter」をXcodeプロジェクトに追加します。<br>

 ## 各広告の実装例
 ① 動画リワード<a id="admob-02"></a>
 ```swift
 class ViewController: UIViewController {

   override func viewDidLoad() {
     super.viewDidLoad()

     let sdkConfig = MPMoPubConfiguration(adUnitIdForAppInitialization: unitID)
     MoPub.sharedInstance().initializeSdk(with: sdkConfig, completion: nil)

     MPRewardedVideo.loadAd(withAdUnitID: self.unitID, withMediationSettings: nil)
     MPRewardedVideo.setDelegate(self, forAdUnitId: self.unitID)
   }

   //広告再生ボタン
   @IBAction func playRewardedAd(sender: UIButton) {
     if let reward = MPRewardedVideo.availableRewards(forAdUnitID: unitID)?.first as? MPRewardedVideoReward {
         MPRewardedVideo.presentAd(forAdUnitID: unitID, from: self, with: reward)
     }
   }
 }

 extension ViewController: MPRewardedVideoDelegate {
    func rewardedVideoAdDidLoad(forAdUnitID adUnitID: String!) {
   　　//広告取得成功時に呼ばれます
    }
    
    func rewardedVideoAdDidFailToLoad(forAdUnitID adUnitID: String!, error: Error!) {
      //広告取得失敗時に呼ばれます
    }

    func rewardedVideoAdDidAppear(forAdUnitID adUnitID: String!) {
      //広告再生開始時に呼ばれます
    }

    func rewardedVideoAdDidDisappear(forAdUnitID adUnitID: String!) {
      //広告を閉じた時に呼ばれます
    }
}
 ```


 <br>
 ② インタースティシャル<a id="admob-03"></a><br>

 ```swift
 class ViewController: UIViewController {
   var interstitial: MPInterstitialAdController?
   
   override func viewDidLoad() {
     super.viewDidLoad()
     
     let sdkConfig = MPMoPubConfiguration(adUnitIdForAppInitialization: unitID)
     MoPub.sharedInstance().initializeSdk(with: sdkConfig, completion: nil)

     interstitial = MPInterstitialAdController.init(forAdUnitId: self.unitID)
     interstitial?.delegate = self
     interstitial?.loadAd()
   }
   //広告再生ボタン
   @IBAction func playInterstitial(_ sender: AnyObject) {
     if interstitial?.ready == true {
       interstitial?.show(from: self)
     }
   }
 }

 extension ViewController: MPInterstitialAdControllerDelegate{
   func interstitialDidLoadAd(_ interstitial: MPInterstitialAdController!) {
     //広告取得成功時に呼ばれます
   }
    
   func interstitialDidFail(toLoadAd interstitial: MPInterstitialAdController!, withError error: Error!) {
     //広告取得失敗時に呼ばれます
   }

   func interstitialDidAppear(_ interstitial: MPInterstitialAdController!) {
     //広告再生開始時に呼ばれます
   }

   func interstitialDidDisappear(_ interstitial: MPInterstitialAdController!) {
     //広告を閉じた時に呼ばれます
   }
 }
 ```

 <br>
 ③ ネイティブ<a id="admob-04"></a><br>

 ```swift
 class ViewController: UIViewController {
   private var nativeAd: MPNativeAd?
   
   override func viewDidLoad() {
     super.viewDidLoad()

     let sdkConfig = MPMoPubConfiguration(adUnitIdForAppInitialization: unitID)
     MoPub.sharedInstance().initializeSdk(with: sdkConfig, completion: nil)

     let settings = MPStaticNativeAdRendererSettings()
     settings.renderingViewClass = MyAdView.self
            
     let config = AdfurikunMoPubNativeAdRenderer.rendererConfiguration(with: settings)
     let adRequest = MPNativeAdRequest(adUnitIdentifier: self.unitID, rendererConfigurations: [config])
            
     let targeting = MPNativeAdRequestTargeting()
            
     targeting?.desiredAssets = Set<AnyHashable>([kAdTitleKey, kAdTextKey, kAdCTATextKey, kAdIconImageKey, kAdMainImageKey, kAdStarRatingKey])
            
     adRequest?.targeting = targeting
            
     adRequest?.start(completionHandler: { request, response, error in
       if error == nil {
         self.nativeAd = response
         self.nativeAd?.delegate = self
         let nativeAdView = try! response?.retrieveAdView()
         nativeAdView?.frame = CGRect(x: 30, y: 30, width: 300, height: 250)
         self.adView = nativeAdView
       } else {
         //広告取得失敗
       }
     })
   }
 }

 extension ViewController: MPNativeAdDelegate {
   func viewControllerForPresentingModalView() -> UIViewController! {
     return self
   }
 }
 ```

 ④ レクタングル・バナー<a id="admob-05"></a><br>

 ```swift
 class ViewController: UIViewController {
   private var banner: MPAdView?

   override func viewDidLoad() {
     super.viewDidLoad()
     
     let sdkConfig = MPMoPubConfiguration(adUnitIdForAppInitialization: unitID)
     MoPub.sharedInstance().initializeSdk(with: sdkConfig, completion: nil)

     banner = MPAdView(adUnitId: self.unitID)
     if let banner = banner {
       banner.delegate = self
       banner.loadAd(withMaxAdSize: kMPPresetMaxAdSizeMatchFrame)
       banner.frame = adContainerVIew.bounds
       adView = banner
     }
   }
 }

 extension ViewController: MPAdViewDelegate {
   func adViewDidLoadAd(_ view: MPAdView!, adSize: CGSize) {
     //広告取得成功時に呼ばれます
     view.frame = adView.bounds
     adView.addSubView(view)
   }
    
   func adView(_ view: MPAdView!, didFailToLoadAdWithError error: Error!) {
     //広告取得失敗時に呼ばれます
   }
 }
 ```
