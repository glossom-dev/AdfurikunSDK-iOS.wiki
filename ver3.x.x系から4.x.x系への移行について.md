# ver3.x.x系から4.x.x系への移行について
ver3.x.x系から4.x.x系への移行に際して、一部のAPIが変更または廃止されました。<br>
以下の内容を確認し、必要に応じてコードの修正を行ってください。

## 動画リワード広告 / インタースティシャル広告

### `ADFmyMovieRewardDelegate`

### 廃止API
- `- (void)AdsDidHide:(NSString *)appID;`

### 代替API
- `- (void)AdsDidHide:(NSString *)appID isRewarded:(bool)rewarded;`
  - 報酬付与の有無を示す`isRewarded`パラメータが追加されました。
  - 詳細は[[リワード広告クラスの説明]]をご参照ください。

## 広告共通設定クラス

### 廃止クラス
- `ADFMovieOptions`

### 代替クラス
- `AdfurikunSdk`
  - `ADFMovieOptions`クラスの機能が`AdfurikunSdk`クラスに統合されました。
  - 詳細は[[広告共通設定クラスの説明]]をご参照ください。
