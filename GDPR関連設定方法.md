## GDPR関連設定方法

アプリケーションをEU圏内のユーザにリリースする際には個人情報の使用についてユーザから同意を得る必要があります。

アドフリくんSDKが提供するAPIを呼び出すことで、ユーザからの同意有無をGDPR対応をしているアドネットワークに設定することができます。

### APIの呼び出し

**ADFMovieOptions**　Classには下記の関数があり、ユーザからの同意有無を引数として設定することができます。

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
|AdColony|
|UnityAds|
|Tapjoy|
|Vungle|
|Five|
|Pangle|
|AdMob|
|ironSource|