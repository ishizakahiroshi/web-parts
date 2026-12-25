---
schemaVersion: 1
color: "#3f8f7a"
initials: "wp"
cat:
  ja: "Web サイトの部品 / npm"
  en: "Web Parts / npm"
tagline:
  ja: "見た人を追跡しない共有ボタン。"
  en: "Share buttons that don't track your visitors."
short:
  ja: "自分のサイトに置く小さな部品。最初の 1 つは、押すまで何も送らない共有ボタンです。"
  en: "Small parts for your own web site. The first is a set of share buttons that send nothing until someone taps them."
tech: ["TypeScript", "React", "Web Share API"]
store: null
live: null
guide: null
featured: false
features:
  - icon: "◇"
    title: { ja: "押すまで何も送らない", en: "Sends nothing until tapped" }
    desc:  { ja: "部品そのものは通信をしない。計測も広告も入れない。", en: "The part itself makes no network calls. No analytics, no ads." }
  - icon: "▤"
    title: { ja: "共有・LINE・メール・経路", en: "Share, LINE, mail, route" }
    desc:  { ja: "共有メニューの無いブラウザでは、URL のコピーに切り替わる。経路のボタンが地図へ渡すのは目的地だけ。", en: "Where the browser has no share menu, it copies the URL instead. The route button passes only the destination to the map." }
  - icon: "▦"
    title: { ja: "React でも素の JavaScript でも", en: "React or plain JavaScript" }
    desc:  { ja: "文言と見た目は自分のサイトに合わせて付ける。ビルドの仕組みが無いサイトでも使える。", en: "You supply the wording and the styling. It also works on sites without a build step." }
---
## ja

自分の Web サイトに置く、小さな部品の置き場です。今あるのは、ページを人に送るボタンの部品 [share-parts](https://github.com/ishizakahiroshi/web-parts/tree/main/packages/share-parts#readme) の 1 つです。

ページの題名と URL、ボタンの文言を渡すと、「共有」「LINE で送る」「メールで送る」「経路」のうち、選んだボタンが並びます。見た人が押すまで、どこにも何も送りません。

```sh
npm install @ishizakahiroshi/share-parts
```

- サイトの HTML を直せる人向けの部品です。貼るだけの完成品ではありません
- 色と形は付いていません。自分のサイトの CSS で付けます
- X や Facebook などへ投稿するボタンはありません

## en

A home for small parts you put on your own web site. There is one part so far: [share-parts](https://github.com/ishizakahiroshi/web-parts/tree/main/packages/share-parts#readme), buttons for sending a page to someone.

Pass in the page title, the URL and the button labels, and you get the buttons you chose from share, LINE, mail and route. Nothing is sent anywhere until a visitor taps one.

```sh
npm install @ishizakahiroshi/share-parts
```

- It is for people who can edit their site's HTML, not a paste-in widget
- It comes without colours or shapes; you style it with your own CSS
- There are no buttons for posting to X, Facebook and the like
- The package documentation is in Japanese
