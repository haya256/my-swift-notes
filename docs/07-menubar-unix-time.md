---
title: メニューバーにUNIX時間を16進数で表示する
nav_order: 7
summary: SwiftUIのメニューバー時計をファイル1つ(swiftコマンド)とパッケージで作り、UNIX時間・16進数で表示する。@mainなしで動かす方法、FFFFFFFFになる日、よくあるエラー
keywords: [UNIX時間, UNIXタイム, unixtime, エポック秒, timeIntervalSince1970, 16進数, radix, uppercase, String, Int, Double, 型変換, カンマ, formatted, FFFFFFFF, 7FFFFFFF, 2038年問題, 2106年, Int.max, 64ビット, "@main", main(), parse-as-library, Xfrontend, swift コマンド, main.swift, MenuBarExtra, 時計, has no member, Stale file, .build, Command Line Tools, ターミナル]
checked: 2026-12-03
verified: 一部実機
thirdparty: []
source:
  - 実機で確認(macOS 27.2.1、Xcode 27.2 付属の Apple Swift 6.4.2)
  - https://developer.apple.com/documentation/foundation/date/timeintervalsince1970
---

# メニューバーにUNIX時間を16進数で表示する

## 要点

- [04-menubar-clock.md](04-menubar-clock.md) の SwiftUI の時計を、**ターミナルだけ**で作る。ファイル1つなら `swift clock.swift` で動く。そのときは `@main` を消して、最後の行に `Clock.main()` と書く
- ターミナルから動かすなら `Ctrl + C` で終われるので、終了ボタン(AppKit の `NSApplication`)はいらない。**SwiftUI だけで書ける**
- UNIX 時間は `Int(now.timeIntervalSince1970)`。16進数にするには `String(数, radix: 16, uppercase: true)`。表示は今 `6B11…` の8けたで、**2106年2月7日 15:28:15(日本時間)**に `FFFFFFFF` になる

## 1. ファイル1つで作る

`clock.swift` を作り、次のように書く。

```swift
import SwiftUI
import Combine

struct Clock: App {
    @State private var now = Date()
    let timer = Timer.publish(every: 1, on: .main, in: .common).autoconnect()

    var body: some Scene {
        MenuBarExtra {
            Text("Ctrl + C で終了")
        } label: {
            Text(now, format: .dateTime.hour().minute().second())
                .onReceive(timer) { now = $0 }
        }
    }
}

Clock.main()
```

```bash
swift clock.swift
```

止めるときは、ターミナルで `Ctrl + C` を押す。

### 04 と違うところ

| ところ | 04 | この記事 |
|---|---|---|
| `@main` | あり | なし。かわりに最後の行で `Clock.main()` |
| メニューの中 | 「終了」ボタン(`NSApplication`、AppKit) | `Text("Ctrl + C で終了")`。ただの文字 |
| `.onReceive` | `{ date in now = date }` | `{ now = $0 }`。`$0` は「1つめの引数」の省略形で、意味は同じ |

### なぜ `@main` を消すのか

`@main` を付けたまま `swift clock.swift` で実行すると、次のエラーになった。

```
error: 'main' attribute cannot be used in a module that contains top-level code
```

ファイルが1つだと、Swift は「上から順に実行するスクリプト」として読む([01-hello-world.md](01-hello-world.md) の方法1)。`@main`(「ここから始める」の目印)と食い違うのでエラーになる。

`swiftc` なら `-parse-as-library` を付ければよい([05-menubar-xcode.md](05-menubar-xcode.md) のメモ)。しかし、**`swift` コマンドには直接渡せなかった**。

```
error: option '-parse-as-library' is not supported by 'swift'; did you mean to use 'swiftc'?
```

逃げ道は2つあり、どちらも起動を確かめた。

| やり方 | 実行のしかた |
|---|---|
| **A(おすすめ)**:`@main` を消して、最後の行に `Clock.main()` | `swift clock.swift` |
| B:`@main` はそのまま | `swift -Xfrontend -parse-as-library clock.swift` |

`Clock.main()` は、`@main` が裏でやっていること(アプリを始める)を、自分で1行書いて呼んでいるだけ。上から順に実行されて、最後の行でアプリが始まる。Swift 6 のモードでもビルドできた。

## 2. パッケージにする

手順は [02-menubar-hello-world.md](02-menubar-hello-world.md) の手順1〜2と同じ。

```bash
mkdir MenuBarClock
cd MenuBarClock
swift package init --type executable
rm -rf Tests
```

`Package.swift`:

```swift
// swift-tools-version: 6.4

import PackageDescription

let package = Package(
    name: "MenuBarClock",
    platforms: [.macOS(.v14)],
    targets: [
        .executableTarget(name: "MenuBarClock"),
    ]
)
```

コードの置き方は2通りあり、どちらも `swift build` が通り、`swift run` で起動した。

| やり方 | ファイル名 | コード |
|---|---|---|
| **A(おすすめ)** | `Sources/MenuBarClock/MenuBarClock.swift` のまま | `@main` を `struct Clock: App` の上に**戻し**、最後の `Clock.main()` を**消す** |
| B | `Sources/MenuBarClock/main.swift` に名前を変える | ファイル1つ版を**そのまま**入れる |

- A は、02・04・05 と同じ形。パッケージや Xcode では `@main` を使うのがふつう
- B が動くのは、パッケージの中では `main.swift` という名前のファイルだけが「上から順に実行するファイル」として扱われるため(しくみは一般的な知識。ビルドが通ることは確かめた)

## 3. UNIX 時間で表示する

**UNIX 時間**は、1970年1月1日 0時0分0秒(UTC)から何秒たったか、という数。`label:` の中の `Text` だけを変える。

```swift
Text(String(Int(now.timeIntervalSince1970)))
```

内側から順に読む。

| 書いてあること | 型 | 例 |
|---|---|---|
| `now.timeIntervalSince1970` | `Double`(小数) | `1796254576.2595968` |
| `Int(...)` | `Int`(整数) | `1796254576` |
| `String(...)` | `String`(文字) | `"1796254576"` |

- ターミナルの `date +%s` と同じ値になった
- 右上に10けたの数が出て、1秒ごとに1つずつ増えた
- タイマー(1秒ごと)と `@State` のしくみは、04 のまま

### カンマが入る落とし穴

数を「見やすい形」にする道具を使うと、3けたごとにカンマが入る。

```
Int(now.timeIntervalSince1970).formatted()  → 1,796,254,576
```

`Text(数, format: .number)` も同じようにカンマが入るはず(未確認)。生の UNIX 時間にしたいなら、**先に `String(...)` で文字にしてから `Text` に渡す**。

## 4. 16進数で表示する

`String(...)` の `radix:` で、何進数の文字にするかを決められる。

```swift
Text(String(Int(now.timeIntervalSince1970), radix: 16, uppercase: true))
```

| 書き方 | 結果 |
|---|---|
| `String(1796276616)` | `1796276616` |
| `String(1796276616, radix: 16)` | `6b110188` |
| `String(1796276616, radix: 16, uppercase: true)` | `6B110188` |

- ターミナルの `printf '%x\n' $(date +%s)` と同じ値になった
- 右上に `6B110328` のような8けたが出て、1秒ごとに増えた。16進数なので、9 の次は A
- `radix:` は 2〜36 を指定できるはず(未確認)。`radix: 2` なら2進数

### `FFFFFFFF` になるのはいつ

`date -r` で計算した。

| 16進数 | 10進数 | 日本時間 | 意味 |
|---|---|---|---|
| `7FFFFFFF` | 2147483647 | 2038年1月19日 12:14:07 | 「符号付き32ビット」の整数で表せる最後の秒。古いシステムで時刻があふれる(**2038年問題**) |
| `FFFFFFFF` | 4294967295 | 2106年2月7日 15:28:15 | 「符号なし32ビット」の整数で表せる最後の秒 |

```bash
TZ=Asia/Tokyo date -r 4294967295
```

- 「符号付き」は、マイナスの数も入れられる整数。そのぶん、プラスの側は半分(`7FFFFFFF`)まで
- この時計は大丈夫。`FFFFFFFF` の1秒後は `100000000`(9けた)になるだけで、`0` に戻ったりはしない(Swift で確かめた)
- Swift の `Int` は、この Mac では64ビット。最大は `Int.max` = `9223372036854775807`(16進数で `7FFFFFFFFFFFFFFF`)で、UNIX 時間がここに届くのは約2900億年後(計算は一般的な知識)

## よくあるつまずき

### `has no member`

```
error: value of type 'Date' has no member 'timeIntervalSinde1970'
```

「`Date` には、そんな名前はない」という意味。**まず、つづりを疑う**(この例は `Since` を `Sinde` と打っていた)。

### かっこの位置

```swift
// まちがい:radix: が Text に渡っている
Text(String(Int(now.timeIntervalSince1970)), radix: 16, uppercase: true)

// 正しい:radix: は String に渡す
Text(String(Int(now.timeIntervalSince1970), radix: 16, uppercase: true))
```

かっこが重なったら、`)` を1つずつ数えて、どの `(` と組かを確かめる。Xcode なら、かっこの上にカーソルを置くと、組になるかっこが光る。

### 型の違い

`Double`(小数)、`Int`(整数)、`String`(文字)は別の型。`Text` は `Double` をそのまま受け取れないので、`Int(...)` や `String(...)` で変換してから渡す。

### `warning: Stale file ... is located outside of the allowed root paths`

パッケージのフォルダを**移動したあと**に `swift run` すると、この warning がたくさん出た。エラーではなく、ビルドはできる。

- `.build`(作業場)の中に、前の場所の記録が残っているため
- 気になるなら、パッケージのフォルダで `rm -rf .build` を実行する。次の `swift run` で作り直される(warning が消えることは未確認)

## メモ

- 実機で確かめたこと
  - ファイル1つ版:`swift clock.swift`(A)と `swift -Xfrontend -parse-as-library clock.swift`(B)で起動し、動き続けた。**右上に `23:25:30` 形式の時刻が出たかは、目で見ていない**
  - パッケージ版:A・B どちらも `swift build` が通り、`swift run` で起動した
  - UNIX 時間・16進数:右上に表示されて、1秒ごとに増えた
- **未確認**:`.app` にしないで動かしたときに Dock にアイコンが出るか
- **Xcode.app なしの環境**:この Mac で、Command Line Tools だけを使う設定(`DEVELOPER_DIR=/Library/Developer/CommandLineTools`)にして試すと、ファイル1つ版は起動した。しかし、パッケージ版は `Package.swift` を読むところで失敗した(`Could not initialize build system`、`Invalid manifest`)。原因は分かっていない。この Mac の Command Line Tools の入り方の問題かもしれない
- `.app` にするなら、[02-menubar-hello-world.md](02-menubar-hello-world.md) の `make-app.sh` が使える(`EXE_NAME` と `APP_NAME` を変える)。ただし、`.app` から起動すると `Ctrl + C` で止められない。終了ボタンを付けるか、ふつうのアプリにメニューバーの機能を足す形にする([06-appkit.md](06-appkit.md))
