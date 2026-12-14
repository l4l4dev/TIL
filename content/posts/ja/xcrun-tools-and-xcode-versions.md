---
title: 'xcrun で呼べるツールを用途別に並べ、使えるようになった Xcode の版を調べた'
description: 'simctl、devicectl、xcresulttool、notarytool など、xcrun 経由で使うツールを用途別の表にした。Xcode 27.2 で実行して確かめた例と注意点に、リリースノートで追えた「どの Xcode から使えるか」を添える。版が分からなかったものは不明と書いた。'
lang: ja
translationKey: xcrun-tools-and-xcode-versions
publishDate: 2026-12-14
tags: ['Xcode', 'iOS', 'Simulator']
draft: false
---

`xcrun` は、選択中の Xcode の中からコマンドラインツールを探して実行するコマンドです。`simctl` のように PATH に置かれていないツールは、`xcrun simctl` の形で呼びます。

xcrun 経由で何ができるかを用途別の表にし、それぞれがどの Xcode から使えるかをリリースノートで調べました。例のコマンドは Xcode 27.2 で実行しています。実行せずにヘルプだけ見たものは、その節に書きました。

## 版の列は「追加」「初出」「不明」を分けて読む

リリースノートは、ツールが入った版を必ず書いているわけではありません。表の「Xcode」の列は、次の 3 つを区別しています。

- 追加: リリースノートに、その版で追加したと書かれている
- 初出: リリースノートに名前が出てくる最初の版。それより前から使えた可能性がある
- 不明: 導入の記載が見つからなかった

読んだのは、Xcode 10 から 27.3 までのリリースノートと、Xcode 9 までをまとめた旧リリースノートです。

## xcrun 自体は、ツールの場所と SDK のパスを答える

ツールを実行するほかに、ツールや SDK の場所を答えるオプションがあります。ビルドスクリプトで SDK のパスを組み立てるときに使います。

| 書き方 | 返ってきたもの |
|---|---|
| `xcrun --find swiftc` | `…/Toolchains/XcodeDefault.xctoolchain/usr/bin/swiftc` |
| `xcrun --find simctl` | `…/Contents/Developer/usr/bin/simctl` |
| `xcrun --show-sdk-path` | `…/MacOSX.platform/Developer/SDKs/MacOSX.sdk` |
| `xcrun --sdk iphoneos --show-sdk-path` | `…/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.2.sdk` |
| `xcrun --sdk iphonesimulator --show-sdk-version` | `27.2` |
| `xcrun --show-toolchain-path` | 既定のツールチェーンのパス |
| `xcrun --kill-cache` | 何も出さない。ツールを探した結果のキャッシュを捨てる |

どの Xcode から探すかは `xcode-select` の選択で決まり、環境変数 `DEVELOPER_DIR` を付けると、そのコマンドに限って変えられます。この記事の確認も、別の版の Xcode を選択したまま、次の形で 27.2 を指して行いました。

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun --find swiftc
```

`--sdk` の代わりに環境変数 `SDKROOT=iphoneos` を置いても、同じ SDK のパスが返りました。

xcrun と `DEVELOPER_DIR`、`SDKROOT` は、Xcode 5 のリリースノートが初出です。`--toolchain` と環境変数 `TOOLCHAINS` は Xcode 7.3 が初出でした。

名前を間違えたときの動きは、指定するものによって違いました。

- 存在しないツール名 (`xcrun nosuchtool`) は、`unable to find utility "nosuchtool", not a developer tool or in PATH` と出て、終了コード 72 で終わる
- 存在しない SDK 名 (`xcrun --sdk nosuchsdk --show-sdk-path`) は、エラーになって終了コード 1 で終わる
- 存在しないツールチェーン名 (`xcrun --toolchain nosuch --find swiftc`) は、エラーにならない。既定のツールチェーンの swiftc のパスが返り、終了コードは 0。`TOOLCHAINS=nosuch` でも同じだった

別のツールチェーンを入れて使うときは、`--find` が返すパスを見て、指定したものが使われているかを確かめるのがよさそうです。

## シミュレータの操作は simctl にまとまっている

UI テストの前の準備、スクリーンショットの撮影、通知や権限の確認に使います。確認用のシミュレータを 1 台作り、下の表のコマンドを実行しました。`<UDID>` は `create` が返す識別子です。起動中のシミュレータを指すなら、`booted` とも書けます。

| コマンド (`xcrun simctl` に続けて書く) | すること | Xcode |
|---|---|---|
| `list devices` | シミュレータの一覧。`-j` を付けると JSON | 不明 |
| `create <名前> <機種> <ランタイム>` | シミュレータを作り、UDID を出す | 不明 |
| `boot <UDID>` / `shutdown <UDID>` | 起動と終了 | 不明 |
| `bootstatus <UDID>` | 起動が終わるまで待つ | 不明 |
| `install <UDID> <.app>` / `uninstall <UDID> <Bundle ID>` | アプリを入れる、消す | 不明 |
| `launch <UDID> <Bundle ID>` / `terminate <UDID> <Bundle ID>` | アプリを起動する、終了する | 不明 |
| `openurl <UDID> <URL>` | URL を開く。カスタム URL スキームも渡せる | 不明 |
| `push <UDID> <Bundle ID> payload.apns` | 通知を届ける | 不明 |
| `privacy <UDID> grant photos <Bundle ID>` | 権限を確認なしで与える。`revoke` と `reset` もある | 11.4 で追加 |
| `ui <UDID> appearance dark` | ダークモードにする | 11.4 で追加 |
| `ui <UDID> content_size extra-large` | 文字サイズを変える | 不明 |
| `status_bar <UDID> override --time "9:41" --batteryLevel 100` | ステータスバーの表示を固定する。`clear` で戻す | 11.4 が初出 |
| `io <UDID> screenshot shot.png` | スクリーンショットを撮る | 8.2 で追加 |
| `io <UDID> recordVideo demo.mov` | 画面を録画する | 8.2 で追加 |
| `location <UDID> set 35.68,139.76` | 位置情報を設定する | 14 で追加 |
| `addmedia <UDID> photo.png` | 写真ライブラリに画像を入れる | 不明 |
| `keychain <UDID> add-root-cert cert.pem` | ルート証明書を信頼させる | 11.4 で追加 |
| `pbcopy <UDID>` / `pbpaste <UDID>` | Mac の標準入出力とシミュレータのクリップボードをつなぐ | 不明 |
| `get_app_container <UDID> <Bundle ID> data` | アプリのデータの置き場所のパスを出す | 8.3 が初出 |
| `spawn <UDID> launchctl list` | シミュレータの中でコマンドを実行する | 不明 |
| `clone <UDID> <新しい名前>` / `rename <UDID> <新しい名前>` | 複製と改名 | 不明 |
| `erase <UDID>` | 中身と設定を消す | 不明 |
| `delete <UDID>` | シミュレータを消す | 不明 |

Xcode 27 のリリースノートには、`simctl reboot` を追加したとあります。27.2 の `simctl help` の一覧にも出ますが、実行はしていません。

実行して分かった注意点は 5 つです。

- `erase` は、起動中のシミュレータには失敗する。`Unable to erase contents and settings in current state: Booted` と出て、終了コードは 149 だった。先に `shutdown` する
- `terminate` は、起動していないアプリに対して実行すると `found nothing to terminate` と出て、終了コード 3 を返す。スクリプトで「念のため終了しておく」ときは、この失敗を無視する必要がある
- `bootstatus` は、`simctl help` の一覧には出てこないが動く
- `recordVideo` は、Ctrl-C (SIGINT) を送ると録画を止めてファイルを書き出す。`Recording started` は標準エラーに出る
- `screenshot` は、ファイル名の拡張子から形式を決める (`Detected file type from extension: PNG`)

`shutdown` と `erase` は `all`、`delete` は `all` や `unavailable` も受け取ります。手元のシミュレータ全部が対象になるので、スクリプトに書くときは UDID を指定するほうが安全です。

## 実機は devicectl で扱い、xcdevice は非推奨になっている

実機にアプリを入れて起動するまでを、コマンドラインで行うときに使います。ここで実行したのは `list devices` だけです。ほかのサブコマンドは、27.2 のヘルプに載っていることを確かめました。

| コマンド (`xcrun devicectl` に続けて書く) | すること |
|---|---|
| `list devices` | つながっている実機の一覧 |
| `device info details` | 実機の情報 |
| `device info apps` / `device info processes` | 入っているアプリ、動いているプロセスの一覧 |
| `device install app` / `device uninstall app` | アプリを入れる、消す |
| `device process launch` | アプリを起動する。`--console` を付けると、アプリの標準出力を devicectl の標準出力に出す |
| `device copy to` / `device copy from` | ファイルを送る、取り出す |
| `device reboot` | 再起動する |
| `manage pair` / `manage unpair` | ペアリングする、解除する |

devicectl の名前がリリースノートに出るのは、Xcode 15.1 が最初です。15.0 のリリースノートには見つかりませんでした。その後の追加は、リリースノートでは次のとおりです。

- Xcode 16: 開発用ディスクイメージを管理する `manage ddis`
- Xcode 26.1: 実機の sysdiagnose を集める `device sysdiagnose`
- Xcode 27: `device reboot`。`--json-output -` で JSON を標準出力に出せるようになった

27.2 の `device process launch` のヘルプには、`--console` と `--json-output -` は一緒に使えないと書かれています。どちらも標準出力を使うためで、JSON はファイルに出すよう案内されています。

以前の `xcdevice` は、実行すると次の警告を出します。

```
WARNING: xcdevice is deprecated. Please use `devicectl list devices` instead.
```

## テストの結果は xcresulttool と xccov で読む

CI でテストの結果やカバレッジを取り出すときに使うツールです。SwiftPM の小さいパッケージを作り、`xcodebuild test -enableCodeCoverage YES -resultBundlePath res.xcresult` で作った結果を読みました。

| コマンド (`xcrun` に続けて書く) | すること | Xcode |
|---|---|---|
| `swift build` / `swift test` | SwiftPM のビルドとテスト | (調べていない) |
| `xcresulttool get test-results summary --path res.xcresult` | テスト結果の要約を JSON で出す | 16 で追加 |
| `xcresulttool get test-results tests --path res.xcresult` | テストごとの結果を JSON で出す | 16 で追加 |
| `xccov view --report res.xcresult` | カバレッジを表で出す。`--json` で JSON | 10.2 が初出 |
| `llvm-cov report -instr-profile=<profdata> <実行ファイル>` | `swift test --enable-code-coverage` の結果からカバレッジを出す | 不明 |
| `xctrace record --template 'Time Profiler' --time-limit 2s --output a.trace --launch -- /bin/sleep 1` | Instruments のテンプレートで記録する | 12 で追加 |
| `xctrace export --input a.trace --toc` | 記録の目次を XML で出す | 12 で追加 |
| `xctrace list templates` | 使えるテンプレートの一覧 | 12 で追加 |
| `swift-format lint -r Sources` | Swift のコードの書式を点検する | 16 |
| `docc convert MyKit.docc` | ドキュメントカタログを変換する | 不明 |
| `sourcekit-lsp` | エディタ向けの言語サーバー | 11.4 で追加 |

xctrace は、Xcode 12 で `instruments` コマンドの置き換えとして入りました。swift-format の「16」は、swift-format の README によります。README には、Swift 6 (Xcode 16 に同梱) 以降のツールチェーンに含まれるとあります。Xcode のリリースノートでは確かめられていません。

注意点は 3 つです。

- xcresulttool の古い書き方は、そのままでは動かない。`xcresulttool get --path res.xcresult --format json` は、次のエラーで止まった。Xcode 16.3 のリリースノートに、古い API は非推奨で、削除後は `--legacy` を付ければ使えるとある

```
Error: This command is deprecated and will be removed in a future release, --legacy flag is required to use it.
```

- `xccov view --file-list` に `.xcresult` を渡すと、`Error: unrecognized file format` で失敗した。`--report` は `.xcresult` を読める
- `docc convert MyKit.docc` は、出力先を指定しないと、カタログの中の `MyKit.docc/.docc-build/` に書き出す。別の場所に出すには `--output-path` を付ける

## 配布では、公証に notarytool を使う

この節のコマンドは、アップロードや提出を実行していません。確かめたのは 27.2 のヘルプと、`stapler validate` だけです。

| ツール | すること | Xcode |
|---|---|---|
| `altool --validate-app` / `altool --upload-app -f` | App Store Connect へ送るビルドの検証とアップロード | 11 が初出 |
| `notarytool store-credentials` | 公証サービスの認証情報をキーチェーンに保存する | 13 で追加 |
| `notarytool submit` | 公証に提出する。`--keychain-profile` で保存した認証情報を使い、`--wait` で完了を待つ | 13 で追加 |
| `notarytool info` / `wait` / `history` / `log` | 提出の状態、完了待ち、履歴、ログ | 13 で追加 |
| `stapler staple` / `stapler validate` | 公証のチケットを付ける、付いているかを確かめる | 不明 |

altool は、公証の用途では非推奨です。Apple の技術ノート TN3147 が notarytool への移行を案内していて、27.2 の `altool --help` にも公証のオプションは出てきません。同じ TN3147 に、App Store への提出には altool を引き続き使えるとあります。App Store Connect のヘルプも、ビルドをアップロードする手段に altool を挙げています。

`stapler validate` は、チケットの付いていないファイルに対して `does not have a ticket stapled to it.` と出し、終了コード 65 を返しました。

## クラッシュログのアドレスは、atos と dSYM で行番号に戻せる

クラッシュログのアドレスを関数名と行番号に戻すときや、できあがったバイナリの中身を確かめるときに使うツールです。導入の版は、どれもリリースノートでは追えませんでした。`swift-demangle` だけ、Xcode 11 のリリースノートに名前が出ています。

| コマンド (`xcrun` に続けて書く) | すること |
|---|---|
| `lldb` | デバッガ |
| `dsymutil <バイナリ> -o <名前>.dSYM` | デバッグ情報を dSYM にまとめる |
| `atos -o <dSYM の中のバイナリ> -arch arm64 -l <ロードアドレス> <アドレス>` | アドレスを関数名と行番号に戻す |
| `dwarfdump --uuid <バイナリ> <dSYM>` | バイナリと dSYM の UUID を出す |
| `swift-demangle '<シンボル>'` | Swift のシンボル名を読める形に戻す |
| `nm` / `otool -L` / `size` / `strings` | シンボル、リンクしているライブラリ、セグメントの大きさ、文字列 |
| `lipo -info` | 含まれているアーキテクチャ |
| `vtool -show-build` | 対象のプラットフォームと最小 OS |
| `install_name_tool -add_rpath` | 実行時にライブラリを探すパスを追加する |

関数が 1 つだけの `t.swift` で、アドレスを行番号に戻すところまでを試しました。

```sh
xcrun swiftc -g -emit-object t.swift -o t.o
xcrun swiftc t.o -o t2
xcrun dsymutil t2 -o t2.dSYM

xcrun nm t2 | grep boom
# 0000000100000644 t _$s1t4boomyS2iF

xcrun atos -o t2.dSYM/Contents/Resources/DWARF/t2 -arch arm64 -l 0x100000000 0x100000644
# boom(_:) (in t2) (t.swift:1)

xcrun swift-demangle '$s1t4boomyS2iF'
# t.boom(Swift.Int) -> Swift.Int
```

コンパイルを 2 回に分けているのには理由があります。`swiftc -g t.swift -o t1` と 1 回で済ませてから `dsymutil` を実行すると、`unable to open object file` という警告が出て、関数の情報が 1 件も入っていない dSYM ができました。オブジェクトファイルを残しておくと、上のとおり行番号まで戻せます。1 回で済ませたときにオブジェクトファイルがどこに作られ、いつ消えるのかは確かめていません。

ほかに、次の 2 つでエラーになりました。

- `lipo -thin` は、アーキテクチャが 1 つだけのバイナリには使えない (`must be a fat file when -thin option used`)
- `install_name_tool -add_rpath` は、自分でリンクした小さいバイナリには失敗した。ヘッダーに空きがないというエラーで、`-headerpad_max_install_names` を付けてリンクし直すよう案内される

## リソースのコンパイルも xcrun から呼べる

Xcode がビルドの途中で使っているツールを、単体で呼べます。ビルドの失敗を切り分けるときや、Xcode のプロジェクトを使わないビルドで役に立ちます。

| コマンド (`xcrun` に続けて書く) | すること | Xcode |
|---|---|---|
| `actool A.xcassets --compile out --platform iphoneos --minimum-deployment-target 17.0` | アセットカタログを `Assets.car` にする | 不明 |
| `ibtool --compile out/V.nib V.xib` | xib を nib にする | 不明 |
| `xcstringstool compile S.xcstrings --output-directory out` | String Catalog を `ja.lproj/S.strings` などにする | 16 が初出 |
| `momc M.xcdatamodeld out/M.momd` | Core Data のモデルをコンパイルする | 不明 |
| `coremlcompiler` | Core ML のモデルをコンパイルする | 不明 |
| `agvtool` | プロジェクトのバージョン番号を読み書きする | 不明 |
| `xed` | ファイルやプロジェクトを Xcode で開く | 不明 |
| `safari-web-extension-converter` | Web 拡張を Safari 用のプロジェクトにする | 16 が初出 |
| `mcpbridge` | 外部のコーディングエージェントから Xcode のツールを使うための橋渡し | 不明 |

上の 4 つは、小さい入力を作って実行し、出力ができるところまで確かめました。`coremlcompiler` から下は、使い方の表示やヘルプを見ただけです。

`momc` の出力先は、絶対パスで渡しました。`safari-web-extension-converter` の「16 が初出」は、Xcode 16 のリリースノートにある不具合の記載のことで、追加された版は分かっていません。`mcpbridge` は、Xcode のドキュメントに `xcrun mcpbridge` の設定方法が載っています。

Metal のシェーダーコンパイラは、`xcrun --find metal` では見つかるのに、実行すると次のエラーになりました。Metal のツールチェーンは、別に入れる必要があります。

```
error: error: cannot execute tool 'metal' due to missing Metal Toolchain; use: xcodebuild -downloadComponent MetalToolchain
```

## ほかに何があるかは、Xcode の中の usr/bin を見れば分かる

xcrun がツールを探す場所は、Xcode の中のディレクトリです。一覧を出すと、この記事に載せていないツールも見つかります。

```sh
ls "$(xcode-select -p)/usr/bin"
ls "$(xcrun --show-toolchain-path)/usr/bin"
xcrun simctl help
```

Xcode 27.2 では、1 つ目に 116 個、2 つ目に 117 個のファイルがありました。`git` や `make` も、`xcrun git --version` のように呼べます。

## 調べた資料

- [Xcode Release Notes](https://developer.apple.com/documentation/xcode-release-notes) (Xcode 10 から 27.3)。simctl の `keychain`・`privacy`・`ui` は [11.4](https://developer.apple.com/documentation/xcode-release-notes/xcode-11_4-release-notes)、xctrace は [12](https://developer.apple.com/documentation/xcode-release-notes/xcode-12-release-notes)、notarytool は [13](https://developer.apple.com/documentation/xcode-release-notes/xcode-13-release-notes)、devicectl は [15.1](https://developer.apple.com/documentation/xcode-release-notes/xcode-15_1-release-notes)、xcresulttool は [16.3](https://developer.apple.com/documentation/xcode-release-notes/xcode-16_3-release-notes)、`reboot` は [27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- [Xcode 9 までのリリースノート](https://developer.apple.com/library/archive/releasenotes/DeveloperTools/RN-Xcode/Chapters/Introduction.html)
- [TN3147: Migrating to the latest notarization tool](https://developer.apple.com/documentation/technotes/tn3147-migrating-to-the-latest-notarization-tool)
- [Upload builds](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds) (App Store Connect ヘルプ)
- [Giving external agents access to Xcode](https://developer.apple.com/documentation/xcode/giving-agentic-coding-tools-access-to-xcode)
- [swift-format の README](https://github.com/swiftlang/swift-format)

確かめた環境: Xcode 27.2 (27B52)、macOS 27.3。
