# iOS apps

Each folder is a standalone SwiftUI project. Run XcodeGen in that folder after editing `project.yml` or changing the source file list. Use kebab-case for Swift file names and PascalCase for types. Paths beginning with `scripts/` are relative to the app folder. The [reference guides](https://github.com/luckyarthur/ArthurCode/tree/main/docs) are maintained separately.

## Sing

- **Sing** — a karaoke app. No backend, no network: songs ship in the bundle, takes are saved on-device.
- `cd Sing && xcodegen generate` produces `Sing.xcodeproj` (gitignored, like `Sing/build/`). Add a target setting or an Info.plist key in `project.yml`; new source files are picked up automatically by the synchronised `Sing` folder. Sources split `models/`, `audio/`, `views/`; `sing-app.swift` is entry-only.
- **Songs are generated assets.** `scripts/karaoke_assets.py` renders the backing tracks *and* emits `songs.json` with word-level lyric timings from the same score, so audio and highlighted lyrics can't drift. Add a song by extending `SONGS` in that script and re-running it — the app needs no change. `scripts/app_icon.py` redraws the icon. Never add commercial recordings to `Resources/`.
- Details — audio session categories, the `deviceCurrentTime` trick that keeps a recorded vocal in sync with the backing track, and the takes store layout — are in `Sing/README.md`.

## Conduit

- **Conduit** — a rule-based proxy client, built to the architecture `NetworkExtension` forces on this class of app. `Conduit/ARCHITECTURE.md` is the analysis of that architecture and the map of what is implemented; `README.md` is how to run it.
- **Two targets, one shared core.** `Core/` compiles into *both* the `Conduit` app and the `ConduitTunnel` extension — that split is the whole point, since the extension is a separate process that boots from the shared container with no help from the UI. Put engine code in `Core/`, views and the VPN controller in `Conduit/`, and nothing in `ConduitTunnel/` but the provider.
- **The engine runs without the extension.** `ProxyService` opens a local SOCKS5 + HTTP listener in-process, so the whole rule engine is exercisable on the simulator via `curl -x`. The extension needs a signed `packet-tunnel-provider` entitlement; don't assume it can be tested here.
- **Outbound dials must set `preferNoProxies`** on their `NWParameters`. Network framework otherwise routes our own outbound connections through the system proxy, which breaks plain HTTP and would loop the tunnel into its own listener.
- **Configuration is one `Codable` document** (`Profile`), read and written through `ProfileStore`. Nothing else may persist state — the extension can only see what is in that file.
- **Adding a protocol:** add a case to `ProxyProtocol`, an `Outbound` implementation, a branch in `OutboundFactory`, and parsing in `ProxyURI`. If it can't be dialled, say so via `canDial` rather than failing at runtime.

## Aloud

- **Aloud** — a text-to-speech reading app: import anything, listen to it, watch each word highlight as it is spoken. No network, no account; voices come from the device. `Aloud/ARCHITECTURE.md` analyses the architecture a Speechify-class app is forced into and maps what is implemented; `README.md` is how to run it.
- Background reading: `docs/ios-speech/` covers the iOS speech APIs and the build order with code; `Aloud/ARCHITECTURE.md` covers why the architecture is shaped this way.
- **`SpeechTimeline` is the centre of the app.** Word and sentence *speech marks* — character ranges into the text plus millisecond offsets into the audio — are what the highlight, the scrubber and tap-to-seek are all lookups in. Anything that needs to relate text to audio goes through it, never through a second timing source.
- **Two engines, one `SpeechEngine` protocol.** `PrerenderedEngine` synthesises to AAC up front and keeps marks (seekable); `LiveEngine` speaks straight from `AVSpeechSynthesizer` (instant, unseekable). Views bind only to `ReaderController`, so neither engine is visible to the UI — that seam is where a cloud voice would slot in.
- **Marks are made in `speech/speech-renderer.swift`**, preferring `willSpeak(marker:)`'s `byteSampleOffset` (iOS 17+) and falling back to counting frames against `willSpeakRangeOfSpeechString`. Do not reach for `write(_:toBufferCallback:toMarkerCallback:)` — its marker callback never fires for Apple's built-in voices. Only `.word` marks are emitted, so sentences come from `NLTokenizer`. Render at `AVSpeechUtteranceDefaultSpeechRate` only: the timeline must stay in 1× time, because playback speed is applied downstream by `AVAudioUnitTimePitch` and must never invalidate a mark.
- **No backend, ever.** The speech path must stay entirely on-device; the only outbound connection in the app is the `URLSession` fetch in `text/article-extractor.swift` for a URL the user pasted. Do not introduce a server dependency for synthesis, marks, OCR or the library.
- **Some voices cannot be pre-rendered.** Personal Voice refuses `AVSpeechSynthesizer.write` and speaks aloud instead of returning buffers, so it can only play live. That is modelled as `AVSpeechSynthesisVoice.canPrerender` and resolved in `EngineKind.resolved(preference:for:)` — never special-case it inside an engine.
- **Reading position is a character offset**, never a word index or a timestamp — those belong to one render in one voice, and changing voice throws the timeline away.
- Adding an import format means adding one file under `text/` that returns plain text plus a `DocumentSource` case. Nothing downstream may learn where text came from.

## Margin

- **Margin** — a private journal built on **Foundation Models**, Apple's on-device LLM (iOS 26). It extracts structured observations from an entry, streams a reflection back, and searches earlier entries to write it. No account, no key, no network. `Margin/ARCHITECTURE.md` argues why an on-device model inverts the architecture every cloud-LLM app uses; `README.md` is how to run it.
- **Foundation Models verification.** The original implementation was checked against stubs. Check the current build with Xcode 26 or later and verify the model features on supported hardware before reporting them as working. See the app README for the original verification details.
- Background reading: `docs/ios-foundation-models/` covers the framework itself — every API and its gotcha (`01`), the build order (`02`), and how to get usable output from a small model (`03`).
- **`entry.swift` and `entry-store.swift` must never import `FoundationModels`.** The journal is complete on a device without Apple Intelligence; everything the model does is additive. That layering is the architecture, not a fallback. (`models/extraction.swift` does import it — the `@Generable` schemas live there by design, alongside the types they describe.)
- **The schema is the prompt.** `models/extraction.swift` holds the `@Generable` types, and **property order is generation order** — fields are ordered observation → judgement → summary so the model reasons before it concludes. Reordering a struct is the highest-leverage quality change available; reach for it before rewriting instructions.
- **No user-supplied text may appear in `intelligence/session-factory.swift`.** `Instructions` are a privilege boundary, not a style choice. Entry text reaches the model only through `Prompt`, via `SessionFactory.fenced`.
- **Response streams yield whole-value snapshots, not deltas.** Assign, never append — `ReflectionWriter.apply(snapshot:)` exists so every stream loop visibly obeys that.
- **The context window is 4,096 tokens for everything** — instructions, transcript, tool output, and the answer. `ReflectionWriter.reseat` is the recovery, and the digest must be generated by the session that overflowed, since it is the only thing holding the transcript.
- Adding a second product on this layer reuses the *mechanism* in `intelligence/`, not the text. Measured against `Diction`: availability observation and error classification port almost line-for-line, but every user-facing string is rewritten and `session-factory.swift` is rewritten wholesale, because instructions are the most product-specific thing in an app. See `Diction/ARCHITECTURE.md` §6 for the numbers.

## Diction

- **Diction** — a workbench for **model-directed speech**. The on-device model works out which spans of a passage are read aloud differently from how they are written (`$1,400` → "fourteen hundred dollars"), and `AVSpeechSynthesizer` reads the result. `ARCHITECTURE.md` is the analysis; `README.md` is how to run it and which of three verification tiers each file reached.
- **Foundation Models cannot do text-to-speech.** No audio output of any kind. The only seam is upstream of `AVSpeechSynthesizer`, which is what this app occupies. Do not add a "speak" call to the framework layer — it does not exist. `docs/ios-foundation-models/04-directing-speech.md` is the write-up.
- **Never ask the model for character offsets.** The `@Generable` schema (`models/spoken-form.swift`) asks for `written`/`spoken` *pairs*; `speech/alignment-builder.swift` searches the user's text to find where they are. Offsets are arithmetic, and a 3B model's off-by-two silently corrupts every highlight after it. This generalises: whenever a model's answer must map to a position in a document, have it identify the target by content and locate it in Swift.
- **A substitution whose `written` is not found verbatim is dropped**, and the count surfaced as `Passage.rejectedCount`. Free hallucination filter; do not silence it.
- **`speech/alignment.swift` and `alignment-builder.swift` are executed and asserted** (33 checks reported in the original README). If you change the offset maths, verify the cases documented in the Diction README.
- **The translation between spoken and original coordinates happens only in `Speaker.handleWillSpeak`.** Nothing above it may learn the text was rewritten. `Alignment.identity(for:)` is what makes "read as written" and "read as directed" one code path.
- Substitutions resolve against the whole passage after chunking, so a chunking bug costs a missed expansion and can never cause a wrong highlight. Preserve that property.
- **The four prosody levers are deliberately unset** — `pitchMultiplier`, `volume`, `preUtteranceDelay`, `postUtteranceDelay`. They are named in `speech/speaker.swift`. Model-directed *delivery* is the scoped-out next step, along with `AVSpeechSynthesisIPANotationAttribute`.
