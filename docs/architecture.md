# Architecture

Hablar is a [Tauri 2](https://tauri.app) app: a Rust backend that records,
transcribes and pastes, and a React interface in two windows.

```
 global shortcut â”€â”
 tray menu â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â–º dictation loop â”€â”€â–º microphone (handy-recorder, 16 kHz mono)
 hablar --toggle â”€â”˜     (one thread)  â”€â”€â–º speech check, WAV encoding
                              â”‚        â”€â”€â–º provider API (multipart POST /audio/transcriptions)
                              â”‚            or the model on this computer (transcribe.cpp)
                              â”‚        â”€â”€â–º not sent? kept on disk to send again (pending)
                              â”‚        â”€â”€â–º paste: clipboard + Cmd+V / Ctrl+Shift+V, clipboard restored
                              â–¼
                   events â”€â”€â–º main window (status, history)
                          â”€â”€â–º overlay pill (phase, voice level)
```

## Backend — `src-tauri/src`

| Module | Role |
| --- | --- |
| `lib.rs` | App setup: plugins, state, tray, overlay, shortcut; single instance and `--toggle` / `--hidden`; panics into the log. On macOS Hablar leaves the Dock while its window is closed, like other menu bar apps. |
| `dictation.rs` | The dictation loop. One thread owns the microphone and the state; the shortcut, tray, microphone and finished transcriptions all send it events, so press/release/cancel never race. It sends a passing failure once more, keeps what still fails in `pending`, and adds a space after a pasted sentence. A panic in one event is logged and the loop goes back to idle, freeing the microphone, instead of leaving dictation dead until a restart. |
| `audio.rs` | Microphone capture, the voice level for the pill, noticing a microphone that sends nothing, the speech check that keeps silence from being sent, WAV encoding. |
| `pending.rs` | Dictations that couldn't be sent: their speech and a few facts on disk, readable by the user only, until sent, deleted or 7 days old (see below). |
| `providers.rs` | The provider list and the request to a Whisper-compatible API (or, for `local`, to the model here), with errors the interface can explain. |
| `local.rs` | Transcription on this computer: the two speech models, their resumable, verified downloads, a GGUF model already on the computer used in place (its header read by `local/gguf.rs`), and the engine that keeps one loaded, on the GPU when it can (see below). |
| `cloud.rs` | Hablar Cloud: linking a computer with a device code, the account, signing out. |
| `cleanup.rs` | The optional cloud language model that tidies each transcript: an OpenAI-compatible `/chat/completions` request with the person's instruction; a failure keeps the raw transcript. |
| `updates.rs` | Checks for updates, downloads and installs them, then restarts Hablar. |
| `diagnostics.rs` | Settings â†’ About â†’ "Send the log": version, system, a few settings, the microphone permission (macOS, Windows) and Accessibility (macOS), and the end of the log (keys masked) to `POST /api/diagnostics` on Hablar Cloud, which emails support and keeps nothing. |
| `paste.rs` | Clipboard and simulated paste: the transcript passes through the clipboard unseen by clipboard histories, and what was there comes back (see below); macOS resolves Cmd+V for the active keyboard layout, and Windows/Linux use Ctrl+Shift+V so terminals paste too. |
| `overlay.rs` | The pill window: a non-activating panel on macOS, a no-activate topmost window on Windows, so it never takes focus. |
| `mute.rs` | "Mute while dictating": the default output device is muted once the start cue has played, and unmuted when recording stops, before the stop cue (Core Audio, the Windows endpoint volume, `pactl` on Linux). A device already muted is left alone; a file in the data directory lets the next launch unmute what a crash left muted. |
| `shortcut.rs` | Registers the dictation shortcut, and Escape only while dictating (twice cancels; once only says so on the pill). |
| `modifier_key.rs` | macOS: one key alone as the shortcut (fn, right âŒ˜, âŒ¥ or âŒƒ), followed by an event tap (it needs Accessibility). |
| `modifier_key_windows.rs` | Windows: one key alone (right Ctrl, right Alt, right Shift or Caps Lock), followed by a low-level keyboard hook (`WH_KEYBOARD_LL`). |
| `single_key.rs` | The state machine both listeners share the rules of: a key held alone for 150 ms or tapped cleanly is a press, any other input makes it a chord. |
| `settings.rs`, `history.rs` | JSON files in the app's config and data directories, readable by the user only, written whole (a temporary file, then a rename). A settings file that can't be read is kept as `settings.json.broken` rather than overwritten. |
| `tray.rs`, `commands.rs` | Tray menu and the commands the windows call. |

### Shortcut behaviour

On macOS the shortcut can be one key alone, fn by default. Such a key is
also half of every chord (fn + â†, right âŒ˜ + C), so it counts as a press only
once held alone for 150 ms, or tapped cleanly; a key or click in between and
nothing starts. Once a dictation has started, nothing cuts it: people click,
type or switch windows while they speak, and a slow chord only records a
moment with no speech, which is never sent. If macOS pauses the key's
listener, Hablar asks where the key is rather than assume it came up. A
press that would end a hands-free dictation ends it when the key comes back
up. Only Esc pressed twice throws a recording away: the first press only
says so on the pill, so an Esc meant for another app loses nothing.

On Windows the same key-used-alone rule is followed by a `WH_KEYBOARD_LL`
hook, since Windows' global hotkeys can't register a modifier on its own. The
hook needs no permission; Windows sends a synthetic left Ctrl with right Alt
(AltGr), which is not taken for a chord. Two limits are mentioned in Settings:
input sent to a window of an elevated process never reaches a hook, and Caps
Lock still toggles its light. Linux has no single-key listener yet: Wayland
has no global hook, and X11 would need XRecord.

In **smart** mode a press starts recording; releasing after 350 ms or more
stops it (push-to-talk), while a quicker tap keeps recording until the next
press. **Hold** and **toggle** are the two halves on their own.

### Hablar Cloud

Hablar Cloud is the paid plan that removes the API key. To Hablar it is one
more provider, `cloud`, speaking the same OpenAI audio API at
`https://cloud.hablar.synapsr.io/v1`; its "API key" is a device token. The
app and the service share a contract (endpoints, payloads, error codes).

A computer is linked with the device code flow, like `gh auth login`, so
nothing depends on deep links or the OS:

```
 Hablar                                   browser                cloud.hablar.synapsr.io
 cloud_sign_in_start â”€â”€ POST /api/device/start {deviceName, platform} â”€â”€â”€â”€â”€â”€â–º code ABCD-EFGH
   opens verificationUrl â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º sign in, start the trial,
   shows ABCD-EFGH                       "Authorize this computer"  â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º approved
 cloud_sign_in_poll, every `interval` s â”€â”€ POST /api/device/poll â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º {token, account}
   token saved, provider = cloud, window brought back to the front
```

- **The token** is stored like any API key (`api_keys.cloud` in
  `settings.json`, readable by the user only, never logged). Only the
  backend writes it: `save_settings` keeps the stored one, so a window's
  older copy of the settings can't erase it, and the backend sends
  `hablar://settings` whenever it changes them.
- **The account** (`GET /api/me`) is loaded when Settings or the window
  needs it, and again whenever the window comes back to the front, so a plan
  bought in the browser shows up. A 401 means the service no longer knows
  the token: it is forgotten and Settings offers to sign in again.
- **Signing out** revokes the token (best effort), forgets it and goes back
  to the service used before Hablar Cloud, or Groq.
- **Errors** from Hablar Cloud map to their own problems: 401 â†’ signed out,
  402 â†’ no active plan (with the page to choose one), 429 `daily_limit` /
  `monthly_limit` â†’ fair use reached, until the next UTC day or month. Other
  providers keep the usual meaning of those codes.
- `HABLAR_CLOUD_URL` (read once at startup) points the app at another
  service, for instance `HABLAR_CLOUD_URL=http://localhost:3100 pnpm tauri dev`.

### Transcription on this computer

The provider `local` ("On this computer") runs a speech model with
[transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) (ggml):
nothing leaves the computer, no account or key.

```
 Settings: download â”€â”€â–º <app data>/models/<file>.part  (HTTP Range: resumes)
                        â”€â”€â–º SHA-256 checked (blocking thread) â”€â”€â–º renamed <file>
 local is the provider, or a dictation starts â”€â”€â–º model loaded in the background
 dictation â”€â”€â–º kept in pending first â”€â”€â–º engine (one run at a time) â”€â”€â–º text
                                      â””â–º removed from pending once transcribed
```

- **Two models**, from `handy-computer` on Hugging Face at a pinned
  revision: Parakeet Ultra (25 European languages, 740 MB) and Whisper Large
  v3 Turbo (every language, takes the vocabulary, 620 MB). The recommended
  one is Parakeet when it knows the dictation language, or the interface's
  when that is detected, or the system's when the interface follows it;
  Whisper otherwise. `models.local` holds a choice made in Settings.
- **State comes from the folder**: a model under its own name at its size is
  ready (it was only renamed once verified); a `.part` is a download to
  resume. Progress reaches the window as `hablar://local-models`, at most
  every 120 ms. A cancelled download keeps its part; a wrong checksum throws
  it away; a server that ignores the Range header starts over.
- **One model loaded**, kept between dictations, let go after 15 minutes
  unused, when another provider is picked, or before its file is deleted
  (Windows can't delete a mapped file). Both models decode long dictations
  themselves.
- **Where it runs.** Apple Silicon: Metal, built in. Intel Macs: the CPU,
  built in (Metal on Intel and AMD GPUs gains little and can hang). Windows
  and Linux: Vulkan when a driver offers a GPU (integrated ones included),
  else the CPU, from modules loaded at launch (`transcribe-libs/`, staged by
  `build.rs`): one CPU module per instruction set, the fastest this
  processor runs picked at launch, and Hablar starts without Vulkan
  installed. `local_backend` and the support report say which is in use.
  On Windows, Vulkan's implicit layers (overlays, capture tools) are kept
  out of Hablar, as some crash the apps they hook
  (`HABLAR_KEEP_VULKAN_LAYERS=1` keeps them).
- **When the GPU fails.** A model that fails to load, or a run that fails,
  on the GPU goes to the CPU for the rest of the session. ggml can also end
  the process on a driver fault: a marker file
  (`<app data>/local-gpu-running`) is written around every GPU load and run,
  and a launch that finds it writes `local-gpu-off` and keeps to the CPU
  until the next version of Hablar.
- **No dictation lost to a crash.** Before the engine runs, the speech is
  saved among the unsent dictations, and removed once transcribed or
  cancelled: after a crash it is there in History, to try again.
- Errors: `modelMissing` (needs setup: the window opens) and `localFailed`;
  neither is tried again by itself.

### Updates

Hablar updates itself with Tauri's updater plugin, driven from Rust:

```
 launch + 8 s, then every 6 h â”€â”€ GET releases/latest/download/latest.json
   newer version? â”€â”€â–º Home: "Hablar 0.1.3 is available. [Update]"
 Update â”€â”€ download the bundle for this install (progress on Home)
        â”€â”€ check its signature against the public key in tauri.conf.json
        â”€â”€ wait until no dictation is under way
        â”€â”€ install, restart
```

- Background checks say nothing unless there is news; a failure is logged
  and the next check tries again. *Check for updates* in Settings shows its
  outcome, failures included, in plain words.
- `latest.json` is written by the release workflow and names one bundle per
  platform and installer (`darwin-aarch64`, `windows-x86_64-nsis`,
  `linux-x86_64-appimage`…). The plugin picks the one matching how Hablar was
  installed, so an MSI install stays an MSI install.
- The signature must come from Hablar's key and name the announced version,
  or nothing is installed. On Windows the installer runs in passive mode.
- `HABLAR_DISABLE_UPDATER=1` turns updates off entirely, for packagers who
  ship Hablar through their own channel (Nix, distributions).
- The status (`idle`, `checking`, `upToDate`, `available`, `downloading`,
  `restarting`, `failed`, `disabled`) reaches the window as
  `hablar://update` events.

### Why silence is never sent

Whisper models invent text when given silence. Before uploading, `audio::speech`
estimates the room's noise floor, keeps the part of the recording that rises
clearly above it, with a little air around it, and drops recordings with less
than a quarter of a second of speech.

### A model already on this computer

Settings â†’ On this computer â†’ *Use a model already on this computer* points
the engine at a GGUF file instead of downloading one. Hablar reads only the
GGUF header (`local/gguf.rs`) for the model's name, architecture and
languages, records the file's absolute path in `settings.json` as
`localModelPath`, and never copies, modifies, verifies or deletes the file.
`chosen` prefers it while it is there; a file that disappears is reported as
missing and Hablar falls back to its own model. *Find models on this computer*
looks in the folders dictation apps use (HEX, Handy), then Downloads,
Documents and Desktop; a path can also be pasted, or picked with the native
*Choose a file…* dialog (`tauri-plugin-dialog`), which filters for `.gguf`
and `.bin`. The imported model's `supports_vocabulary` follows its GGUF
architecture: only Whisper takes the vocabulary as a hint. A `.gguf` must read as GGUF
before it is saved; the engine then validates the weights when the model is
loaded (Settings â†’ *Test*). The optional cleanup model is unrelated: the
speech model stays local.

### A failing service falls back to this computer

When the chosen service (Hablar Cloud, Groq, …) can't transcribe, and a
model is ready on this computer, the speech is sent to the local model
instead (`local_fallback` in `dictation.rs`): the same settings with the
provider set to `local`. The dictation is still kept first for the
native-crash rescue, because the local engine could end Hablar mid-way. A
fallback is only tried when the local request itself would succeed — a model
file on disk — so a missing download never hides the real error. The tray's
*Paste last transcript* and the history's *Paste again* reuse the same
clipboard paste as a dictation's delivery.

### Cleaning up a transcript

When *Clean up transcript (AI)* is on, every successful transcript goes
through `cleanup.rs` before it is delivered: an OpenAI-compatible
`POST /chat/completions` with the person's editable instruction, the
transcript as the user message and `temperature: 0`. The edited text (not the
raw one) is stored in the history. A timeout, a refused key or an answer that
looks like a reply rather than a cleanup keeps the raw transcript, and the
pill says *Cleanup failed* for a moment. When it is off, nothing is sent
anywhere for cleanup, and transcription itself is unchanged.

### When the microphone sends nothing

A muted microphone, the wrong one, or one macOS lets Hablar open without
hearing records silence; nothing should make the person speak for a minute
to find out.

- **While recording**, `audio::SignalWatch` follows the 30 ms chunks from the
  moment the microphone is live. If none peaks above -65 dBFS for 3 s, the
  pill says *No sound from the microphone* until one does, and recording goes
  on. It reads the peak, not the average: noise peaks about 10 dB above its
  own average, so a working microphone in a silent room (even around
  -75 dBFS) counts, while a muted or unplugged one (zeros, or a few bits)
  doesn't. Once anything has been heard it stops watching, so pauses never
  set it off.
- **At the end**, a recording of a second or more that never rises above one
  step of 16-bit audio (-90 dBFS) is digital silence: instead of *Nothing
  heard*, Hablar says it got no sound from the microphone, with a button to
  the system's microphone privacy settings (macOS, Windows).
- **Access** is read again whenever the window comes to the front
  (`microphone_access`, from handy-recorder: macOS and Windows say, Linux
  doesn't). Taken away, Home says so with the same button; a recorder refused
  when it opens reports the same problem.

### Dictations that couldn't be sent

A flaky network, or a crash on this computer, must never cost a dictation.

- **One more try.** A passing failure (no connection, a 5xx) is sent again
  once, 1.5 s later, while the pill keeps writing. Not a timeout (two minutes
  have gone by already) nor a refusal (another 4xx, a plan or fair use limit,
  a missing or refused key): the same request would fail the same way.
- **Kept on disk.** What still fails is kept by `pending.rs` in
  `<app data>/pending/`: the speech as sent (`<id>.wav`, 16 kHz mono) and
  `<id>.json` (when, how long, why it failed), readable by the user only. It
  survives a restart and leaves as soon as it is transcribed or deleted,
  after 7 days at most; past 20 dictations or 50 MB the oldest go first (the
  newest always stays). If the disk refuses it, it lasts in memory until
  Hablar quits. The audio only ever goes to the service (or stays here, for
  `local`).
- **Sending it again.** History lists unsent dictations first, each with *Try
  again* and *Delete*; Home's problem banner retries the one that just
  failed. Text sent again from the window is copied (pasting would type into
  Hablar) and added to the history.

### A space after each dictation

A pasted dictation that ends a sentence or clause (`. ! ? … : ; ,`, Arabic's
and Hindi's marks, perhaps followed by a closing quote or bracket) gets one
space after it, so the next one doesn't stick to it ("…today.Next"). Text
with Han, kana or Thai is typed as it is: those scripts put no space between
sentences. Only the paste gets it; copy mode, the history and *Copy last
transcript* keep the text as transcribed.

### The clipboard around a paste

Hablar pastes through the clipboard, so it saves what is there first and puts
it back once the target app has read the transcript.

- **What is saved.** On macOS, every item with every type, as raw data: a
  screenshot, files copied in Finder or rich text come back as they were.
  File promises (`com.apple.pasteboard.promised-*` and the like) are the
  exception: reading one makes Photos or Mail write the file out, so they are
  skipped, and such an item comes back without them (it can no longer be
  pasted as a file). On Windows and Linux, what arboard reads: a file list, text with its HTML, or
  an image, written back as the same kind. Other formats (RTF, an app's own)
  are lost there, and a cut in a file manager comes back as a copy.
- **Unseen by histories.** The transcript is marked so clipboard managers skip
  it: `org.nspasteboard.TransientType` and `AutoGeneratedType` on macOS, where
  it also stays off Universal Clipboard; `x-kde-passwordManagerHint` on Linux;
  on Windows, out of the clipboard history, the cloud clipboard and other
  monitors. Copy mode and *Copy last transcript* make a plain copy, which
  histories keep.
- **The restore rule.** If the clipboard no longer holds the transcript (on
  macOS, the pasteboard's change count moved), nothing is touched: what was
  copied meanwhile is the user's. Otherwise what was saved is written back,
  and a clipboard that was empty is cleared. Content Hablar couldn't read is
  gone either way, so the transcript stays rather than leave the clipboard
  empty. Linux can't tell an empty clipboard from an unreadable one, so the
  transcript stays there too.
- **Type it and copy it.** `Output::PasteAndCopy` pastes as usual, then makes
  a plain copy once the paste's restore has run, so the transcript stays on
  the clipboard, visible to clipboard histories, instead of the old clipboard
  coming back.
- If the keystroke can't be sent, the transcript stays on the clipboard, to
  paste by hand.

## Interface — `src`

Built on the [design system](design-system.md).

| Path | Role |
| --- | --- |
| `App.tsx`, `state.tsx` | Loads settings, status, history and totals once, then follows backend events. |
| `ui/` | The design system's components. |
| `onboarding/` | Welcome â†’ service (Hablar Cloud suggested first; your own key or server behind a link) â†’ Hablar Cloud sign-in, or the key (checked on paste) â†’ macOS permissions â†’ shortcut â†’ first dictation, each with its animated scene. |
| `pages/` | Home (shortcut, totals, recent dictations), History (unsent dictations first, then every dictation, searchable), Vocabulary, Settings. |
| `components/` | The sidebar, the history list and the unsent dictations, the shortcut recorder, the service form logic, the Hablar Cloud sign-in and account, sending the log to support. |
| `overlay/` | The pill: level bars, phases, synthesized sound cues. |
| `i18n/` | 12 languages (`languages.ts`), kept in sync by a test. |
| `preview.tsx` | Dev only: every window in a browser against a simulated backend. |

