### Silent Update Notificationによりアプリが起動したときについて

Silent Update Notificationによりアプリケーションがバックグラウンドでデータ更新などを行うケースがあります。<br>
その場合にはアプリケーションが一気に起動されるため、アドフリくんSDKの初期化も集中される恐れがあります。<br>
それを回避するため、didFinishLaunchingWithOptions関数のパラメーターを確認してSilent Update Notificationによる起動以外でアドフリくん初期化を実施してください。<br>

```objc
- (BOOL) application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions { 
    // ...(略)...
    NSDictionary *userInfo = [launchOptions objectForKey:UIApplicationLaunchOptionsRemoteNotificationKey];
    if (userInfo == nil) {
    	[ADFmyMovieReward initializeWithAppId:APP_ID];
    }
    return YES;
}
```