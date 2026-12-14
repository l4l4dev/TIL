---
title: 'What xcrun can run, by purpose, and which Xcode each tool is available from'
description: 'I made tables of the tools used through xcrun, such as simctl, devicectl, xcresulttool and notarytool, grouped by purpose. They hold examples and caveats I confirmed by running them on Xcode 27.2, plus the Xcode version each tool is available from, as far as the release notes show. Where I could not find the version, I wrote unknown.'
lang: en
translationKey: xcrun-tools-and-xcode-versions
publishDate: 2026-12-14
tags: ['Xcode', 'iOS', 'Simulator']
draft: false
---

`xcrun` is a command that finds a command-line tool inside the selected Xcode and runs it. Tools that are not on the PATH, such as `simctl`, are called in the form `xcrun simctl`.

I made tables of what you can do through xcrun, grouped by purpose, and checked the release notes for the Xcode version each tool is available from. I ran the example commands on Xcode 27.2. For the ones where I only read the help without running them, I say so in that section.

## Read the version column as "added", "first mentioned" or "unknown"

The release notes do not always say which version a tool arrived in. The "Xcode" column in the tables separates three cases.

- Added: the release notes say it was added in that version
- First mentioned: the first version whose release notes mention the name. It may have been available earlier
- Unknown: I found no note about when it was introduced

I read the release notes from Xcode 10 to 27.3, and the older release notes that cover up to Xcode 9.

## xcrun itself answers where a tool is and what the SDK path is

Besides running tools, it has options that tell you where tools and SDKs are. I use them when a build script has to assemble an SDK path.

| Usage | What came back |
|---|---|
| `xcrun --find swiftc` | `…/Toolchains/XcodeDefault.xctoolchain/usr/bin/swiftc` |
| `xcrun --find simctl` | `…/Contents/Developer/usr/bin/simctl` |
| `xcrun --show-sdk-path` | `…/MacOSX.platform/Developer/SDKs/MacOSX.sdk` |
| `xcrun --sdk iphoneos --show-sdk-path` | `…/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.2.sdk` |
| `xcrun --sdk iphonesimulator --show-sdk-version` | `27.2` |
| `xcrun --show-toolchain-path` | The path of the default toolchain |
| `xcrun --kill-cache` | Prints nothing. Discards the cache of tool lookup results |

Which Xcode it searches is decided by the `xcode-select` selection. Setting the environment variable `DEVELOPER_DIR` changes it for that one command only. For this post, I kept a different version of Xcode selected and pointed at 27.2 like this.

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun --find swiftc
```

Setting the environment variable `SDKROOT=iphoneos` instead of `--sdk` also returned the same SDK path.

xcrun, `DEVELOPER_DIR` and `SDKROOT` are first mentioned in the Xcode 5 release notes. `--toolchain` and the environment variable `TOOLCHAINS` are first mentioned in Xcode 7.3.

What happened with a wrong name depended on what I specified.

- A tool name that does not exist (`xcrun nosuchtool`) printed `unable to find utility "nosuchtool", not a developer tool or in PATH` and ended with exit code 72
- An SDK name that does not exist (`xcrun --sdk nosuchsdk --show-sdk-path`) gave an error and ended with exit code 1
- A toolchain name that does not exist (`xcrun --toolchain nosuch --find swiftc`) gave no error. It returned the path of swiftc in the default toolchain, with exit code 0. `TOOLCHAINS=nosuch` did the same

When you install and use another toolchain, it seems a good idea to look at the path `--find` returns and check that the one you specified is the one being used.

## Simulator operations are all in simctl

I use it to prepare before UI tests, take screenshots, and check notifications and permissions. I created one simulator for testing and ran the commands in the table below. `<UDID>` is the identifier that `create` returns. To point at a running simulator, you can also write `booted`.

| Command (written after `xcrun simctl`) | What it does | Xcode |
|---|---|---|
| `list devices` | Lists simulators. `-j` gives JSON | Unknown |
| `create <name> <device type> <runtime>` | Creates a simulator and prints its UDID | Unknown |
| `boot <UDID>` / `shutdown <UDID>` | Boots and shuts down | Unknown |
| `bootstatus <UDID>` | Waits until boot has finished | Unknown |
| `install <UDID> <.app>` / `uninstall <UDID> <Bundle ID>` | Installs and removes an app | Unknown |
| `launch <UDID> <Bundle ID>` / `terminate <UDID> <Bundle ID>` | Launches and terminates an app | Unknown |
| `openurl <UDID> <URL>` | Opens a URL. Custom URL schemes work too | Unknown |
| `push <UDID> <Bundle ID> payload.apns` | Delivers a notification | Unknown |
| `privacy <UDID> grant photos <Bundle ID>` | Grants a permission without a prompt. There are also `revoke` and `reset` | Added in 11.4 |
| `ui <UDID> appearance dark` | Switches to dark mode | Added in 11.4 |
| `ui <UDID> content_size extra-large` | Changes the text size | Unknown |
| `status_bar <UDID> override --time "9:41" --batteryLevel 100` | Fixes what the status bar shows. `clear` restores it | First mentioned in 11.4 |
| `io <UDID> screenshot shot.png` | Takes a screenshot | Added in 8.2 |
| `io <UDID> recordVideo demo.mov` | Records the screen | Added in 8.2 |
| `location <UDID> set 35.68,139.76` | Sets the location | Added in 14 |
| `addmedia <UDID> photo.png` | Adds an image to the photo library | Unknown |
| `keychain <UDID> add-root-cert cert.pem` | Makes the simulator trust a root certificate | Added in 11.4 |
| `pbcopy <UDID>` / `pbpaste <UDID>` | Connects the Mac standard input and output to the simulator clipboard | Unknown |
| `get_app_container <UDID> <Bundle ID> data` | Prints the path of the app data location | First mentioned in 8.3 |
| `spawn <UDID> launchctl list` | Runs a command inside the simulator | Unknown |
| `clone <UDID> <new name>` / `rename <UDID> <new name>` | Duplicates and renames | Unknown |
| `erase <UDID>` | Erases contents and settings | Unknown |
| `delete <UDID>` | Deletes the simulator | Unknown |

The Xcode 27 release notes say `simctl reboot` was added. It also shows up in the list in the 27.2 `simctl help`, but I did not run it.

There are 5 caveats I found by running the commands.

- `erase` fails on a running simulator. It printed `Unable to erase contents and settings in current state: Booted` and the exit code was 149. Run `shutdown` first
- `terminate` on an app that is not running prints `found nothing to terminate` and returns exit code 3. If a script terminates "just in case", it has to ignore this failure
- `bootstatus` does not appear in the `simctl help` list, but it works
- `recordVideo` stops recording and writes the file when it receives Ctrl-C (SIGINT). `Recording started` goes to standard error
- `screenshot` decides the format from the file name extension (`Detected file type from extension: PNG`)

`shutdown` and `erase` accept `all`, and `delete` accepts `all` or `unavailable`. They apply to every simulator on the machine, so in a script it is safer to specify a UDID.

## Real devices are handled with devicectl, and xcdevice is deprecated

I use it to install and launch an app on a real device from the command line. The only subcommand I ran here was `list devices`. For the others, I confirmed that they are listed in the 27.2 help.

| Command (written after `xcrun devicectl`) | What it does |
|---|---|
| `list devices` | Lists the connected real devices |
| `device info details` | Shows information about a device |
| `device info apps` / `device info processes` | Lists installed apps and running processes |
| `device install app` / `device uninstall app` | Installs and removes an app |
| `device process launch` | Launches an app. With `--console`, the standard output of the app goes to the standard output of devicectl |
| `device copy to` / `device copy from` | Sends and retrieves files |
| `device reboot` | Reboots the device |
| `manage pair` / `manage unpair` | Pairs and unpairs |

The name devicectl first appears in the release notes in Xcode 15.1. I did not find it in the 15.0 release notes. The later additions, according to the release notes, are as follows.

- Xcode 16: `manage ddis`, which manages developer disk images
- Xcode 26.1: `device sysdiagnose`, which collects a sysdiagnose from a real device
- Xcode 27: `device reboot`. JSON can now be written to standard output with `--json-output -`

The 27.2 help for `device process launch` says `--console` and `--json-output -` cannot be used together. Both use standard output, and it points you to write the JSON to a file.

The older `xcdevice` prints this warning when you run it.

```
WARNING: xcdevice is deprecated. Please use `devicectl list devices` instead.
```

## Test results are read with xcresulttool and xccov

These are the tools I use in CI to pull out test results and coverage. I made a small SwiftPM package and read the result made by `xcodebuild test -enableCodeCoverage YES -resultBundlePath res.xcresult`.

| Command (written after `xcrun`) | What it does | Xcode |
|---|---|---|
| `swift build` / `swift test` | Builds and tests with SwiftPM | (not checked) |
| `xcresulttool get test-results summary --path res.xcresult` | Prints a summary of the test results as JSON | Added in 16 |
| `xcresulttool get test-results tests --path res.xcresult` | Prints the result of each test as JSON | Added in 16 |
| `xccov view --report res.xcresult` | Prints coverage as a table. `--json` gives JSON | First mentioned in 10.2 |
| `llvm-cov report -instr-profile=<profdata> <executable>` | Prints coverage from the result of `swift test --enable-code-coverage` | Unknown |
| `xctrace record --template 'Time Profiler' --time-limit 2s --output a.trace --launch -- /bin/sleep 1` | Records with an Instruments template | Added in 12 |
| `xctrace export --input a.trace --toc` | Prints the table of contents of a recording as XML | Added in 12 |
| `xctrace list templates` | Lists the available templates | Added in 12 |
| `swift-format lint -r Sources` | Checks the formatting of Swift code | 16 |
| `docc convert MyKit.docc` | Converts a documentation catalog | Unknown |
| `sourcekit-lsp` | A language server for editors | Added in 11.4 |

xctrace came in with Xcode 12 as a replacement for the `instruments` command. The "16" for swift-format comes from the swift-format README. The README says it is included in toolchains from Swift 6 (bundled with Xcode 16) onward. I could not confirm it in the Xcode release notes.

There are 3 caveats.

- The old way of writing xcresulttool does not work as it is. `xcresulttool get --path res.xcresult --format json` stopped with the error below. The Xcode 16.3 release notes say the old API is deprecated, and that after it is removed you can still use it with `--legacy`

```
Error: This command is deprecated and will be removed in a future release, --legacy flag is required to use it.
```

- `xccov view --file-list` failed with `Error: unrecognized file format` when I gave it a `.xcresult`. `--report` can read a `.xcresult`
- `docc convert MyKit.docc` writes its output to `MyKit.docc/.docc-build/` inside the catalog when you do not specify an output location. To write elsewhere, add `--output-path`

## For distribution, use notarytool for notarization

I did not run any upload or submission among the commands in this section. All I checked was the 27.2 help and `stapler validate`.

| Tool | What it does | Xcode |
|---|---|---|
| `altool --validate-app` / `altool --upload-app -f` | Validates and uploads a build to send to App Store Connect | First mentioned in 11 |
| `notarytool store-credentials` | Saves the credentials for the notary service in the keychain | Added in 13 |
| `notarytool submit` | Submits for notarization. `--keychain-profile` uses the saved credentials, and `--wait` waits for completion | Added in 13 |
| `notarytool info` / `wait` / `history` / `log` | Submission status, waiting for completion, history and log | Added in 13 |
| `stapler staple` / `stapler validate` | Attaches a notarization ticket, and checks that one is attached | Unknown |

altool is deprecated for notarization. Apple technical note TN3147 guides you to move to notarytool, and the 27.2 `altool --help` shows no notarization options either. The same TN3147 says altool can still be used for submitting to the App Store. The App Store Connect help also lists altool as a way to upload a build.

On a file with no ticket attached, `stapler validate` printed `does not have a ticket stapled to it.` and returned exit code 65.

## Crash log addresses can be turned back into line numbers with atos and a dSYM

These are the tools I use to turn an address in a crash log back into a function name and line number, and to check what is inside a built binary. I could not trace the version of any of them through the release notes. Only `swift-demangle` has its name in the Xcode 11 release notes.

| Command (written after `xcrun`) | What it does |
|---|---|
| `lldb` | The debugger |
| `dsymutil <binary> -o <name>.dSYM` | Collects debug information into a dSYM |
| `atos -o <binary inside the dSYM> -arch arm64 -l <load address> <address>` | Turns an address back into a function name and line number |
| `dwarfdump --uuid <binary> <dSYM>` | Prints the UUIDs of a binary and a dSYM |
| `swift-demangle '<symbol>'` | Turns a Swift symbol name back into a readable form |
| `nm` / `otool -L` / `size` / `strings` | Symbols, linked libraries, segment sizes, strings |
| `lipo -info` | The architectures it contains |
| `vtool -show-build` | The target platform and minimum OS |
| `install_name_tool -add_rpath` | Adds a path where libraries are searched at run time |

I tried the whole way from an address back to a line number with a `t.swift` that has only one function.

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

There is a reason I split the compilation in two. When I did it in one step with `swiftc -g t.swift -o t1` and then ran `dsymutil`, it printed an `unable to open object file` warning and produced a dSYM with no function information at all. If you keep the object file, you can get back to the line number, as above. I have not checked where the object file is created when you do it in one step, or when it is deleted.

Two other commands gave errors.

- `lipo -thin` cannot be used on a binary with only one architecture (`must be a fat file when -thin option used`)
- `install_name_tool -add_rpath` failed on a small binary I linked myself. The error said there was no room in the header, and it advised linking again with `-headerpad_max_install_names`

## Resource compilation can also be called from xcrun

You can call the tools Xcode uses in the middle of a build on their own. They help when you are narrowing down a build failure, and in builds that do not use an Xcode project.

| Command (written after `xcrun`) | What it does | Xcode |
|---|---|---|
| `actool A.xcassets --compile out --platform iphoneos --minimum-deployment-target 17.0` | Turns an asset catalog into `Assets.car` | Unknown |
| `ibtool --compile out/V.nib V.xib` | Turns an xib into a nib | Unknown |
| `xcstringstool compile S.xcstrings --output-directory out` | Turns a String Catalog into files such as `ja.lproj/S.strings` | First mentioned in 16 |
| `momc M.xcdatamodeld out/M.momd` | Compiles a Core Data model | Unknown |
| `coremlcompiler` | Compiles a Core ML model | Unknown |
| `agvtool` | Reads and writes the version number of a project | Unknown |
| `xed` | Opens a file or project in Xcode | Unknown |
| `safari-web-extension-converter` | Turns a web extension into a project for Safari | First mentioned in 16 |
| `mcpbridge` | A bridge for using Xcode tools from an external coding agent | Unknown |

For the first 4 above, I made a small input, ran them, and confirmed that the output was produced. For `coremlcompiler` and the ones below it, I only looked at the usage message or the help.

I passed the output location of `momc` as an absolute path. The "first mentioned in 16" for `safari-web-extension-converter` refers to a note about a bug in the Xcode 16 release notes, and I do not know the version in which it was added. For `mcpbridge`, the Xcode documentation describes how to set up `xcrun mcpbridge`.

The Metal shader compiler is found by `xcrun --find metal`, but running it gave the error below. The Metal toolchain has to be installed separately.

```
error: error: cannot execute tool 'metal' due to missing Metal Toolchain; use: xcodebuild -downloadComponent MetalToolchain
```

## To see what else there is, look at usr/bin inside Xcode

The place where xcrun looks for tools is a directory inside Xcode. If you list it, you will find tools that this post does not cover.

```sh
ls "$(xcode-select -p)/usr/bin"
ls "$(xcrun --show-toolchain-path)/usr/bin"
xcrun simctl help
```

On Xcode 27.2, the first had 116 files and the second had 117. `git` and `make` can also be called like `xcrun git --version`.

## Sources I checked

- [Xcode Release Notes](https://developer.apple.com/documentation/xcode-release-notes) (Xcode 10 to 27.3). The simctl `keychain`, `privacy` and `ui` are in [11.4](https://developer.apple.com/documentation/xcode-release-notes/xcode-11_4-release-notes), xctrace in [12](https://developer.apple.com/documentation/xcode-release-notes/xcode-12-release-notes), notarytool in [13](https://developer.apple.com/documentation/xcode-release-notes/xcode-13-release-notes), devicectl in [15.1](https://developer.apple.com/documentation/xcode-release-notes/xcode-15_1-release-notes), xcresulttool in [16.3](https://developer.apple.com/documentation/xcode-release-notes/xcode-16_3-release-notes), and `reboot` in [27](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)
- [Release notes up to Xcode 9](https://developer.apple.com/library/archive/releasenotes/DeveloperTools/RN-Xcode/Chapters/Introduction.html)
- [TN3147: Migrating to the latest notarization tool](https://developer.apple.com/documentation/technotes/tn3147-migrating-to-the-latest-notarization-tool)
- [Upload builds](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds) (App Store Connect Help)
- [Giving external agents access to Xcode](https://developer.apple.com/documentation/xcode/giving-agentic-coding-tools-access-to-xcode)
- [The swift-format README](https://github.com/swiftlang/swift-format)

Tested with: Xcode 27.2 (27B52) on macOS 27.3.
