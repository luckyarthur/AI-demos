# AI demos for iOS

Five independent SwiftUI projects. Each folder contains its own source code, resources, `project.yml`, and setup guide. You can build a single app without the other four.

| Project | Minimum iOS | What it does |
| --- | --- | --- |
| [Margin](Margin/README.md) | 26 | Uses Apple Foundation Models to extract themes and reflect on earlier journal entries. |
| [Diction](Diction/README.md) | 26 | Uses context to expand dates, numbers, and abbreviations for speech while highlighting the original text. |
| [Aloud](Aloud/README.md) | 17 | Reads articles, PDFs, and scanned text aloud with word highlighting and playback controls. |
| [Sing](Sing/README.md) | 17 | Records vocals alongside bundled backing tracks and displays synchronized lyrics. |
| [Conduit](Conduit/README.md) | 17 | Routes traffic through local HTTP and SOCKS5 proxies using configurable rules. |

## Open an app

Install [XcodeGen](https://github.com/yonaskolb/XcodeGen) with `brew install xcodegen` if needed. Use Xcode 26 or later for Margin and Diction.

From the repository root, choose an app by setting `app` to its folder name.

```sh
app=Aloud
cd "$app" && xcodegen generate && open "$app.xcodeproj"
```

Choose the matching scheme in Xcode and a suitable run destination. Edit `project.yml` to change build settings, then run `xcodegen generate` again. The generated Xcode projects and Info.plist files are ignored by Git.

## Project notes

- **Margin and Diction** are prototypes. Their model features require Apple Intelligence on a supported device. See the individual READMEs for verification details.
- **Conduit** can run its local proxy in the simulator. The tunnel extension requires a signed device build with the Network Extension entitlement.
- **Sing, Aloud, and Conduit** include their assets. The optional generators live in each app’s `scripts/` folder.

The original projects came from [ArthurCode](https://github.com/luckyarthur/ArthurCode/tree/8415da219d465e3c7f8bd5c20dd928388f2fce56/apps). None of these apps requires the ArthurCode CLI or server.
