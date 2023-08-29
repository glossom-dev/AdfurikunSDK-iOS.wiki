# SDKの導入方法

## CocoaPodsを使う場合

### 1. CocoaPodsをインストール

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


### 2. アドフリくんSDKを導入する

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

### 3. ビルドエラーが発生する時の対応

**TODO : FAQの方に移動**

- カスタム連携で導入するアドネットワークSDKのバージョンが開発環境によってビルドエラーが発生する時Podspecで定義されているバージョンを変更する必要があります。
詳しい内容は、[変更手順](CocoaPodsを修正して利用する場合)を参考にしてください。

- 以下のビルドエラーが発生した場合、CocosPodsのバージョンを更新（v1.11.2以上）してお試し下さい。

```
~~~~~~
/AppLovinSDK.framework/AppLovinSDK' for architecture arm64
clang: error: linker command failed with exit code 1 (use -v to see invocation)
```

**TODO : PodspecのPathを設定する方法をFAQの方に移動**

# 1. 概要

カスタム連携で導入できるFAN, AdMob, MoPubの場合、開発環境によってはpodspecに書いてあるバージョンではビルドが出来ないケースがあります。その時にはアドフリくんSDKでサポートする[バージョン範囲内](アドネットワークとサポートする広告情報)ならどのバージョンを入れても動作には問題ありません。

# 2. 手順

### a. PodspecをD/Lする

[Link](https://github.com/glossom-dev/AdfurikunSDK-iOS/blob/master/AdfurikunSDK-iOS.podspec)からPodspecファイルをD/Lします。

### b. Podspecを修正する

ビルドが出来ないアドネットワークSDKのバージョン情報を修正します。

```
  s.subspec 'AdMob' do |admob|
    admob.dependency 'AdfurikunSDK-iOS/Core'
    admob.dependency 'Google-Mobile-Ads-SDK', '7.64.0'  ★　ここ
    admob.source_files = '**/adnetworks/AdMob/*.{h,m}'
    admob.resource = '**/adnetworks/AdMob/*.txt'
  end
```

インストールするバージョン情報は開発環境によって違いますので、各アドネットワークのドキュメントを参考してください。

また、カスタム連携以外のアドネットワークSDKのバージョンに対しては変更することで正常動画できない可能性がありますので、変更しないでください。

### c. Podfileを変更する

修正したPodspecファイルをXcode Project Folderにコピーしておきます。

その後、Podfileの中身を修正することで、修正したPodspecファイルをベースで各SDKをインストールすることが出来ます。

```
  pod 'AdfurikunSDK-iOS', :podspec => './AdfurikunSDK-iOS.podspec'　★ Pathは環境に合わせる
```

## 手動で追加する場合

### プロジェクトへの AdfurikunSDK 追加
  
**TODO : SDKをD/Lする手順追加**

① アドフリくんの管理画面にログインします。<br>
② 「広告枠」タブの「広告枠」→対象とする広告枠名のリンクをクリックします。<br>
③ 表示された下記の赤枠部分が<span style="color:red;"><u>広告枠ID(App ID)</u></span>です。これをコピーして使用します。

④`ADFMovieReward.xcframework`をXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。
 
![Sdk Setting](images/sdkSetting/1-1-1.png)

⑤同様に使用するアドネットワークフォルダをXcodeにドラッグ&ドロップします。<br>

⑥**Build Phases > Link Binary With Libraries** を展開して+ボタンを押下します。<br>
[[フレームワーク情報]]を参考にフレームワーク・ライブラリを追加します。

![Sdk Setting](images/sdkSetting/1-1-2.png)
 
⑦**Targets > Build Settings > Linking > Other Linker Flags**を展開して、下記の2つのリンカーフラグを設定してください。

- `-ObjC`
- `-fobjc-arc`

<span style="color:red;">※ 上記でビルドが通らない場合 、下記リンカーフラグの追加をお試し下さい。</span>

- `-all_load`

![Sdk Setting](images/sdkSetting/1-1-3.png)
