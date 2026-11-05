# SDKの更新方法

## Swift Package Managerを使う場合

Swift Package Managerで導入している場合は、Xcode上でPackageのバージョンを更新することで、アドフリくんSDKと連携するアドネットワークSDKを更新できます。

アドフリくんSDKのPackage (`Adfurikun-SPM-Core`) と各アドネットワークのPackageは、アドフリくんSDKのリリースごとにまとめて新しいバージョンが公開されます。一部のPackageだけを更新せず、Coreと利用しているすべてのアドネットワークのPackageを、まとめて同じリリースのバージョンに更新してください。

### 最新バージョンに更新する

**Dependency Rule** に **[Up to Next Major Version]** を指定している場合は、次の手順で指定範囲内の最新バージョンに更新できます。

1. Xcodeでプロジェクトを開きます。
2. メニューの **File > Packages > Update to Latest Package Versions** を選択します。
3. 更新が完了したら、プロジェクト設定画面の **Package Dependencies** タブで、各Packageのバージョンが更新されていることを確認します。

### バージョンを指定して更新する

特定のバージョンに更新する場合や、メジャーバージョンを更新する場合は、各Packageの **Dependency Rule** を変更します。

1. Xcodeでプロジェクトファイル（`.xcodeproj`）を選択します。
2. プロジェクト設定画面の **Package Dependencies** タブを開きます。
3. 一覧から `Adfurikun-SPM-Core` を選択し、**Dependency Rule** で更新後のバージョンを指定します。
4. 利用しているすべてのアドネットワークのPackageについて、手順3と同様に更新後のバージョンを指定します。

※ Coreの **Dependency Rule** に **[Exact Version]** を指定し、アドネットワークのPackageに **[Up to Next Major Version]** を指定している場合は、Coreだけ更新後のバージョンを指定すれば十分です。アドネットワークのPackageは、Coreのバージョンに合わせて更新されます (手順4は不要です)。

※ 各Packageのリポジトリについては、[SDKの導入方法 (Swift Package Managerを使う場合)](アドフリくんSDKの導入#swift-package-managerを使う場合)を参照してください。

## 手動導入の場合

### 対象ファイル

- **`ADFMovieReward.xcframework`**
- **`adnetworks/`** フォルダ内の各アドネットワークの**SDK**と**アダプタファイル**<sup>*1</sup>

<span style="font-size:14px">*1 各アドネットワークのフォルダにある60XX.h, 60XX.mファイル</span>

### アップデート方法

1. `ADFMovieReward.xcframework`を既存のものと入れ替えます。もし既存のファイルが`ADFMovieReward.framework`の場合にはファイルを削除して新しいファイルをProjectに追加してください。
2. [[更新履歴]]の **[アドネットワーク]** の内容を確認します。
3. 記載されてるアドネットワーク名のフォルダを丸ごと既存のフォルダと入れ替えます。
	- SDKのバージョンによって更新が必要なアドネットワークは異なります。
	- どのアドネットワークを更新すれば良いか判断に迷われる方は、`adnetworks/`フォルダ内の全アドネットワークを毎回更新されることを推奨いたします。

### サンプル

```
[アドネットワーク]
・AppLovin SDKをアップデート（11.10.1）<br>
・Five SDKをアップデート（20230609）<br>
・Fyber SDKをアップデート（8.2.2）<br>
```

上記のような変更履歴の場合、以下のファイルとフォルダを更新してください。

- `ADFMovieReward.xcframework`
- `adnetworks/AppLovin`
- `adnetworks/Five`
- `adnetworks/Fyber`

## 更新した後ビルドエラーが発生する時の対応

アドフリくんSDKを更新すると次のような原因でビルドエラーが発生する可能性があります。それぞれ対応を試してみて、それでも解決できなければお問い合わせください。

### SDKが複数導入されている場合

Swift Package Managerを使う場合もそうですが、特に手動導入の場合古いSDKが残ったまま更新されるケースがあります。その時にはDuplicated Error・定数の制限が被るなどのビルドエラーが発生しますので、**古いSDKを検索して削除**して再度ビルドを実施してください。

### 古いビルド情報が残っている場合

古いSDKが含まれてなくても、Xcodeの古いビルド情報が残っていると導入が正常に行われてもビルドエラーが発生することがあります。**Clean Build FolderとDerived Data削除**をやってから再度ビルドを実施してください。
