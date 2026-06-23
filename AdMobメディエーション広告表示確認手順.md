# AdMob メディエーション広告の表示確認手順

本ドキュメントでは、AdMobメディエーションが正常に動作し、各アドネットワークから広告が適切に配信されているかを検証するための手順を説明します。

---

## 1. 事前準備：テストデバイスの登録（必須）

**Ad Inspectorの起動を含め、メディエーションのテストを行うには、対象端末が「テストデバイス」としてAdMobに登録されていることが必須条件となります。** 登録は以下のいずれかの方法で行ってください。

> **参考：公式ドキュメント**
> 詳細はAdMob公式ドキュメント（[iOS](https://developers.google.com/admob/ios/test-ads?hl=ja#enable_test_devices) / [Android](https://developers.google.com/admob/android/test-ads?hl=ja#enable_test_devices) / [Unity](https://developers.google.com/admob/unity/test-ads?hl=ja#enable_test_devices)）をご参照ください。

### 方法1：AdMob 管理画面で追加する（推奨）

1. AdMob管理画面にログインします。
2. サイドメニューから「設定」>「テストデバイス」を開きます。
3. 「テストデバイスを追加」をクリックします。
4. 端末のプラットフォーム、デバイスID（広告識別子など）を入力し、保存します。

### 方法2：プログラムで追加する

アプリを実行して広告リクエストを行うと、コンソールやログにテストデバイスIDが出力されます。そのIDを取得し、各プラットフォームに合わせてコード内で設定します。

#### iOS の場合

広告リクエスト実行後、コンソールに以下のようなメッセージが出力されます。

```text
<Google> To get test ads on this device, set:
GADMobileAds.sharedInstance.requestConfiguration.testDeviceIdentifiers =
@[ @"2077ef9a63d2b398840261c8221a0c9b" ];

```

上記で出力されたコードを、プログラムのSDK初期化処理などの適切な箇所に追記します。

#### Android の場合

広告リクエスト実行後、Logcatに以下のようなメッセージが出力されます。

```text
I/Ads: Use RequestConfiguration.Builder.setTestDeviceIds(Arrays.asList("33BE2250B43518CCDA7DE426D04EE231"))
to get test ads on this device."

```

上記で出力されたコードを、プログラムのSDK初期化処理などの適切な箇所に追記します。

#### Unity の場合

上記のOS別のログから取得したデバイスIDを使用し、プログラムの初期化部分に以下のように追記します。

```c#
List<string> testDeviceIds = new List<string> { "YOUR_TEST_DEVICE_ID" };

RequestConfiguration requestConfiguration = new RequestConfiguration
{
    TestDeviceIds = testDeviceIds
};
MobileAds.SetRequestConfiguration(requestConfiguration);

```

---

## 2. Ad Inspector の概要と起動

### Ad Inspector とは？

Ad Inspectorは、**アプリ内でリアルタイムにAdMobメディエーションの状況を確認できるツール**です。
通常の設定では、複数のアドネットワークからオークション形式等で自動的に最適な広告が選ばれますが、Ad Inspectorを使うことで、特定のADNWを指定してテスト広告を強制配信させたり、エラーの原因を調査したりできます。

**【重要】**

* **テストデバイスとして登録された端末でのみ動作します。** 通常の一般ユーザー端末では絶対に起動しません。
* 起動を試みる前に、必ず**AdMob SDKの初期化（Initialize）が完了していること**を確認してください。

> **参考：公式ドキュメント**
> [iOS](https://developers.google.com/admob/ios/ad-inspector/launch-ad-inspector?hl=ja) / [Android](https://developers.google.com/admob/android/ad-inspector/launch-ad-inspector?hl=ja) / [Unity](https://developers.google.com/admob/unity/ad-inspector/launch-ad-inspector?hl=ja)

### 起動方法

以下のいずれかの方法で起動できます。

#### 方法1：ジェスチャーで起動する

1. AdMob管理画面の「テストデバイス」設定で、対象端末の「Ad inspector」項目から任意のジェスチャー（シェイク、または2回フリック）を選択します。
2. 設定が反映されるまで数分待ちます。
3. アプリを起動して広告リクエストを行った後、設定したジェスチャーを端末上で実行すると画面にオーバーレイ表示されます。

#### 方法2：プログラムで起動する

APIを呼び出すことで、ボタンタップ時など任意のタイミングで起動できます。

**iOS (Swift)**

```swift
MobileAds.shared.presentAdInspector(from: viewController) { error in
    if let error = error { print("起動失敗: \(error.localizedDescription)") }
}

```

**Android (Kotlin)**

```kotlin
MobileAds.openAdInspector(context) { error ->
    error?.let { Log.e("AdMob", "起動失敗: ${it.message}") }
}

```

**Unity (C#)**

```c#
MobileAds.OpenAdInspector((AdInspectorError error) => {
    if (error != null) { Debug.LogError("起動失敗: " + error.GetMessage()); }
});

```

---

## 3. メディエーションネットワークの単一テスト（Single ad source test）

Ad Inspector内の「Single ad source test（単一広告ソーステスト）」機能を使用すると、メディエーション環境下にある特定のアドネットワークや、アドフリくんだけを指名して広告表示テストが行えます。

### テスト手順

1. Ad Inspector画面の下部にある **「Single ad source test」** のスイッチを **ON** にします。
2. テスト可能な広告ソース（各アドネットワーク、アドフリくん）のリストがポップアップで表示されます。
3. **テストしたい広告ソース** のチェックボックスをONにします。
4. **「Start test」** ボタンを押下します。
5. アプリの画面に戻り、対象の広告枠で広告リクエストを実行します。
6. 指定した広告ソースのテスト広告が正常に表示されるか確認してください。

![Ad Inspector](images/ad_inspector/ad_inspector.png)

---

### 補足1：主なアドネットワークの表示名

「Single ad source test」のリストには、メディエーションに組み込んでいるアドネットワークが表示されます。代表的なネットワークの表示名は以下の通りです。

| 広告ソースの表示名          | アドネットワーク |
| --------------------------- | ---------------- |
| AdMob Network / Ad Exchange | AdMob            |
| AppLovin                    | AppLovin         |
| InMobi                      | InMobi           |
| Line Ads Network            | Five             |
| Pangle                      | Pangle           |
| Unity Ads                   | Unity Ads        |

### 補足2：アドフリくんの表示名と広告タイプ

「Single ad source test」のリストには、以下の名称が表示されます。テストしたい広告タイプに合わせて、適切なソースを選択してください。

※ **Androidの場合**、表示名の先頭に `jp.tjkapp.adfurikunsdk.moviereward.` が付与されます。

| 表示名（iOS / Android共通）  | 広告タイプ               |
| ---------------------------- | ------------------------ |
| `AdfurikunAdMobReward`       | 動画リワード広告         |
| `AdfurikunAdMobInterstitial` | インタースティシャル広告 |
| `AdfurikunAdMobAppOpenAd`    | アプリ起動時広告         |
| `AdfurikunAdMobNativeAd`     | ネイティブ広告           |
| `AdfurikunAdMobBanner`       | バナー広告               |
| `AdfurikunAdMobRectangle`    | レクタングル広告         |
