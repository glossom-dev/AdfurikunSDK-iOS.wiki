
# 1. CocoaPodsをインストール

＜公式ガイド＞  
http://guides.cocoapods.org/using/getting-started.html

1. CocoaPodsをインストール

    ```
    $ sudo gem install cocoapods
    ```

2. リポジトリ情報のセットアップ

    ```
    $ pod setup
    ```


# 2. アドフリくんSDKを導入する

＜公式ガイド＞  
http://guides.cocoapods.org/using/using-cocoapods.html

1. Podfileの作成
    - .xcodeprojのプロジェクトファイルのディレクトリにcdで移動後、下記を実行します。
      ```
      $ pod init
      ```

2. Podfile に追記
    - 1.で生成されたPodfileに以下の記述を追加します。
      ```
      pod 'AdfurikunSDK-iOS'
      ```
　　　　
アドフリくんがサポートする全AdnetworkのSDKとAdapterが設置されます。

もし、アプリケーションで使うAdnetworkのみ設置するようにするためにはAdnetworkを特定してください。

|<利用するADNW>|説明 / アドネットワーク番号|
|:---|:---|
|All|全てのadnwを利用|
|Core|Adfurikunだけを利用|
|AppLovin|6000|
|UnityAds|6001|
|AdColony|6002|
|Maio|6004|
|Tapjoy|6005|
|Vungle|6006|
|Five|6008|
|NendAd|6009|
|Afio|6010|
|Pangle|6017|
|AdMob|6019|
|ironSource|6110|
|Mintegral|6120|
|Fyber|6140|
|Zucks|6150|

例：
ApplovinとNendを利用する場合

```
pod 'AdfurikunSDK-iOS/AppLovin'
pod 'AdfurikunSDK-iOS/NendAd'
```

3. AdMob SDKは最新バージョンが設置されます。もし、アプリケーションで導入するバージョンが違う場合はPodfileにAdMob SDKをバージョン指定して導入することでそのバージョンが導入できます。

```
  pod 'Google-Mobile-Ads-SDK', '9.10.0'
```

4. ライブラリをインストール

    - ライブラリの新規追加の場合
      ```
      $ pod install
      ```
    - 更新、削除の場合。Podfileを編集した場合は、以下のコマンドを実行します。
      ```
      $ pod update
      ```

5. .xcworkspaceを開いてアプリを開発する

    - 自動生成されたファイル **プロジェクト名.xcworkspace**を開き、アプリの開発を行います。
    - AdMobを導入した場合は、Info.plistにアプリID設定が必要になります。設定をしない場合はアプリ起動直後にクラッシュが発生します。[参考](https://developers.google.com/admob/ios/quick-start?hl=ja#update_your_infoplist)

key | AdMobの管理画面で作成したアプリID
:--- | :---
`GADApplicationIdentifier ` | アプリID

# 3. ビルド
任意の`swift`（または`Objective-C`）ファイルに以下の`import`文を記述し、一旦ビルド (`Clean Build Folder`)します。  
エラーが発生せずにビルドが成功すれば、正常に SDK が追加できています。広告SDKの実装に進んで下さい。

<details open>
<summary><u><b>Swift</b></u></summary>

```swift
import ADFMovieReward
```

</details>

<details>
<summary><u><b>Objective-C</b></u></summary>

```objc
#import <ADFMovieReward/ADFmyMovieReward.h>
```

</details>

# 4. ビルドエラーが発生する時の対応
- カスタム連携で導入するアドネットワークSDKのバージョンが開発環境によってビルドエラーが発生する時Podspecで定義されているバージョンを変更する必要があります。
詳しい内容は、[変更手順](CocoaPodsを修正して利用する場合)を参考にしてください。

- 以下のビルドエラーが発生した場合、CocosPodsのバージョンを更新（v1.11.2以上）してお試し下さい。

```
~~~~~~
/AppLovinSDK.framework/AppLovinSDK' for architecture arm64
clang: error: linker command failed with exit code 1 (use -v to see invocation)
```
