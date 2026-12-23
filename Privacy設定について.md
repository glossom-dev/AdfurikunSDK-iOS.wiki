# Privacy設定について

> [!NOTE]
> Privacy 設定の API は、**広告タイプを問わず、広告枠の初期化より前**に呼び出してください。
> 広告タイプごとの初期化処理は、次のとおりです。
>
> |広告タイプ|初期化処理|
> |:--|:--|
> |動画リワード|`ADFmyMovieReward` の `initializeWithAppID:` と `getInstance:delegate:`|
> |インタースティシャル|`ADFmyInterstitial` の `initializeWithAppID:` と `getInstance:delegate:`|
> |ネイティブ|`ADFmyNativeAd` の `createInstance:`|
> |バナー|`ADFmyBanner` の `createInstance:`|
> |レクタングル|`ADFmyRectangle` の `createInstance:`|
> |アプリ起動時|`ADFmyAppOpenAd` の `initializeWithAppID:` と `getInstance:delegate:`|

## GDPR関連設定方法

アプリケーションをEU圏内のユーザーにリリースする際には個人情報の使用についてユーザーから同意を得る必要があります。

アドフリくんSDKが提供するAPIを呼び出すことで、ユーザーからの同意有無をGDPR対応をしているアドネットワークに設定することができます。

### API の使用方法

**AdfurikunSdk**　クラスの以下のメソッドを使用して、ユーザーからの同意有無を引数として設定します。

```objc
+ (void)setHasUserConsent:(BOOL)hasUserConsent;
```

`hasUserConsent ` | ユーザーが個人情報使用について同意しているか
:--- | :---
`YES` | EU圏内のユーザーが個人情報使用について同意している
`NO` | EU圏内のユーザーが個人情報使用について同意してない

アプリケーションを使うユーザーがEU圏外の場合には、この関数を呼び出す必要はありません。
**EU圏内のみユーザーの同意状況に合わせて関数を呼び出してください。**

### GDPR対応するアドネットワーク

|アドネットワーク|
| :-: |
|AppLovin|
|AdMob|
|Fyber|
|InMobi|
|Mintegral|
|Pangle|
|UnityAds|
|Vungle|

> [!NOTE]
> Pangle は、アドフリくんSDK 4.5.0 以降、`hasUserConsent` の設定値が GDPR の同意状況としては反映されず、「パーソナライズ広告の配信への同意」として反映されます。
> 4.5.0 で使用する Pangle SDK (8.2.1.2) では、GDPR の同意状況を設定する API が提供されていないためです。
> アドフリくんSDK 4.4.0 以前では、GDPR の同意状況として Pangle に反映されます。



## COPPA

アプリをリリースするにあたり、COPPA への対応が必要な場合は、以下の API を使用して設定を行ってください。<br>
なお、COPPA への対応が不要な場合は、本 API を呼び出さないでください。

### API の使用方法

**AdfurikunSdk**　クラスの以下のメソッドを使用して、ユーザーが13歳未満かを設定します。

```objc
+ (void)isChildDirected:(BOOL)childDirected;
```

`childDirected ` | ユーザーが13歳未満かを設定
:--- | :---
`YES` | COPPA に準拠し、個人情報を使用せずに広告を配信する
`NO` | COPPA の対象外として、個人情報を利用した広告配信が可能になる

### 動作が無効化されるアドネットワーク

以下のアドネットワークは、`childDirected`に`true`を設定すると広告配信が無効化されます。

|アドネットワーク|
|:---|
|AppLovin|
|Pangle|
|Vungle|

### 個人情報を使用せずに広告を配信するアドネットワーク

以下のアドネットワークは、`childDirected`に`true`を設定すると個人情報を使用しない形で広告を配信します。

|アドネットワーク|
|:---|
|AdMob|
|Fyber|
|InMobi|
|Mintegral|
|UnityAds|

## 未成年ユーザーに対する、特定アドネットワークの配信制限・無効化について

ユーザーが未成年（18 歳未満）の場合、以下の API を使用して設定を行ってください。<br>
この設定により、利用規約で未成年の利用が禁止されているアドネットワークを無効化し、広告の配信を停止することができます。<br>
また、一部のアドネットワークについては、個人情報を使用しない形での広告配信に切り替わります。

### API の使用方法

**AdfurikunSdk** クラスの以下のメソッドを呼び出すことで、未成年ユーザーへの配信制限を適用します。

 ```objc
+ (void)setUserIsMinor;
```

### 動作が無効化されるアドネットワーク

以下のアドネットワークは、`setUserIsMinor` を呼び出すと広告配信が無効化されます。

|アドネットワーク|
|:---|
|AppLovin|
|Pangle|
|Vungle|

### 個人情報を使用せずに広告を配信するアドネットワーク

以下のアドネットワークは、`setUserIsMinor` を呼び出すと個人情報を使用しない形で広告を配信します。

|アドネットワーク|
|:---|
|AdMob|
|Fyber|
|InMobi|
|Mintegral|
|UnityAds|
