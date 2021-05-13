# KPI集計について

動画Rewardに対して、アプリケーションのアクションをEventとして送信して、KPI分析のデータとして活用することができます。下記の機能についての詳細内容はお問い合わせください。

## Method説明
```objc
-(void)showAdPlayButton;
```

広告を再生するとき、ユーザの方でボタンなどをタッチにより再生開始になる場合、そのUI Componentが画面に表示された情報を送信します。

ボタンが画面領域で表示されたとき呼び出してください。例えば、UIButtonがUIScrollViewに配置されている場合、スクロールして実際に画面に表示されるタイミングで呼び出してください。

---
```objc
-(void)clickAdPlayButton;
```

ユーザがボタンなどをタッチして広告再生開始になったときの情報を送信します。

ユーザがボタンをタッチしてADFmyMovieReward.play()関数を呼び出す前に当関数を呼び出してください。

---
```objc
-(BOOL)rewardCompleted:(BOOL)result;
```

パラメータ | 説明
:--- | :---
`result` | Reward処理に成功したかどうか

広告再生後、成果報酬としてReward処理がアプリケーションで完了した場合、この関数を呼び出すことでアドフリくんのイベントとして送信することができます。

イベント送信に成功した場合trueを返します。

ユーザへの報酬付与が完了されるタイミングで呼び出すことで、例えば、サーバへのRequestにより報酬が付与される場合には成功Responseをもらったタイミングで呼ばだしてください。


---
```objc
-(BOOL)notReadyAlert;
```

アプリケーションが広告を再生しようとする際、広告の準備が間に合わなかった時にアドフリくんのイベントとして送信することができます。

イベント送信に成功した場合trueを返します。

## Sample Code

```Swift
    @IBAction func loadTouched(_ sender: Any) {
        if let movieReward = movieReward {
            movieReward.load()
        }
    }

    @IBAction func playTouched(_ sender: Any) {
        guard let movieReward = movieReward else {
            return
        }
        
        if movieReward.isPrepared() == false {
            movieReward.notReadyAlert()　★
            return
        }
        
        movieReward.clickAdPlayButton()　★
        movieReward.play(withPresenting: self)
    }

    func setAppId(appId: String) {
        ADFmyMovieReward.initialize(withAppID: appId)
        movieReward = ADFmyMovieReward.getInstance(appId, delegate: self)
        movieReward?.showAdPlayButton()　★
        self.appId = appId
        navigationItem.title = appId
    }
    
    func adsDidHide(_ appID: String!) {
        movieReward?.rewardCompleted(true)　★
    }
```