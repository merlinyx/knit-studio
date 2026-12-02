# Knit Studio

Turn a black-and-white drawing into knitting-machine files (`.k` knitout and
Shima Seiki `.dat`) for **spacer fabric panels** and **wire-knit tubes**.

![Knit Studio](docs/images/overview.png)

> **About this repository.** The Knit Studio app, its packaging, its release
> builds and most of the documentation were written by **Claude** (Anthropic's
> AI model, Claude Opus 5.5) working in Claude Code with Yuxuan Mei. They are
> built on Yuxuan Mei's spacer and tube knitting pipelines
> (`src/spacer_pipeline/`, apart from `recipe.py`, `settings_schema.py`,
> `dat.py` and `studio/`).

## Download

Download the file for your computer from the
[latest release](../../releases/latest):

| Computer | File |
| --- | --- |
| Mac with an Apple chip (M1 or newer) | `Knit-Studio-mac-apple-silicon.dmg` |
| Older Intel Mac | `Knit-Studio-mac-intel.dmg` |
| Windows 10 or 11 | `Knit-Studio-windows.exe` |

**Mac:** open the `.dmg` and drag **Knit Studio** into **Applications**. The
app is not signed with an Apple developer certificate, so the first time you
open it macOS says it "cannot be opened" or "cannot verify the developer":

1. Click **Done** (or **Cancel**).
2. Open **System Settings → Privacy & Security**, scroll down, and click
   **Open Anyway** next to the Knit Studio message. Confirm with your password.

After that it opens normally. If macOS instead says the app "is damaged", open
**Terminal**, run `xattr -cr "/Applications/Knit Studio.app"`, and open the
app again.

**Windows:** double-click `Knit-Studio-windows.exe`. If a blue "Windows
protected your PC" box appears, click **More info → Run anyway**. Windows 11
already has everything the app needs. If no window appears on Windows 10,
install Microsoft's free
[WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
Without it, Knit Studio opens in your web browser instead.

## Use it

Follow the **[step-by-step guide](docs/GUIDE.md)**.

## More

- [For developers](docs/DEVELOPERS.md): install from source, recipes, adding
  settings, building releases
- [Pipeline reference](docs/PIPELINE.md): how the spacer and tube pipelines
  work, and their command-line tools
