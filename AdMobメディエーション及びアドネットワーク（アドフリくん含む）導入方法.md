# AdMobメディエーション及びアドネットワーク（アドフリくん含む）導入方法

## 導入するアドネットワークの構成

AdMobメディエーションでは、アドネットワークを以下のように導入してください。

| 導入先          | 導入するアドネットワーク                    |
| :----------- | :------------------------------ |
| アドフリくん配下     | maio、Afio(AMoAd)               |
| AdMob配下      | AppLovin、FIVE（LINE）、Fyber、InMobi、Mintegral、Pangle、UnityAds、Vungle（Lift Off） |

> [!WARNING]
> **AdMob配下にmaioのMediation Adapter（`GoogleMobileAdsMediationMaio`）は導入しないでください。**
> maioはアドフリくん配下で導入するため、AdMob配下にも導入するとmaio SDKが重複します。
>
> なお、Afio(AMoAd)はAdMobのMediation Adapterが提供されていないため、アドフリくん配下でのみ導入します。

## 導入手順

下記手順でAdMobとアドフリくん、およびアドネットワークの導入ができます。CocoaPodsとSwift Package Managerのどちらかで導入してください。

## CocoaPodsを使う場合

### アドフリくんと関連アドネットワークSDK導入

まずはアドフリくんSDKとアドフリくんで配信するアドネットワークSDK（maio、Afio）を導入します。詳細内容はアドフリくんのマニュアルを参照してください。

[アドフリくんSDKの導入](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/%E3%82%A2%E3%83%89%E3%83%95%E3%83%AA%E3%81%8F%E3%82%93SDK%E3%81%AE%E5%B0%8E%E5%85%A5)

アドフリくんSDKをPodfileに記載します。

``` ruby
pod 'AdfurikunSDK-iOS/Core' # 最新バージョンを導入

pod 'AdfurikunSDK-iOS/Core', '4.3.0' # 特定バージョン（4.3.0）を導入

```

次はAdMobメディエーションで使うアドフリくんのMediation Adapterを記載します。

``` ruby
pod 'AdfurikunSDK-iOS/AdMobMediationAdapter'

```

最後にアドフリくんの配下で使うアドネットワークのAdapterおよびSDKを記載します。アドフリくん配下にはmaioとAfioのみ導入してください。

``` ruby
pod 'AdfurikunSDK-iOS/Afio'       # Afio
pod 'AdfurikunSDK-iOS/Maio'       # maio

```

### AdMob SDKおよびアドネットワークSDKの導入

次はAdMob SDKとAdMobで配信するアドネットワークのMediation Adapterを導入します。詳細内容はAdMobのマニュアルを参照してください。

[AdMob: Choose Ad networks to set up mediation](https://developers.google.com/admob/ios/choose-networks)

上記のマニュアルを参考にして、AdMob SDKとAdMob配下で配信するアドネットワークのMediation AdapterをPodfileに記載します。

> [!WARNING]
> maioのMediation Adapter（`GoogleMobileAdsMediationMaio`）は記載しないでください。

以下は記載例です。AdMob SDKは必須ですが、アドネットワークのMediation Adapterは一例のため、ここに記載のないアドネットワークを導入する場合は、上記のAdMobのマニュアルから該当するPodを確認して記載してください。

``` ruby
pod 'Google-Mobile-Ads-SDK'               # AdMob

pod 'GoogleMobileAdsMediationAppLovin'    # AppLovin
pod 'GoogleMobileAdsMediationLine'        # Five
pod 'GoogleMobileAdsMediationFyber'       # Fyber
pod 'GoogleMobileAdsMediationInMobi'      # InMobi
pod 'GoogleMobileAdsMediationPangle'      # Pangle
pod 'GoogleMobileAdsMediationUnity'       # UnityAds

```

アドフリくん配下にmaio、AdMob配下にAppLovin, UnityAdsを導入する時のPodfileの例です。

``` ruby
target 'publicPodTest' do
  # アドフリくん
  pod 'AdfurikunSDK-iOS/Core'
  pod 'AdfurikunSDK-iOS/AdMobMediationAdapter'
  pod 'AdfurikunSDK-iOS/Maio'

  # AdMob
  pod 'Google-Mobile-Ads-SDK'
  pod 'GoogleMobileAdsMediationAppLovin'
  pod 'GoogleMobileAdsMediationUnity'

end

```

## Swift Package Managerを使う場合

※ Swift Package Managerでの配布は、アドフリくんSDK v4.4.0から対応しています。

Packageの追加は、Xcodeでプロジェクトファイル（`.xcodeproj`）を選択し、**Package Dependencies** タブ左下の **+** ボタンから行います。検索フィールドにリポジトリURLを入力し、**Dependency Rule** で導入するバージョンを指定して **Add Package** ボタンをクリックしてください。

### アドフリくんと関連アドネットワークSDK導入

まずはアドフリくんSDKとアドフリくんで配信するアドネットワークSDK（maio、Afio）を導入します。詳細内容はアドフリくんのマニュアルを参照してください。

[アドフリくんSDKの導入](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/%E3%82%A2%E3%83%89%E3%83%95%E3%83%AA%E3%81%8F%E3%82%93SDK%E3%81%AE%E5%B0%8E%E5%85%A5)

アドフリくんSDKのPackageを追加します。

```
https://github.com/glossom-dev/Adfurikun-SPM-Core
```

次はAdMobメディエーションで使うアドフリくんのMediation AdapterのPackageを追加します。

```
https://github.com/glossom-dev/Adfurikun-SPM-AdMob-Mediation
```

最後にアドフリくんの配下で使うアドネットワークのPackageを追加します。アドフリくん配下にはmaioとAfioのみ導入してください。

| アドネットワーク | リポジトリURL |
|:---|:---|
| Afio | https://github.com/glossom-dev/Adfurikun-SPM-Afio |
| maio | https://github.com/glossom-dev/Adfurikun-SPM-Maio |

> [!WARNING]
> `Adfurikun-SPM-AdMob`はアドフリくん配下でAdMobを配信するためのPackageです。AdMobメディエーションでは使用しないため、`Adfurikun-SPM-AdMob-Mediation`と間違えないようにしてください。

### AdMob SDKおよびアドネットワークSDKの導入

次はAdMob SDKとAdMobで配信するアドネットワークのMediation Adapterを導入します。詳細内容はAdMobのマニュアルを参照してください。

[AdMob: Choose Ad networks to set up mediation](https://developers.google.com/admob/ios/choose-networks)

上記のマニュアルを参考にして、AdMob SDKとAdMob配下で配信するアドネットワークのMediation AdapterのPackageを追加します。

> [!WARNING]
> maioのMediation Adapter（`googleads-mobile-ios-mediation-maio`）は追加しないでください。

以下は導入例です。AdMob SDKのPackageは必須ですが、アドネットワークのMediation Adapterは一例のため、ここに記載のないアドネットワークを導入する場合は、上記のAdMobのマニュアルから該当するPackageを確認して追加してください。

| アドネットワーク | リポジトリURL |
|:---|:---|
| AdMob | https://github.com/googleads/swift-package-manager-google-mobile-ads |
| AppLovin | https://github.com/googleads/googleads-mobile-ios-mediation-applovin |
| Five | https://github.com/googleads/googleads-mobile-ios-mediation-line |
| Fyber | https://github.com/googleads/googleads-mobile-ios-mediation-dtexchange |
| InMobi | https://github.com/googleads/googleads-mobile-ios-mediation-inmobi |
| Pangle | https://github.com/googleads/googleads-mobile-ios-mediation-pangle |
| UnityAds | https://github.com/googleads/googleads-mobile-ios-mediation-unity |

## Other Linker Flagsに `-ObjC` を追加する

1. Xcodeで対象の **Target** を選択し、**Build Settings** タブを開きます。
2. 検索フィールドに `Other Linker Flags` と入力します。
3. **Other Linker Flags** の値に `-ObjC` を追加します。
