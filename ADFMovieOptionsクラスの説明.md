# ADFLogger

```objc
+ (void)setLogLevel: (ADFLogLevel)level;
```

パラメータ | 説明
:--- | :---
`ADFLogLevel ` | ログレベル
`ADFLogLevelVerbose` | 全ログを出力
`ADFLogLevelNone` | ログ出力しない

アドフリくんのログ出力設定をします。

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
パラメータ | 説明
:--- | :---
`gender ` | 性別
`ADFMovieOptions_Gender_Other` | その他
`ADFMovieOptions_Gender_Male` | 男性
`ADFMovieOptions_Gender_Female` | 女性

アプリユーザーの性別を設定します。

---

```objc
+ (void)setSoundState:(ADFMovieOptions_Sound)sound;
+ (ADFMovieOptions_Sound)getSoundState;
```
パラメータ | 説明
:--- | :---
`sound ` | 音設定
`ADFMovieOptions_Sound_Default` | デフォルト
`ADFMovieOptions_Sound_On` | 音有り
`ADFMovieOptions_Sound_Off` | 音無し

広告の音を出力設定をします。デフォルト設定ではリワード、インタースティシャルは音有り、ネイティブは音無しです。

---

```objc
+ (void)setTestMode:(BOOL)testMode;
+ (BOOL)getTestMode;
```

パラメータ | 説明
:--- | :---
`testMode ` | テストモード設定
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

パラメータ | 説明
:--- | :---
`transitInApp ` | アプリ内で遷移するか

広告をClickした時にアプリ内で遷移するか、外部ブラウザで遷移するかを設定します。
アドネットワークが8000番代の広告に適応されます。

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

