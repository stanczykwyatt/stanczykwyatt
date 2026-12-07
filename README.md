# Wyatt Stanczyk

I build software and real-time graphics. I'm a sophomore at the University of Minnesota studying neuroscience with a computer science minor, and a co-founder of [Hitogai](https://www.hitogai.com).

[wyattstanczyk.com](https://wyattstanczyk.com) · [LinkedIn](https://www.linkedin.com/in/wyattstanczyk) · stanc118@umn.edu

## Graphics

### [The ray tracer behind wyattstanczyk.com](https://wyattstanczyk.com)

The background of my site is a ray tracer that runs live in the browser, in WebGL2 and GLSL with no graphics library. Each pixel marches a ray through a chrome structure built from signed distance fields and follows its reflection through up to three mirror bounces, lit by an HDR environment map that a small Radiance `.hdr` decoder reads and mipmaps for rough surfaces. One shader draws fourteen scenes. The scene behind the frosted glass renders at quarter resolution, and a governor adjusts resolution to keep pace with the display.

## Selected projects

### [Copy 2FA](https://github.com/stanczykwyatt/copy-2fa)

Copies the newest verification code from Mail or Messages, or from a built in TOTP/HOTP authenticator, with one keyboard shortcut. Swift 6 on macOS 14+, plus a C# port for Windows.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile/copy-2fa-picker-dark.png">
  <img src="https://github.com/stanczykwyatt/copy-2fa/raw/main/docs/screenshots/picker-light.png" width="380" alt="Copy 2FA's authenticator picker showing live codes">
</picture>

- **Parsers written from scratch:** a `typedstream` decoder for message bodies in `chat.db`, read through the SQLite C API, and a protobuf reader for Google Authenticator exports, tested against thousands of damaged inputs.
- **No network entitlement.** CI inspects the built app with `codesign` on every push and fails if one appears.
- **Secrets stay on the Mac:** keys in a non synced Keychain item behind Touch ID, codes computed with CryptoKit.

### [Show Desktop](https://github.com/stanczykwyatt/show-desktop)

The Windows+D shortcut for the Mac: one click hides every window, and the next puts back exactly what was open, in the same order. Swift 6 and AppKit, sandboxed, with a Carbon hot key instead of Accessibility.

<img src="https://github.com/stanczykwyatt/show-desktop/raw/main/docs/demo.gif" width="380" alt="Show Desktop hiding three windows to reveal the Desktop, then bringing them back">

### [Who Stole My Focus](https://github.com/stanczykwyatt/who-stole-my-focus)

Names the app that jumps in front of your work, even in the middle of typing. It decides from input timing alone, with no permissions: how long ago you last clicked or typed, a short history of recent fronts, and a second look 0.4 s after each switch. 170+ tests, with the interface rendered off screen.

<img src="https://github.com/stanczykwyatt/who-stole-my-focus/raw/main/docs/demo.gif" width="480" alt="Who Stole My Focus logging an app that took focus while typing">

### [mulligan](https://github.com/stanczykwyatt/mulligan)

Undo for coding agents. It snapshots the project at every prompt and tool call, shell commands included, into a separate git repository outside the project, so you can list, diff and undo back to any point. One Swift binary for macOS and Linux.

<img src="https://github.com/stanczykwyatt/mulligan/raw/main/docs/demo.gif" width="480" alt="mulligan listing snapshots and undoing an agent's change">

### [symbolhop](https://github.com/stanczykwyatt/symbolhop)

Go to definition and find references for coding agents: an MCP server and CLI with its own Language Server Protocol client, which picks a language server per file and gives exact answers instead of grep results. Node 20+, no dependencies.

### [brainhound](https://github.com/stanczykwyatt/brainhound)

Search and read public neuroscience data from a coding agent: one search across DANDI, OpenNeuro and NeuroMorpho, and NWB files read remotely a slice at a time through its own read only HDF5 reader.

Everything else I've made is listed at [wyattstanczyk.com/projects](https://wyattstanczyk.com/projects).
