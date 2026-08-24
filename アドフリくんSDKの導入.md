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
|Afio|6010|
|Pangle|6017|
|AdMob|6019|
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

## Swift Package Managerを使う場合
※ Swift Package Managerでの配布は、アドフリくんSDK v4.4.0から対応しています。

### 1. Package Dependenciesを開く

1. Xcodeでプロジェクトファイル（`.xcodeproj`）を選択します。
2. プロジェクト設定画面の **Package Dependencies** タブを開きます。

### 2. アドフリくん SDKを追加する

1. **Package Dependencies** タブ左下の **+** ボタンをクリックします。
2. 検索フィールドに以下のリポジトリURLを入力します。

    ```
    https://github.com/glossom-dev/Adfurikun-SPM-Core
    ```

3. **Dependency Rule** で導入するバージョンを指定します。
4. **Add Package** ボタンをクリックします。

### 3. 必要なアドネットワークのPackageを追加する

利用するアドネットワークのPackageを手順2と同様に追加します。

1. **Package Dependencies** タブ左下の **+** ボタンをクリックします。
2. 追加するアドネットワークのリポジトリURLを入力します。

| アドネットワーク | リポジトリURL |
|:---|:---|
| AdMob | https://github.com/glossom-dev/Adfurikun-SPM-AdMob |
| Afio | https://github.com/glossom-dev/Adfurikun-SPM-Afio |
| AppLovin | https://github.com/glossom-dev/Adfurikun-SPM-AppLovin |
| Five | https://github.com/glossom-dev/Adfurikun-SPM-Five |
| Fyber | https://github.com/glossom-dev/Adfurikun-SPM-Fyber |
| InMobi | https://github.com/glossom-dev/Adfurikun-SPM-InMobi |
| Maio | https://github.com/glossom-dev/Adfurikun-SPM-Maio |
| Mintegral | https://github.com/glossom-dev/Adfurikun-SPM-Mintegral |
| Pangle | https://github.com/glossom-dev/Adfurikun-SPM-Pangle |
| UnityAds | https://github.com/glossom-dev/Adfurikun-SPM-UnityAds |
| Vungle | https://github.com/glossom-dev/Adfurikun-SPM-Vungle |

3. **Dependency Rule** で導入するバージョンを指定します。**[Up to Next Major Version]** を選択することをおすすめします。
4. **Add Package** ボタンをクリックします。
5. 利用するアドネットワークの数だけ上記を繰り返します。

### 4. Other Linker Flagsに `-ObjC` を追加する

1. Xcodeで対象の **Target** を選択し、**Build Settings** タブを開きます。
2. 検索フィールドに `Other Linker Flags` と入力します。
3. **Other Linker Flags** の値に `-ObjC` を追加します。

## 手動で追加する場合

### プロジェクトへの AdfurikunSDK 追加
  
① アドフリくんの管理画面にログインします。<br>
② 「ダウンロード」タブの「各種ダウンロード」メニューから必要なSDKをダウンロードします。<br>
③ ファイルを解凍して`ADFMovieReward.xcframework`をXcodeにドラッグ&ドロップします。<br>
「Add to targets」で対象のプロジェクトを選択してFinishを押下します。

![Sdk Setting](images/sdkSetting/1-1-1.png)

④ 同様に使用するアドネットワークフォルダをXcodeにドラッグ&ドロップします。<br>
※ `adnetworks/AdMob`フォルダには、固定バージョンの`GoogleMobileAds.xcframework`が入っています。[アドネットワークとサポートする広告情報#AdMob SDKのバージョン情報](アドネットワークとサポートする広告情報#admob-sdkのバージョン情報)に記載のバージョンは自由に差し替えて問題ないため、アプリの状況に応じて差し替えてください。<br>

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
