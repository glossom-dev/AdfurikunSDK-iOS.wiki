---
applyTo: "**/*.md"
---

# アドネットワーク名

Androidマニュアルの最新の「アドフリくんSDKの導入要件」に記載されているアドネットワークのみを対象とします。地の文・見出し・表・更新履歴では、下表の「正」の表記を使います。公式ブランド表記ではなく、既存マニュアルで多数派の表記に揃えています。

<!-- prettier-ignore -->
| 正 | 誤 (使わない) | 備考 |
|---|---|---|
| AdMob | Admob, adMob | Google Ad Manager経由は「AdMob(GAM)」。GMAは初出で「Google Mobile Ads (GMA) SDK」 |
| AppLovin | Applovin | |
| Pangle | TikTok, Pangle(TikTok) | 現行の説明では「Pangle」のみ。バージョン表など既存の併記は触らない |
| UnityAds | Unity Ads | |
| Maio | maio | |
| Fyber | fyber | |
| Five | FIVE, FiveAd | `FiveAd...` はクラス名なので識別子として別扱い |
| InMobi | Inmobi | |
| Mintegral | | |
| AfiO | Afio, AFIO | |
| Vungle | vungle | Liftoffへの名称変更は、今回は別名として扱わない |

- 導入要件に新しいアドネットワークが追加されたら、この表にも追記する (6リポジトリすべて)。
- 「SDK」を付けるときは、名称と半角スペースで区切る (例: `Maio SDK`、`AfiO SDK`)。
- 導入要件に記載のないアドネットワーク (Nend, IronSource, AdColony, Tapjoy, MoPub など) は、このルールの対象外。新たに記載しない。過去の更新履歴などに残っている記述は、そのまま触らない。
- パッケージ名・クラス名・ファイル名・URL・設定キーに含まれる小文字表記 (`com.applovin.sdk`、`adnetwork/afio.md`、`jp.maio` など) は識別子なので変更しない。
