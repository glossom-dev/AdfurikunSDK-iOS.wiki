# SDKアップデート

### 対象ファイル

- **`ADFMovieReward.xcframework`**
- **`adnetworks/`** フォルダ内の各アドネットワークの**SDK**と**アダプタファイル**<sup>*1</sup>

<span style="font-size:14px">*1 各アドネットワークのフォルダにある600X.h, 600X.mファイル</span>

### アップデート方法

1. `ADFMovieReward.xcframework`を既存のものと入れ替えます。もし既存のファイルが`ADFMovieReward.framework`の場合にはファイルを削除して新しいファイルをProjectに追加してください。
2. [[更新履歴]]の **[アドネットワーク]** の内容を確認します。
3. 記載されてるアドネットワーク名のフォルダを丸ごと既存のフォルダと入れ替えます。
	- SDKのバージョンによって更新が必要なアドネットワークは異なります。
	- どのアドネットワークを更新すれば良いか判断に迷われる方は、`adnetworks/`フォルダ内の全アドネットワークを毎回更新されることを推奨いたします。

### サンプル

```
[アドネットワーク]
・Maio SDKをアップデート(1.2.18)
・アドネットワークアダプタの更新（UnityAds, Maio, Five）
```

上記のような変更履歴の場合、以下のファイルとフォルダを更新してください。

- `ADFMovieReward.xcframework`
- `adnetworks/UnityAds`
- `adnetworks/Maio`
- `adnetworks/Five`
