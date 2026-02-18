# Privacy設定について

## GDPR関連設定方法

アプリケーションをEU圏内のユーザにリリースする際には個人情報の使用についてユーザから同意を得る必要があります。

アドフリくんSDKが提供するAPIを呼び出すことで、ユーザからの同意有無をGDPR対応をしているアドネットワークに設定することができます。

### API の使用方法

**AdfurikunSdk**　クラスの以下のメソッドを使用して、ユーザからの同意有無を引数として設定します。

```objc
+ (void)setHasUserConsent:(BOOL)hasUserConsent;
```

`hasUserConsent ` | ユーザが個人情報使用について同意しているか
:--- | :---
`YES` | EU圏内のユーザが個人情報使用について同意している
`NO` | EU圏内のユーザが個人情報使用について同意してない

アプリケーションを使うユーザがEU圏外の場合には、この関数を呼び出す必要はありません。
**EU圏内のみユーザの同意状況に合わせて関数を呼び出してください。**

### GDPR対応するアドネットワーク

|アドネットワーク|
| :-: |
|AppLovin|
|AdMob|
|Fyber|
|ironSource|
|InMobi|
|Mintegral|
|Pangle|
|UnityAds|
|Vungle|

## COPPA関連設定方法

アプリケーションのリリースに向けてCOPPA関連の対応が必要な場合、導入するアドネットワークにも設定が必要になります。

必要に応じて下記APIを使って設定を行ってください。なお、本機能はCOPPA対応は不必要な場合には呼び出さないでください。

### API の使用方法

**AdfurikunSdk**　クラスの以下のメソッドを使用して、ユーザが13歳未満かを設定します。

```objc
+ (void)isChildDirected:(BOOL)childDirected;
```

`childDirected ` | ユーザが13歳未満かを設定
:--- | :---
`YES` | COPPAに準じて個人情報を使わず広告を流すように設定
`NO` | COPPAの対象外になるため、個人情報を使っての広告再生ができる

### COPPA対応するアドネットワーク

|アドネットワーク|
| :-: |
|AdMob|
|Fyber|
|ironSource|
|InMobi|
|Mintegral|
|Pangle|
|UnityAds|
|Vungle|

## 未成年ユーザーに対する、特定アドネットワークの無効化について

ユーザーが未成年（18歳未満）の場合、以下の API を使用して設定を行ってください。<br>
利用規約により未成年の利用を禁止されているアドネットワークの動作を封鎖することができます。

### API の使用方法

**AdfurikunSdk** クラスの以下のメソッドを使用して、未成年ユーザーに対して特定アドネットワークの動作を無効化します。

 ```objc
+ (void)setUserIsMinor;
```

### 対応するアドネットワーク

|アドネットワーク|
|:---|
|AdMob|
|AppLovin|
|Fyber|
|IronSource|
|InMobi|
|Mintegral|
|Pangle|
|UnityAds|
|Vungle|

---
