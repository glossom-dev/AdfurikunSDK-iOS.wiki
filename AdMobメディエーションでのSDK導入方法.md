# AdMobメディエーションでのSDK導入方法

## 導入するアドネットワークの構成

AdMobメディエーションでは、アドネットワークを以下のように導入してください。

| 導入先          | 導入するアドネットワーク                    |
| :----------- | :------------------------------ |
| アドフリくん配下     | maio、Afio(AMoAd)               |
| AdMob配下      | AppLovin、Five（LINE）、Fyber、InMobi、Mintegral、Pangle、UnityAds、Vungle（Lift Off） |

> [!WARNING]
> **AdMob配下にmaioのMediation Adapter（`GoogleMobileAdsMediationMaio`）は導入しないでください。**
> maioはアドフリくん配下で導入するため、AdMob配下にも導入するとmaio SDKが重複します。
>
> なお、Afio(AMoAd)はAdMobのMediation Adapterが提供されていないため、アドフリくん配下でのみ導入します。

## 導入手順

下記手順でAdMobとアドフリくん、およびアドネットワークの導入ができます。Swift Package ManagerとCocoaPodsのどちらかで導入してください。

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
| Five（LINE） | https://github.com/googleads/googleads-mobile-ios-mediation-line |
| Fyber | https://github.com/googleads/googleads-mobile-ios-mediation-dtexchange |
| InMobi | https://github.com/googleads/googleads-mobile-ios-mediation-inmobi |
| Mintegral | https://github.com/googleads/googleads-mobile-ios-mediation-mintegral |
| Pangle | https://github.com/googleads/googleads-mobile-ios-mediation-pangle |
| UnityAds | https://github.com/googleads/googleads-mobile-ios-mediation-unity |
| Vungle（Lift Off） | https://github.com/googleads/googleads-mobile-ios-mediation-liftoffmonetize |

### Other Linker Flagsに `-ObjC` を追加する

1. Xcodeで対象の **Target** を選択し、**Build Settings** タブを開きます。
2. 検索フィールドに `Other Linker Flags` と入力します。
3. **Other Linker Flags** の値に `-ObjC` を追加します。

### 更新方法

> [!NOTE]
> AdMobメディエーションおよび導入いただいている各アドネットワークのSDKは、月に1回程度のペースでバージョンが更新されます。
> 安定した広告配信および計測を維持するため、適宜最新バージョンへの更新をご検討いただけますと幸いです。

Swift Package Managerで導入している場合は、Xcode上でPackageのバージョンを更新します。

アドフリくんSDKのPackage（`Adfurikun-SPM-Core`、`Adfurikun-SPM-AdMob-Mediation`、アドフリくん配下のアドネットワークのPackage）は、一部のPackageだけを更新せず、まとめて同じリリースのバージョンに更新してください。詳細は[SDKの更新方法](アドフリくんSDKの更新#swift-package-managerを使う場合)を参照してください。

AdMob SDKを更新する場合は、AdMob配下のアドネットワークのMediation Adapterも併せて更新してください。

#### 最新バージョンに更新する

**Dependency Rule** に **[Up to Next Major Version]** を指定している場合は、次の手順で指定範囲内の最新バージョンに更新できます。

1. Xcodeでプロジェクトを開きます。
2. メニューの **File > Packages > Update to Latest Package Versions** を選択します。
3. 更新が完了したら、プロジェクト設定画面の **Package Dependencies** タブで、各Packageのバージョンが更新されていることを確認します。

#### バージョンを指定して更新する

特定のバージョンに更新する場合や、メジャーバージョンを更新する場合は、各Packageの **Dependency Rule** を変更します。

1. Xcodeでプロジェクトファイル（`.xcodeproj`）を選択します。
2. プロジェクト設定画面の **Package Dependencies** タブを開きます。
3. 一覧から更新するPackageを選択し、**Dependency Rule** で更新後のバージョンを指定します。
4. 更新するすべてのPackageについて、手順3と同様に更新後のバージョンを指定します。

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

### 更新方法

> [!NOTE]
> AdMobメディエーションおよび導入いただいている各アドネットワークのSDKは、月に1回程度のペースでバージョンが更新されます。
> 安定した広告配信および計測を維持するため、適宜最新バージョンへの更新をご検討いただけますと幸いです。

CocoaPodsで導入している場合は、ターミナルでPodfileがあるディレクトリに移動し、`pod update` を実行します。

Podfileでバージョンを指定していない場合は、次のコマンドで最新バージョンに更新できます。

``` sh
$ pod update
```

特定のPodだけを更新する場合は、Pod名を指定します。以下は、上記のPodfileの例で導入したPodを更新する例です。

``` sh
$ pod update AdfurikunSDK-iOS Google-Mobile-Ads-SDK GoogleMobileAdsMediationAppLovin GoogleMobileAdsMediationUnity
```

Podfileでバージョンを指定している場合は、Podfileのバージョンを更新後のバージョンに書き換えてから `pod update` を実行してください。

アドフリくんSDK（`AdfurikunSDK-iOS`）のPodは、一部のsubspecだけを更新せず、まとめて同じバージョンに更新してください。また、AdMob SDKを更新する場合は、AdMob配下のアドネットワークのMediation Adapterも併せて更新してください。
