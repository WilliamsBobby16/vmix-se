<h1 align="center">Vmix Se - Live Video Switcher and Stream Mixer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Vmix Se - live production switcher, multi-camera mixing, audio mixer, streaming encoder</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vmix Se on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Download</h2>
​
<p align="center">
  <a href="https://williamsbobby16.github.io/vmix-se/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added NDI 6 input support with source discovery in the Add Input dialog.
* Fixed an audio drift issue that appeared after two or more hours of continuous streaming.
* Improved GPU compositor throughput, reducing render latency on multi-layer scenes by roughly 15 percent.
* Removed the legacy DirectShow capture path from the Inputs menu in favor of the Media Foundation path.
* Updated the bundled FFmpeg runtime to 7.1 and refreshed the hardware encoder presets for NVENC and QSV.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | NDI 6 inputs, audio drift fix, new encoder presets |
| 2026.1 | 2026-01-22 | Multi-layer scene undo, SRT output tuning |
| 2025.4 | 2025-11-06 | Playlist media playback, GPU stats overlay |
| 2025.3 | 2025-09-15 | Hotkey remapping dialog, crash recovery |
| 2025.2 | 2025-07-30 | Virtual output resizing, XML preset import fixes |

## Core features
​
* Mix multiple cameras, clips and NDI sources into a single program output.
* Switch between inputs with transitions, overlays and a preview/program layout.
* Route and adjust audio per input with a built-in mixer, faders and solo/mute controls.
* Add titles, lower thirds and logos as GPU-composited overlay layers.
* Stream or record through RTMP, SRT and local file outputs with hardware encoding.
* Save and recall full production setups as XML presets.
* Bind switching, overlay and audio actions to keyboard hotkeys or MIDI controllers.
* Monitor output with scopes, audio meters and multi-view layouts.

## Migration from previous versions

Vmix Se 2026.2 reads project files and XML presets saved by 2025.x releases, so existing scenes and input lists load without conversion. The one breaking change is the removal of the DirectShow capture input: any project that references a DirectShow source now shows a placeholder input until you re-add it as a Media Foundation device. Legacy hotkey bindings are still read from the old settings folder but are no longer written back to it, and the audio routing for virtual outputs moved from the stream settings panel to the Audio Mixer.

To upgrade, exit Vmix Se and copy your settings directory from `%APPDATA%\VmixSe` to a backup location before running the 2026.2 installer. After the install, open Settings, then Project Files, and use Import Presets to load your backed-up XML files. Re-assign any DirectShow inputs, confirm virtual output audio routing in the Audio Mixer, then save the project once so it is written in the new format.

## FAQ

### Can I run Vmix Se with more than one NDI source at the same time?

Yes. Each NDI source is added as its own input, and the compositor handles several simultaneous NDI feeds on the same program output as long as your GPU and network keep up.

### Where do hotkey and MIDI mappings live after the update?

They are stored in the settings folder under `%APPDATA%\VmixSe\bindings` and can be exported or re-imported from the Hotkeys dialog.

### Does the SRT output support caller and listener modes?
​
Both modes are available in the Stream settings panel, with passphrase and latency fields for each output you configure.

### Can I roll back to a 2025.x release after saving in 2026.2?

No. Projects saved in 2026.2 use the updated project format and will not open in 2025.x, so keep a pre-upgrade backup if you may need to revert.

## Notes

Vmix Se is an independent Windows application and is not affiliated with, endorsed by, or sponsored by StudioCoast Pty Ltd. vMix is a trademark of its respective owner. Product names and screen references are used for identification only.

<!-- m:f1a4373d10 -->

