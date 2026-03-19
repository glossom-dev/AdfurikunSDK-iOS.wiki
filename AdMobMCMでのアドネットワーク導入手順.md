# AdMob MCMでのアドネットワーク導入方法

## AdMob MCMサポートバージョン

アドフリくんSDKバージョンに対して導入できるAdMobおよびアドネットワークの情報です。

|            | アドフリくん 4.2.0    | アドフリくん 4.3.0    |
| :--------: | :-------------: | :-------------: |
| AdMob      | 12.0 \~ 12.14.0 | 12.0 \~ 12.14.0 |
| Five       | 2.9.20250512    | 2.9.20251119    |
| InMobi     | 10.8.3          | 11.1.0          |
| ironSource | 8.10.0          | 9.2.0.0         |
| Pangle     | 7.1.1.1         | 7.8.0.5         |
| UnityAds   | ✕               | 4.16.5          |

## 導入手順

サポートバージョンの内容を参考にして、導入するアドネットワークとバージョンを確認します。その後、下記手順でAdMobとアドフリくん、およびアドネットワークの導入ができます。

### アドフリくんと関連アドネットワークSDK導入

まずはアドフリくんSDKとアドフリくんで配信するアドネットワークSDKを導入します。詳細内容はアドフリくんのマニュアルを参照してください。

[アドフリくんSDKの導入](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/%E3%82%A2%E3%83%89%E3%83%95%E3%83%AA%E3%81%8F%E3%82%93SDK%E3%81%AE%E5%B0%8E%E5%85%A5)

アドフリくんSDKをPodfileに記載します。

``` ruby
pod 'AdfurikunSDK-iOS/Core' # 最新バージョンを導入

pod 'AdfurikunSDK-iOS/Core', '4.3.0' # 特定バージョン（4.3.0）を導入

```

次はAdMob MCMで使うアドフリくんのMediation Adapterを記載します。

``` ruby
pod 'AdfurikunSDK-iOS/AdMobMediationAdapter'

```

最後にアドフリくんの配下で使うアドネットワークのAdapterおよびSDKに関する内容を記載します。Subspecの内容はAdnetworkによって違うため、上記のマニュアルを参考にしてください。

``` ruby
pod 'AdfurikunSDK-iOS/Afio'       # Afio
pod 'AdfurikunSDK-iOS/AppLovin'   # AppLovin
pod 'AdfurikunSDK-iOS/Five'       # FiveAd
pod 'AdfurikunSDK-iOS/Fyber'      # Fyber
pod 'AdfurikunSDK-iOS/InMobi'     # InMobi
pod 'AdfurikunSDK-iOS/ironSource' # ironSource
pod 'AdfurikunSDK-iOS/Maio'       # maio
pod 'AdfurikunSDK-iOS/Mintegral'  # Mintegral
pod 'AdfurikunSDK-iOS/Pangle'     # Pangle
pod 'AdfurikunSDK-iOS/UnityAds'   # UnityAds
pod 'AdfurikunSDK-iOS/Vungle'     # Vungle

```

### AdMob SDKおよびアドネットワークSDKの導入

次はAdMob SDKとAdMobで配信するアドネットワークのMediation Adapterファイルを導入します。詳細内容はAdMobのマニュアルを参照してください。

[AdMob: Choose Ad networks to set up mediation](https://developers.google.com/admob/ios/choose-networks)

上記のマニュアルを参考にしてAdMob配下で配信するAdnetworkのMediation AdapterをPodfileに記載します。記載するときにバージョン情報はいらず、Mediation Adapterの情報だけ書いてください。

``` ruby
pod 'GoogleMobileAdsMediationAppLovin'    # AppLovin
pod 'GoogleMobileAdsMediationLine'        # Five
pod 'GoogleMobileAdsMediationFyber'       # Fyber
pod 'GoogleMobileAdsMediationInMobi'      # InMobi
pod 'GoogleMobileAdsMediationIronSource'  # ironSource
pod 'GoogleMobileAdsMediationMaio'        # maio
pod 'GoogleMobileAdsMediationMintegral'   # Mintegral
pod 'GoogleMobileAdsMediationPangle'      # Pangle
pod 'GoogleMobileAdsMediationUnity'       # UnityAds
pod 'GoogleMobileAdsMediationVungle'      # Vungle

```

最後にAdMobの内容をPodfileに記載します。この内容にも導入するAdMobのバージョン情報を書かないようにしてください。

``` ruby
pod 'Google-Mobile-Ads-SDK'

```

上記の手順でPodfileを記載した後、CocoaPodsでInstallを進めるとDependency情報を解析してサポートできるバージョンのAdMobおよびMediation Adapterが自動的に導入されます。

``` ruby
アドフリくんSDK 4.2.0とAppLovin, UnityAdsを導入する時の例

Podfileの中身

target 'publicPodTest' do
  pod 'AdfurikunSDK-iOS/Core', '4.2.0'
  
  pod 'AdfurikunSDK-iOS/AppLovin'
  pod 'AdfurikunSDK-iOS/UnityAds'
  pod 'AdfurikunSDK-iOS/AdMobMediationAdapter'
  
  pod 'Google-Mobile-Ads-SDK'
  
  pod 'GoogleMobileAdsMediationAppLovin'
  pod 'GoogleMobileAdsMediationUnity'
  
end


実行例
$ pod install

Analyzing dependencies
Downloading dependencies
Installing AdfurikunSDK-iOS (4.2.0)
Installing AppLovinSDK (13.1.0)
Installing Google-Mobile-Ads-SDK (11.13.0)
Installing GoogleMobileAdsMediationAppLovin (13.1.0.0)
Installing GoogleMobileAdsMediationUnity (4.12.5.0)
Installing GoogleUserMessagingPlatform (3.1.0)
Installing UnityAds (4.12.5)
Generating Pods project
Integrating client project

Pod installation complete! There are 7 dependencies from the Podfile and 7 total pods installed.

```
