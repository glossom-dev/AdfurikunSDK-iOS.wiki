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
    
CocoaPodsはv1.14.2以上の最新バージョンを使ってください。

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
　　　　
アドフリくんがサポートする全アドネットワークのSDKとアダプタファイルが設置されます。

もし、アプリケーションで使うアドネットワークのみ設置するようにするためにはアドネットワークを特定してください。

#### アドネットワーク名について
|<利用するアドネットワーク>|説明 / アドネットワーク番号|
|:---|:---|
|All|全てのadnwを利用|
|Core|Adfurikunだけを利用|
|AppLovin|6000|
|UnityAds|6001|
|maio|6004|
|Vungle|6006|
|Five|6008|
|AfiO|6010|
|Pangle|6017|
|AdMob|6019|
|ironSource|6110|
|Mintegral|6120|
|Fyber|6140|
|InMobi|6190|

例：
ApplovinとFyberを利用する場合

```
pod 'AdfurikunSDK-iOS/AppLovin'
pod 'AdfurikunSDK-iOS/Fyber'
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


## 手動で追加する場合

### プロジェクトへの AdfurikunSDK 追加
  
① アドフリくんの管理画面にログインします。<br>
② 「ダウンロード」タブの「各種ダウンロード」メニューから必要なSDKをダウンロードします。<br>
③ ファイルを解凍して`ADFMovieReward.xcframework`をXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Sdk Setting](images/sdkSetting/1-1-1.png)

④ 同様に使用するアドネットワークフォルダをXcodeにドラッグ&ドロップします。<br>

⑤ **Build Phases > Link Binary With Libraries** を展開して+ボタンを押下します。<br>
[[フレームワーク情報]]を参考にフレームワーク・ライブラリを追加します。

![Sdk Setting](images/sdkSetting/1-1-2.png)

⑥ **Targets > Build Settings > Linking > Other Linker Flags**を展開して、下記の2つのリンカーフラグを設定してください。

- `-ObjC`
- `-fobjc-arc`

<span style="color:red;">※ 上記でビルドが通らない場合 、下記リンカーフラグの追加をお試し下さい。</span>

- `-all_load`

![Sdk Setting](images/sdkSetting/1-1-3.png)

⑦ 次のアドネットワークの場合には、Frameworkの設定変更をしないとアプリケーション起動時にCrashする恐れがあるため **Project設定画面 > Frameworks, Libraries, and Embedded Content** メニューで **Embed & Sign** にしてください。

![Sdk Setting](images/sdkSetting/1-1-4.png)

 - AppLovin (AppLovinSDK.xcframework)
 - maio (maio.xcframework)
