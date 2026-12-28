# PRISMQ · 24-band dynamic EQ

Control a resonance only when it jumps out. PRISMQ combines a live spectrum with a 24-band equalizer, individual band placement and three processing modes.

[Explore PRISMQ on Truevined](https://www.truevined.com/plugins/prismq)

![PRISMQ equalizer graph with band controls and the frequency spectrum.](https://pub-6083e6c138814c7ab54752ad53b632a6.r2.dev/prismq/main-4f2a206cef4d.png)

## Listen and browse sound packs

[Listen to PRISMQ on Truevined](https://www.truevined.com/plugins/prismq#plugin-demos) · [Browse sound packs](https://www.truevined.com/plugins/prismq#plugin-packs)

Audio previews are public. Downloading full WAV and SFZ archives requires a qualifying plugin purchase.

[Download the Windows x64 setup · 1.2.10](https://github.com/canadianeagle/prismq-updates/releases/download/installer-v1.2.10/PRISMQ-1.2.10-Windows-Setup.exe) for free. An activation code unlocks processing. New licenses are currently unavailable. Check [license availability on Truevined](https://www.truevined.com/plugins/prismq) before installing. The setup is unsigned and Windows may display an unknown publisher warning.

**Setup SHA-256** `62a49735b034e9f55d7c7d0a8c8a5b29a5fa638af1a3304c56d604accdee39c6`

## Catch a harsh syllable

1. Double-click the spectrum to add a **Bell** around 6–8 kHz. Solo the band, sweep to the harsh sound and adjust the width with the scroll wheel.
2. Turn solo off. Leave static gain at 0 dB, set a negative dynamic range and bring the threshold down until **Δ Gain** moves on the consonants.
3. Listen to the full line. The meter should settle back between peaks. Try **Mid** placement for a centered vocal with wide backing parts.

![PRISMQ history panel open beside the equalizer curve.](https://pub-6083e6c138814c7ab54752ad53b632a6.r2.dev/prismq/history-ea183689f618.png)

## Installation and activation

PRISMQ runs as a VST3 plug-in or desktop app on Windows 10 and 11 x64 with Microsoft Edge WebView2. Sign in with the account used for purchase to access owner downloads and activation. When prompted, enter the activation code in the plug-in’s **About** panel.

## Signed updates

[GitHub Releases](https://github.com/canadianeagle/prismq-updates/releases) carries the Ed25519-signed `update-windows-x64.json` manifest. It identifies the version, installer size and SHA-256 checksum. The installer for version 1.2.9 is unsigned. Its manifest records a null publisher certificate fingerprint, so Windows may show an unknown publisher warning. The signed update channel and the public setup use separate release tags. Compare the downloaded setup with the checksum above.

Choose **Watch → Custom → Releases** on GitHub to follow new versions.
