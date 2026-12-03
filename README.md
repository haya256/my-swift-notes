# my-swift-notes(自分用Swiftメモ)

> これは個人が作成した非公式のメモです。Apple とは関係ありません。正確な情報は公式サポートを確認してください。

プログラミング言語 Swift について、調べたこと・試したことを自分用にまとめた知識ベースです。
人間が読んでもいいし、AIに読ませて質問に答えてもらう使い方を想定しています。

**サイトで読む:** https://haya256.github.io/my-swift-notes/ (GitHub Pages)

### カバー範囲

- Swift の言語機能(文法・型・並行処理など)と標準ライブラリ
- Swift Package Manager などの公式ツールと、Xcode での開発の進め方
- Swift と一緒によく使う**サードパーティのライブラリ・ツール・サービス**(以下「外部サービス」)
- 外部サービスは**Swiftの公式機能ではありません**。外部サービスを扱う記事には、冒頭にその旨の注意書きがあります
- 外部サービスは紹介するだけで、推奨や保証はしません。使うかどうかは、各サービスのライセンスや規約などを確認したうえで判断してください
- 記事のコードは、記事の「確認日」時点の Swift で書いています。Swift のバージョンによって動きが変わることがあります

## 使い方(人間向け)

<!-- kb:ask:start -->

ウェブのページを読める AI チャットに、サイトの URL と質問を渡すだけで、記事をもとに答えてもらえます。

> 次のページをもとに教えて。Swift の async/await はどう使うの？  
> https://haya256.github.io/my-swift-notes/

- リンクを貼ったときに出るページ名だけでは、AI には伝わりません。**URL(https:// で始まる文字)を必ず書きます**
- AI が記事を読みちがえることもあります。大事なことは、答えに出てきた記事を開いて確かめてください

### もっとくわしく調べたいとき(Claude Code)

Claude Code を使うと、AI がすべての記事を検索して答えます。

**1. 最初に1回だけ:リポジトリをクローンする**

```
git clone https://github.com/haya256/my-swift-notes.git
```

**2. 質問するとき:フォルダに入って Claude Code を起動し、質問する**

```
cd my-swift-notes
claude
```

> Swift の async/await はどう使うの？

- リポジトリの `CLAUDE.md` が読まれるので、「お願い」の文を書かなくても、README の「AIへの指示」に従って答えます
- 記事は増えたり直ったりします。ときどき `git pull` で最新にしてください

<!-- kb:ask:end -->

---

## AIへの指示

<!-- kb:ai:start -->

このリポジトリを参照して質問に答えるときは、以下の手順とルールに従ってください。

### 手順

1. 下の「目次」を見て、質問に関係しそうな記事を選ぶ
2. 目次で見つからなければ `docs/` を `grep` でキーワード検索する(各記事の冒頭に `keywords` があります)
3. 該当する記事を読んで回答する

### 回答のルール

- **このリポジトリに書いてあることを優先**して答える。一般知識で補った部分は「マニュアル外の補足」と明記する
- 回答の最後に、**参照した記事のファイル名**を示す
- 回答の最後に、非公式の個人メモであり、正確な情報は公式サポートで確認するよう一言添える
- 各記事の `checked`(確認日)が古い場合、Swiftの仕様が変わっている可能性があることを一言添える
- 記事の `verified` が「ネットのみ」の場合は、実機では未確認の情報であることを一言添える
- 記事の `thirdparty` にサービス名がある場合、そのサービスについて答えるときは、**Swiftの公式機能ではない外部サービスであること**を必ず伝える。公式機能と誤解される言い方をしない
- マニュアルに書いていない内容は、無理に答えず「マニュアルには記載がない」と伝える
- 日本語で答える。Swiftの画面上の名前は「」で囲む

<!-- kb:ai:end -->

### 目次

<!-- toc:start -->

| ファイル | 内容 |
|---|---|
| `docs/01-hello-world.md` | macOSでSwiftをインストールしてHello Worldを表示する3つの方法(スクリプト実行・swiftc・Swift Package) |
| `docs/02-menubar-hello-world.md` | SwiftUIのMenuBarExtraで、画面右上のメニューバーにHello World!を表示する小さなアプリを作り、コマンドラインだけで.appにする |
| `docs/03-app-bundle-and-codesign.md` | .appの正体(決まった形のフォルダ)、macOSが起動するまでの流れ、コード署名(アドホック署名と正式な署名・公証)のしくみ |
| `docs/04-menubar-clock.md` | 02のメニューバーアプリを、1秒ごとに進む時刻表示に変える。label:の書き方、.dateTimeの意味、@StateとTimerで表示を更新するしくみを、3段階の編集で学ぶ |
| `docs/05-menubar-xcode.md` | 02のメニューバーアプリをXcodeのプロジェクトで作る。Info.plistやシェルスクリプトを書かずに、LSUIElementの設定・実行・.appの取り出しまで |
| `docs/06-appkit.md` | AppKitはMacのアプリの画面を作る昔からの道具。SwiftUIとの違い(手順を書く/できあがりを書く)、NSで始まる名前、04の時計をAppKitで書き直して比べる |
| `docs/07-menubar-unix-time.md` | SwiftUIのメニューバー時計をファイル1つ(swiftコマンド)とパッケージで作り、UNIX時間・16進数で表示する。@mainなしで動かす方法、FFFFFFFFになる日、よくあるエラー |

<!-- toc:end -->

## 記事の管理(メンテナンス用)

<!-- kb:manage:start -->

記事の追加や確認には、プロジェクトルートの `notes.py` を使います。Python 3 だけで動きます(追加のインストールは不要)。

| コマンド | やること |
|---|---|
| `python3 notes.py status` | 記事の一覧を、`verified` と `checked` 付きで表示する(`--todo` で未確認の記事だけ、`--thirdparty` で外部サービスの記事だけ) |
| `python3 notes.py check` | 記事の書き方、自動で作る部分、共通の部分が手で直されていないかを検査する |
| `python3 notes.py sync` | README の決まった部分・目次、`index.md` の記事一覧と「AIに質問する使い方」、`_config.yml` を作り直す |
| `python3 notes.py new SLUG タイトル [説明]` | テンプレートから新しい記事を作り、目次にも追加する |
| `python3 notes.py verify ファイル 値` | 記事の `verified` を変えて、`checked` を今日の日付にする |
| `python3 notes.py update` | テンプレートから共通の部分(`notes.py` など)の最新版を取りこむ |

**このリポジトリのしくみ、記事の書き方のルール、作業のルール(人間・AIとも)は [KB_GUIDE.md](KB_GUIDE.md) にあります。** 記事を書く・直す前に読んでください。

<!-- kb:manage:end -->

## ライセンス

記事の文章は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) で公開しています(著作権者:haya256)。
