# ADFLogger

```objc
+ (void)setLogLevel: (ADFLogLevel)level;
```

ADFLogLevel | ログレベル
:--- | :---
`ADFLogLevelVerbose` | 全ログを出力
`ADFLogLevelTrace` | Traceログを出力
`ADFLogLevelDebug` | Debugログを出力
`ADFLogLevelInfo` | Informationログを出力
`ADFLogLevelWarning` | 警告ログを出力
`ADFLogLevelError` | エラーログを出力
`ADFLogLevelSevere` | クリティカルログを出力
`ADFLogLevelNone` | ログ出力しない

アドフリくんのログ出力設定をします。

デフォルトはADFLogerLevelSevereになっています。アドフリくんの動作を確認するためにはVerboseに設定してください。

---

# ADFMovieOptions

```objc
+ (NSString * _Nonnull)version;
```

アドフリくんのバージョンを返します。

---
```objc
+ (void)setUserGender:(ADFMovieOptions_Gender)gender;
+ (ADFMovieOptions_Gender)getUserGender;
```
gender | 性別
:--- | :---
`ADFMovieOptions_Gender_Other` | その他
`ADFMovieOptions_Gender_Male` | 男性
`ADFMovieOptions_Gender_Female` | 女性

アプリユーザーの性別を設定します。

---

```objc
+ (void)setSoundState:(ADFMovieOptions_Sound)sound;
+ (ADFMovieOptions_Sound)getSoundState;
```
sound | 音設定
:--- | :---
`ADFMovieOptions_Sound_Default` | デフォルト
`ADFMovieOptions_Sound_On` | 音有り
`ADFMovieOptions_Sound_Off` | 音無し

広告の音を出力設定をします。デフォルト設定ではリワード、インタースティシャルは音有り、ネイティブは音無しです。

---

```objc
+ (void)setTestMode:(BOOL)testMode;
+ (BOOL)getTestMode;
```

testMode | テストモード設定
:--- | :---
`YES` | テストモード
`NO` | 本番モード

広告をテストモードで配信するかを設定します。アプリをリリースする時は`NO`にして下さい。

---

```objc
+ (void)setUserAge:(int)age;
+ (int)getUserAge;
```

パラメータ | 説明
:--- | :---
`age ` | 年齢

アプリユーザーの年齢を設定します。

---

```objc
+ (void)setTransitInApp:(BOOL)transitInApp;
+ (BOOL)getTransitInApp;
```

`transitInApp ` | アプリ内で遷移するか
:--- | :---
`YES` | アプリ内で遷移
`NO` | 外部ブラウザに遷移

広告をClickした時にアプリ内で遷移するか、外部ブラウザで遷移するかを設定します。
アドネットワークが8000番代の広告に適応されます。

---

```objc
+ (void)enableStartupCache;
+ (BOOL)isEnableStartupCache;
```

アプリケーション起動時に、以前読み込みをしたアドフリくん広告データをCacheとして使います。Cacheの有効期限は1時間です。サーバとの通信を省く事ことで広告表示を早める効果があります。

---

# ADFEventSender

```objc
+ (void)sendApplicationLog:(NSString *)log;
+ (void)sendApplicationLog:(NSString *)log appId:(NSString * _Nullable)appId;
```
パラメータ | 説明
:--- | :---
`log ` | イベント内容
`appId ` | イベントを送信する広告枠ID

アプリケーションの情報、アクションなどをアドフリくんのイベントとして送信することができます。
