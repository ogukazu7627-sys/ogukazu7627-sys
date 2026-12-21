# 雄倉和輝（Kazuki Ogura）

世田谷区が公開している資料を、区民が自分で確かめられる形にするサイトを作っています。
区の資料はPDFで何百ページにもなり、「区はどの会社といくらで契約しているのか」「この議員は政務活動費を何に使ったのか」を知りたくても、探すだけで一苦労です。そこで、PDFから数字を読み取ってデータにし、原本と照らし合わせて合計が合うことを確かめたうえで、分野・人・年度から探せるようにしています。

## 作ったもの

| サイト | 内容 | コード |
|---|---|---|
| [せたがや 政務活動費まる見え](https://seimu.civictech-setagaya.org/) | 区議会の政務活動費（令和5〜7年度）を、収支報告書・会計帳簿から1件ずつ確かめられる | [setagaya-seimu](https://github.com/ogukazu7627-sys/setagaya-seimu) |
| [せたがや 契約まる見え](https://keiyaku.civictech-setagaya.org/) | 区の契約約7,000件（令和5〜8年度）を、分野・会社・年度から探せる。区の資料の利用は区に確認ずみ | [setagaya-keiyaku](https://github.com/ogukazu7627-sys/setagaya-keiyaku) |
| [せたがや 予算・決算まる見え](https://yosan.civictech-setagaya.org/) | 年度はじめの計画（予算）と実際（決算）を、事業1件ずつくらべられる | [setagaya-yosan](https://github.com/ogukazu7627-sys/setagaya-yosan) |
| [せたがや しせつ図鑑](https://shisetsu.civictech-setagaya.org/) | 指定管理施設の事業報告を、施設ごとに読める | [setagaya-shisetsu](https://github.com/ogukazu7627-sys/setagaya-shisetsu) |
| [みらい議会＠世田谷区](https://civictech-setagaya.org/) | 区議会の議案・報告事項・請願陳情を分かりやすく紹介する（オープンソースの「みらい議会」をもとにした非公式版） | [setagaya-mirai-gikai](https://github.com/ogukazu7627-sys/setagaya-mirai-gikai) |

## 作るときに大事にしていること

- **数字は原本で確かめる。** PDFから読み取った値は、ページごとの合計や区のCSVと突き合わせ、合わないものは公開しません。
- **分からないことは、分からないと書く。** 原本に無い説明は推測で埋めず、問い合わせ先や情報公開の窓口を案内します。
- **良し悪しを決めつけない。** 金額の多い少ないや契約の相手を、評価として見せないようにしています。
- **AIと一緒に作っています。** コードの多くは Claude（Anthropic のAI）と書きました。何を作るか、どう確かめるか、どこまで載せるかは自分で決めています。

## 使っているもの

JavaScript（ブラウザだけで動く静的サイト）、Python（PDFの読み取り・検算）、TypeScript / Next.js（みらい議会）、Vercel、GitHub
