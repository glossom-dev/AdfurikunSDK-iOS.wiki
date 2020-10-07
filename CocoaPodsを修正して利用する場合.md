# 1. 概要

カスタム連携で導入できるFAN, AdMob, MoPubの場合、開発環境によってはpodspecに書いてあるバージョンではビルドが出来ないケースがあります。その時にはアドフリくんSDKでサポートする[バージョン範囲内](アドネットワークとサポートする広告情報)ならどのバージョンを入れても動作には問題ありません。

# 2. 手順

### a. PodspecをD/Lする

[Link](https://github.com/glossom-dev/AdfurikunSDK-iOS/blob/master/AdfurikunSDK-iOS.podspec)からPodspecファイルをD/Lします。

### b. Podspecを修正する

ビルドが出来ないアドネットワークSDKのバージョン情報を修正します。

```
  s.subspec 'AdMob' do |admob|
    admob.dependency 'AdfurikunSDK-iOS/Core'
    admob.dependency 'Google-Mobile-Ads-SDK', '7.64.0'  ★　ここ
    admob.source_files = '**/adnetworks/AdMob/*.{h,m}'
    admob.resource = '**/adnetworks/AdMob/*.txt'
  end
```

インストールするバージョン情報は開発環境によって違いますので、各アドネットワークのドキュメントを参考してください。

また、カスタム連携以外のアドネットワークSDKのバージョンに対しては変更することで正常動画できない可能性がありますので、変更しないでください。

### c. Podfileを変更する

修正したPodspecファイルをXcode Project Folderにコピーしておきます。

その後、Podfileの中身を修正することで、修正したPodspecファイルをベースで各SDKをインストールすっることが出来ます。

```
  pod 'AdfurikunSDK-iOS', :podspec => './AdfurikunSDK-iOS.podspec'　★ Pathは環境に合わせる
```
