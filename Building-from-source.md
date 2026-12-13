<sub>🇬🇧 English · [🇩🇪 Deutsch](Aus-dem-Quellcode-bauen)</sub>

You only need this if you want to change the programs or check what they do. For normal use, take the signed
builds from the [download page](https://grabdev.net/downloads.html).

## What you need

- the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- `bash` and `zip`: on Windows Git Bash or WSL, on Linux any distribution. Building for Windows works on Linux too.

## Build

```sh
git clone https://github.com/GrabDEV-NET/GrabSHellAgent.git
cd GrabSHellAgent
./build.sh
```

Afterwards `dist/` contains:

| File | Content |
|---|---|
| `dist/GrabSHellAgent/` | the agent with the bridge for the browser extension, self-contained (no .NET installation needed) |
| `dist/GrabKEYgen.exe` | GrabKEYgen as one portable file |
| `dist/GrabSHellAgent-extension.zip` | the browser extension, unsigned |

## Good to know

- Builds of your own are **not signed**, so Windows SmartScreen may warn about them.
- The update check of a self-built program still looks at updates.grabdev.net and offers the official, signed version.
  Updates are verified with the public key in `src/Keys/Updates/UpdatePublicKey.cs` before they are installed.
- Firefox only installs signed extensions permanently. To try a changed extension, load it temporarily under
  `about:debugging`. In Chrome and Edge, use "Load unpacked" in developer mode.

## Layout

| Path | Content |
|---|---|
| `src/Keys` | library: agent protocol and key store, key tools, SSH signatures, texts in 24 languages, update check, settings |
| `src/Agent` | GrabSHellAgent (WPF) |
| `src/KeyGen` | GrabKEYgen (WPF) |
| `src/Bridge` | native messaging host between the browser extension and the agent |
| `src/Shared` | windows and helpers shared by the programs |
| `extension/` | browser extension for Firefox, Chrome and Edge |
| `legal/` | terms, privacy notes and third-party licenses shown in the programs |

The SSH client GrabSHell uses the same library but is not open source.

## Changes and names

Pull requests are welcome, see [CONTRIBUTING.md](https://github.com/GrabDEV-NET/GrabSHellAgent/blob/main/CONTRIBUTING.md). The code is under the
[Apache License 2.0](https://github.com/GrabDEV-NET/GrabSHellAgent/blob/main/LICENSE). The names GrabDEV, GrabSHell, GrabSHellAgent and GrabKEYgen and the
logos are not, so changed versions you pass on need other names and icons.
