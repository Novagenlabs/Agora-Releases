# Agora for Mac

Agora is a workspace for chat, document review, image editing and business workflows. Run a model on your Mac or connect your own provider account.

## [Download Agora 1.33 for Mac](https://github.com/Novagenlabs/Agora-Releases/releases/download/v1.33-preview.1/Agora-1.33-arm64.dmg)

Developer preview · Build 39 · 29.1 MB · Apple silicon · macOS 15 or later

[Release notes](https://github.com/Novagenlabs/Agora-Releases/releases/tag/v1.33-preview.1) · [SHA-256 checksum](https://github.com/Novagenlabs/Agora-Releases/releases/download/v1.33-preview.1/Agora-1.33-arm64.dmg.sha256)

**Before installing**

This developer preview uses an ad hoc signature and has no Apple notarization. macOS may block it. See [Apple’s guide to opening apps safely](https://support.apple.com/en-us/102445). If your organization requires notarized software, wait for a signed distribution release.

## Install

1. Download `Agora-1.33-arm64.dmg`. If you have an earlier copy open, save your work and quit Agora.
2. Open the disk image and drag **Agora** to **Applications**.
3. Eject the disk image and open **Agora** from Applications.

## Try a first task

Open **More → Examples** and choose a chart or invoice scan to work with sample data. These examples run offline without a model or key.

For chat, open **More → Local models** or choose **Models & API keys** from the gear menu. Press **⌘K** to choose a model beside the prompt. Download local models separately. This preview includes no hosted credits. Providers can bill requests made with your own API key.

## Verify the download

Download the [checksum file](https://github.com/Novagenlabs/Agora-Releases/releases/download/v1.33-preview.1/Agora-1.33-arm64.dmg.sha256) to the same folder as the DMG. In Terminal, open that folder and run the following command.

```sh
shasum -a 256 -c Agora-1.33-arm64.dmg.sha256
```

The expected SHA-256 digest for build 39 is `f4e921d564bba4b581ede05d5ecf816a5b8eda1ac786d5d4e44fe9f6e7831fd5`.

## Updates and notices

Find new builds in [Releases](https://github.com/Novagenlabs/Agora-Releases/releases). Automatic updates are off in this preview. This repository hosts the downloads and [third-party notices](NOTICE.txt). GitHub’s automatic source archives contain only this page and the notice file.
