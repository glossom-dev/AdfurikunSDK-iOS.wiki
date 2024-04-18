# SDK導入について動作確認

アドネットワークSDKが正常に導入されているかをDebug Logで確認ができます。

### Debug LogをONにする

[Debug Log出力設定](広告共通設定クラスの説明#ADFLogger)内容を参考にして、Debug Logを出力してください。

### Log確認

下記のようなDebug Logをチェックします。

```
=== Adnetwork Adapter Information ===
adnetwork key : 6000
adnetwork : AppLovin
sdk version : 12.4.1
adapter revision number : 9
adnetwork class name : ALSdk, [OK]
adnetwork adapter class name : MovieReward6000
============ 
2024-04-18 11:29:29.281 [ADF] [INFO] [-[ADFMovieRewardAdFactory adnetworkIntegrationInformation]_block_invoke_2 L:403](5ddce..00005/0x6000022ecb40) 
=== Adnetwork Adapter Information ===
adnetwork key : 6001
adnetwork : Unity Ads
sdk version : 4.10.0
adapter revision number : 12
adnetwork class name : UnityAds, [OK]
adnetwork adapter class name : MovieReward6001
============ 
2024-04-18 11:29:29.281 [ADF] [INFO] [-[ADFMovieRewardAdFactory adnetworkIntegrationInformation]_block_invoke_2 L:403](5ddce..00005/0x6000022ecb40) 
=== Adnetwork Adapter Information ===
adnetwork key : 6004
adnetwork : maio
sdk version : 2.1.4
adapter revision number : 12
adnetwork class name : Maio.MaioRewarded, [OK]
adnetwork adapter class name : MovieReward6004
============ 
2024-04-18 11:29:29.281 [ADF] [INFO] [-[ADFMovieRewardAdFactory adnetworkIntegrationInformation]_block_invoke_2 L:403](5ddce..00005/0x6000022ecb40) 
=== Adnetwork Adapter Information ===
adnetwork key : 6006
adnetwork : Vungle
sdk version : 7.3.1
adapter revision number : 9
adnetwork class name : VungleAdsSDK.VungleRewarded, [OK]
adnetwork adapter class name : MovieReward6006
============ 
2024-04-18 11:29:29.282 [ADF] [INFO] [-[ADFMovieRewardAdFactory adnetworkIntegrationInformation]_block_invoke_2 L:403](5ddce..00005/0x6000022ecb40) 
=== Adnetwork Adapter Information ===
adnetwork key : 6008
adnetwork : LINE Ads Platform
sdk version : 2.7.20240411
adapter revision number : 6
adnetwork class name : FADVideoReward, [OK]
adnetwork adapter class name : MovieReward6008
```

導入されているアドネットワークの情報が出力されます。

adnetworkにはアドネットワーク名が、SDK versionには導入しているアドネットワークSDKのバージョン情報が出ます。adnetwork class nameの方に **[OK]** と出ていればアドネットワークSDKの導入が正常にされていることです。もし、**[NG]** が出ている場合には当アドネットワークSDKの導入周りの設定を再度確認してください。