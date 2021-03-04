## iOS14対応について

アドフリくんSDK 3.8.0でサポートするアドネットワークのiOS14対応状況です。

| SDK | Version | iOS14でIDFA取得可能 | SKAdNetwork対応 | SKAdNetwork ID List | 参考 |
| :--: | :--: | :--: | :--: | :--: | :--: |
| AdColony | 4.5.0 | ○ | ○ | [ファイル](./skadnetwork/skadnetwork_id_adcolony.xml) ※ **2021/03/05更新** | [Link](https://github.com/AdColony/AdColony-iOS-SDK/blob/master/AdNetworks.csv) | 
| AdCorsa | 2.2.1 | ○ | ☓ |  | | 
| AfiO | 6.1.0 | ○ | ○ | [ファイル](./skadnetwork/skadnetwork_id_afio.xml) ※ 2020/12/15更新 | [Link](https://github.com/amoad/amoad-ios-sdk/wiki/SDK-導入ガイド)| 
| AppLovin | 6.15.2 | ○ | ○ | [ファイル](./skadnetwork/skadnetwork_id_applovin.xml) ※ 2020/12/15更新| [Link](https://dash.applovin.com/o/account#skadnetwork_info) ※ ログインアカウント必要 | 
| Five | 20201222 | ○ | ○ |[ファイル](./skadnetwork/skadnetwork_id_five.xml) ※ **2021/03/05更新** | [Link](https://s3-ap-northeast-1.amazonaws.com/fivecdm-public/release-sdk/ios/skadnetwork/ad_network_ids.txt) | 
| Maio | 1.5.6 | ○ | ☓ | | | 
| Nend | 7.0.2 | ○ | ○ | [ファイル](./skadnetwork/skadnetwork_id_nend.xml) ※ 2020/12/15更新 | [Link](https://github.com/fan-ADN/nendSDK-iOS/wiki/iOS14以降の対応について) | 
| Pangle | 3.4.2.3 | ○ | ○ | [ファイル](./skadnetwork/skadnetwork_id_pangle.xml) ※ 2020/12/15更新 | [Link](https://www.pangleglobal.com/union/media/union/download/detail?id=2&osType=ios&platform=ios) ※ ログインアカウント必要 | 
| Tapjoy | 12.7.1 | ○ | ○ | [ファイル](./skadnetwork/skadnetwork_id_tapjoy.xml) ※ **2021/03/05更新** | [Link](https://dev.tapjoy.com/jp/support/iOS-14) ※ ログインアカウント必要| 
| UnityAds | 3.6.0 | ○ | ○ |[ファイル](./skadnetwork/skadnetwork_id_unityads.xml) ※ **2021/03/05更新** | [Link](https://unityads.unity3d.com/help/ios/skadnetwork-ids) | 
| Vungle | 6.9.1 | ○ | ○ |[ファイル](./skadnetwork/skadnetwork_id_vungle.xml) ※ **2021/03/05更新** | [Link](https://support.vungle.com/hc/en-us/articles/360002925791#reference-sample-app-and-source-code-0-3)| 
| AdMob | 7.68.0 | ○ | ○ | [ファイル](./skadnetwork/skadnetwork_id_admob.xml) ※ 2020/12/15更新 | [Link](https://developers.google.com/admob/ios/ios14?hl=ja#skadnetwork) | 
| Facebook Audience Network | 6.2.0 | ○ | ○ | [ファイル](./skadnetwork/skadnetwork_id_fan.xml) ※ 2020/12/15更新| [Link](https://developers.facebook.com/docs/audience-network/guides/SKAdNetwork)| 

## SKAdNetwork情報追加

SKAdNetworkを対応するアドネットワークSDKを導入する際にはアプリケーションのInfo.plistにSKAdNetwork ID Listを追加する必要があります。

### Property Listからの追加

![](./images/skadnetwork_plist.png)

1. Info.plistをProperty Listで開いて、”SKAdNetworkItems”をArray Typeで追加します。
2. ArrayのItemをDictionary Typeとして追加します。
3. DictionaryのKeyは”SKAdNetworkIdentifier”、Valueは各ADNWのSKAdNetwork IDを書きます。
4. 全部のSKAdNetwork IDを2~3を繰り返して設定します。

### Source Codeからの追加

複数のSKAdNetwork IDを追加する時、Property Listで追加するのは大変なので、Source Code（XML）からの追加もできます。

```xml
	<key>SKAdNetworkItems</key>
	<array>
		<dict>
			<key>SKAdNetworkIdentifier</key>
			<string>sample1.skadnetwork</string>
		</dict>
		<dict>
			<key>SKAdNetworkIdentifier</key>
			<string>sample2.skadnetwork</string>
		</dict>
	</array>
```

アドフリくんSDKがサポートするアドネットワークのSKAdNetwork ID Listは上記のテーブルにあるファイルからD/Lができます。導入しているアドネットワークのものを使って設定してください。複数のアドネットワークで同じIDを使う場合もありますので適切な対応を行ってください。また、SKAdNetwork IDは小文字にする必要があります。

SKAdNetworkを追加する方法については[Apple Document](https://developer.apple.com/documentation/storekit/skadnetwork/configuring_the_participating_apps)を参考してください。

##  <a id="default_browser"></a> Default Browserを変更した端末での遷移について

iOS14からDefault BrowserをSafari以外に設定した場合、一部の広告でクリックした時の遷移がうまくできないケースがあります。
その対応のため、Info.plistで次のような設定を行ってください。

![](./images/default_browser_plist.png)

```xml
　<key>LSApplicationQueriesSchemes</key>
　　<array>
　　　<string>http</string>
　　　<string>https</string>
　　</array>
```
