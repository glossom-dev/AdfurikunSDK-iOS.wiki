 ## AdMob管理画面でメディエーションを作成
 ※ 詳細は[Google AdMob ヘルプ](https://support.google.com/admob/answer/13407144?hl=ja)を参照してください。
 ### 1. メニューからメディエーションを選択して「メディエーショングループを作成」を行います。<br>
 ![AdMob_Custom](images/AdMobMediation/1-1-1.png)
 
 ### 2. 広告フォーマットとプラットフォームを選択します。
 ![AdMob_Custom](images/AdMobMediation/1-1-2.png)
 - 「プラットフォーム」には対応するOSを選択してください。
 
 ### 広告種類によるAdMobの広告フォーマット

 |広告種類|AdMobの広告フォーマット|
 | :-: | :-: |
 |動画リワード|リワード|
 |インタースティシャル|インタースティシャル|
 |アプリ起動時広告|アプリ起動|
 |ネイティブ|ネイティブアドバンス|
 |レクタングル|バナー|
 |モバイルバナー|バナー|

 ### 3. 必要な情報を入力し、広告ユニットを追加します。
  ![AdMob_Custom](images/AdMobMediation/1-1-3.png)
- 「名前」には任意の文字を入力してください。
- iOSの場合、「セグメント分割」の「IDFA使用の可否」には「すべて」を選択で問題ありません。

 ### 4. 広告のソースから「カスタムイベントを追加」を行います。<br>
 ![AdMob_Custom](images/AdMobMediation/1-1-4.png)

 ### 5. カスタムイベントの「ラベル」と「eCPM」を設定します。<br>
 ![AdMob_Custom](images/AdMobMediation/1-1-5.png)
 - 「ラベル」には任意の文字を入力してください。
 - 「手動 eCPM」に設定する値についてはお問い合わせください。
 
> [!WARNING]
> 以降の手順 (6〜8) は、メディエーションにアドフリくんを連携させるための手順です。
> iOS で連携を行う場合のみ実施してください。
> Android では連携非対応のため、実施不要です。

 ### 6. 「マッピングを追加」を選択します。
 ![AdMob_Custom](images/AdMobMediation/1-1-6.png)
 
 ### 7. 広告ユニットのマッピングから「Class Name」「Parameter (optional)」を設定します。
 
  ![AdMob_Custom](images/AdMobMediation/1-1-7.png)
 
 ### Class Name
 
 以下の表を参考に、広告種類に対応するClass Nameを入力してください。

 |広告種類|Class Name|
 | :-: | :-: |
 |動画リワード|AdfurikunAdMobReward|
 |インタースティシャル|AdfurikunAdMobInterstitial|
 |アプリ起動時広告|AdfurikunAdMobAppOpenAd|
 |ネイティブ|AdfurikunAdMobNativeAd|
 |レクタングル|AdfurikunAdMobRectangle|
 |モバイルバナー|AdfurikunAdMobBanner|
 
 ### Parameter (optional)
 
  Parameter (optional)にはアドフリくんの広告枠IDを入力してください。
 
 - 「マッピング名」には任意の文字を入力してください。
 - 「ネットワーク eCPM」は空欄のままで問題ありません。
 
 ### 8. 「Done」を選択し、マッピング情報を適応します。
 ![AdMob_Custom](images/AdMobMediation/1-1-8.png)
