# Civitai Grabber

A small program that downloads Civitai models (LoRA, checkpoints) together with their example images/videos and
generation metadata, and writes a description file (`dscr.txt`) next to the model. An optional browser extension
("bridge") adds pages to the download list in two clicks and reads pages that need your login.

Made first of all for the author's own workflow and shared as-is: you are welcome to test and use it freely.

> **Unofficial.** Not affiliated with, endorsed by or connected to Civitai. Please use it moderately and respect the
> site's terms and the rights of model authors.

**Status: public beta.** The latest version is on the [Releases](../../releases) page. Bug reports are welcome.

<img width="767" height="729" alt="Civitai Grabber 054" src="https://github.com/user-attachments/assets/4e5d49d9-c779-41e9-a2fd-240222841ba2" />


## What it does

- **Downloads** a model file, its examples and gallery images with metadata, and a description file. Every link in the
  table is a job of its own with its own folder, prefix and counts; **Hold** pauses chosen links, also during a run.
- **Checks a link when you add it:** paid or early-access models, models only for generation on the site, deleted or
  hidden ones, models already downloaded, a folder that holds another model. Nothing is created for what cannot be
  downloaded.
- **Translates text that is not in English** (off by default, see below).
- **Converts images:** WebP to JPG, or *All to PNG (with tags)*: JPG and WebP become PNG, and every PNG gets the
  generation data of the image (A1111 `parameters`, or the ComfyUI graph) so that other programs can read the prompt.
- **Cleans descriptions:** optionally removes the Chinese (Russian, ...) duplicates that sit beside the English text.

Every option has a tooltip. Rarely changed options are in **Setup** (the gear button).


## Translation

Setup, *Text in another language*: **Leave as is** (default), **Ask** (one question per model) or **Translate**.

- **Prompts** of the examples and gallery images, positive and negative. `<lora:...>`, `BREAK`, weights and the model's
  trigger words stay as they are. The original text is not kept.
- **A description with no English** is translated line by line (if it has English, nothing is translated).
- **A name only in another language** gets the English version in front of the original, as mixed names usually are:
  `Purple Spirit-紫灵`, for the folder and the model file. A name that has an English word in it is left alone.
- The free web translators Google, Bing and Yandex are used, one after another; no keys are needed.

<img width="738" height="729" alt="CG_054_SETUP" src="https://github.com/user-attachments/assets/6eee9b89-aefb-4605-84fc-48d06d06baa8" />

## What you need

- Windows 10/11 and [Python](https://www.python.org/downloads/) 3.8 or newer (the installer from python.org includes
  Tkinter). Optional: `py -m pip install pillow` for image conversion.
- A Civitai account: **sign in with it** (recommended) or paste an **API token** (account settings -> API keys). If you are
  signed in, the sign-in is used and the token is ignored.

## Quick start

1. Put `civitai_grabber.pyw` from the latest [Release](../../releases) in a folder of its own (settings and log are
   kept next to it) and double-click it.
2. Tick **Connect via Sign-in** and allow the access in the browser tab (or paste an API token in Setup, tab
   *Connection*, and tick **Connect via API**).
3. Choose the output folder, paste Civitai links (`.../models/ID?modelVersionId=ID` or single `.../images/ID`) and
   press **START**.

## Browser bridge (optional, recommended)

Some metadata and the gallery images can only be read through your own browser session; the bridge does that. Right-click
a link or page -> *Add ... to Civitai Grabber list*, or use the toolbar button. It can also close the tab of a finished
link and, if you choose, set the like and the notification bell of a model page.

- **Firefox 140+:** install [Civitai Grabber Bridge](https://addons.mozilla.org/firefox/addon/civitai-grabber-bridge/)
  from Firefox Add-ons (it updates itself).
- **Chrome / Edge / Brave:** unpack the Chromium zip from the Release, open `chrome://extensions`, turn on *Developer
  mode*, *Load unpacked*, select the folder. To update, replace the files and press reload on the extension's card.

<img width="282" height="388" alt="Bridge 018" src="https://github.com/user-attachments/assets/f0302d26-52d2-487a-8c51-d9dd76a2e847" />


## Privacy

Settings stay on your computer. The API token or sign-in is sent only to Civitai and never written to the log; both are kept
in plain text in the program's folder, so do not share those files. No
analytics, no telemetry. Other requests: the update check (github.com, can be switched off), a short network check after
a failed request, and - only if you switch translation on - the texts to translate (prompts, descriptions, names) go to
Google, Bing or Yandex. The extension talks only to the program on your own computer.

## Known limits

- Paid models you have not bought cannot be downloaded; the program warns beforehand.
- Windows paths over 260 characters are not handled. Linux and macOS are untested.

## Bug reports

Open an **Issue** with `civitai_grabber.log` (look through it first: it contains your folder paths, no tokens), the
program version (in the window title) and what you expected. The `DIAG:` lines of the log help most.

## Credits and license

Idea, specification, interface design and testing: the project author. Code written with the help of Claude (Anthropic)
under the author's direction. MIT - see `LICENSE`.
