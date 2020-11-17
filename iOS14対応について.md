## iOS14対応について

アドフリくんSDK 3.7.0でサポートするアドネットワークのiOS14対応状況です。

| SDK | Version | iOS14でIDFA取得可能 | SKAdNetwork対応 | SKAdNetwork ID List |
| :--: | :--: | :--: | :--: | :--: |
| AdColony | 4.3.1以上 | ○ | ○ | [Link](https://github.com/AdColony/AdColony-iOS-SDK/blob/master/AdNetworks.csv) | 
| AdCorsa | 2.2.1 | ○ | ☓ |  | 
| AfiO | 6.1.0以上 | ○ | ○ | [Link](https://github.com/amoad/amoad-ios-sdk/wiki/SDK-導入ガイド) | 
| AppLovin | 6.13.5以上 | ○ | ○ | [Link](https://dash.applovin.com/o/account#skadnetwork_info) | 
| Five | 20200909以上 | ○ | ○ | [Link](https://s3-ap-northeast-1.amazonaws.com/fivecdm-public/release-sdk/ios/skadnetwork/ad_network_ids.txt) | 
| Maio | 1.5.5 | ○ | ☓ | | 
| Nend | 7.0.0以上 | ○ | ○ | [Link](https://github.com/fan-ADN/nendSDK-iOS/wiki/iOS14以降の対応について) | 
| Pangle | 3.2.5.2以上 | ○ | ○ | [Link](https://ad.oceanengine.com/union/media/union/download/detail?id=2&osType=ios) | 
| Tapjoy | 12.7.0以上 | ○ | ○ | [Link](https://dev.tapjoy.com/ja/sdk-integration/ios/getting-started-guide-publishers-ios/) | 
| UnityAds | 3.4.8以上 | ○ | ○ | [Link](https://unityads.unity3d.com/help/ios/skadnetwork-ids) | 
| Vungle | 6.8.1 | ○ | ○ |[Link](https://vungle.com/skadnetworkids.xml) | 
| AdMob | 7.64.0 | ○ | ○ | [Link](https://developers.google.com/admob/ios/ios14?hl=ja#skadnetwork) | 
| Facebook Audience Network | 6.0.0以上 | ○ | ○ | [Link](https://developers.facebook.com/docs/audience-network/guides/SKAdNetwork)| 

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

アドフリくんSDKがサポートするアドネットワークのSKAdNetwork ID Listは[Link](./images/skadnetwork_id_list.txt)からもD/Lができますので、コピーアンドペーストをして追加もできます。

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
