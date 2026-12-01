# Zouaouid MediaForge

**Zouaouid MediaForge** is a Windows converter for the files people actually deal with: pictures, icons, PDFs, Word documents, video and audio. One window, three tool categories, and everything processed on your own PC — no upload, no account, no cloud service.

It is built for the small jobs that normally need four or five different websites: turning a PNG into a multi-size `.ico`, exporting a PDF page as a picture, rescuing a document into Word, or making a video smaller for a phone. Pick a category, drop the file, choose the output and press the button.

---

## What it converts

### Images and ICO
| Read | Write |
|---|---|
| PNG, JPG/JPEG, BMP, GIF, TIFF/TIF, ICO | PNG, JPG, BMP, GIF, TIFF, ICO |
| WEBP, AVIF, HEIC when the matching Windows codec is installed | WEBP when an encoder is available |

- **Multi-size ICO output** — tick any of 16, 24, 32, 48, 64, 128 and 256 px and the icon carries only the layers you chose.
- **Resize** by exact width and height, by percentage, fit inside a box, or fill and crop.
- **Never enlarge** guard, so a small picture is not blown up by accident.
- **Resampling** choice: nearest neighbour, bilinear, bicubic or high quality.
- **Transparency** is preserved by default, or flattened onto a colour you pick.
- **Quality** slider for JPG and WEBP.
- **Preview** of the picture before you save.

### Documents
| Tool | Result |
|---|---|
| PDF to images | One PNG or JPG per page, at 72, 96, 150, 200 or 300 DPI |
| PDF to Word | An editable `.docx` rebuilt from the PDF's paragraphs, tables, fonts, colours and right-to-left text |
| Word to PDF | `.docx` to PDF, with full layout when Microsoft Word is installed |
| Extract PDF pages | A new PDF containing only the pages you list, content unchanged |
| PDF to text | The selected pages as a plain UTF-8 text file |

- **Page ranges** accept `1-5`, `1,3,8` or a mix, and an empty box means every page.
- The **first PDF page** is rendered as a preview, and a Word file shows its opening text.

### Video and audio
| Tool | Result |
|---|---|
| Convert video | MP4, MKV, WEBM or MOV, with High, Balanced or Small quality |
| Extract audio | MP3, M4A or WAV from the first audio track |

- Reads MP4, MKV, MOV, AVI, WEBM, M4V, WMV, FLV, MPG/MPEG, TS, MTS, M2TS, 3GP and OGV.
- The bitrate is scaled to the source resolution, so a 4K file does not get a phone-sized budget.
- **Progress and Cancel** while the conversion runs, plus a preview frame of the source video.
- **FFmpeg is bundled** inside the install folder. Nothing is added to PATH and nothing is installed machine-wide.

---

## Output rules

The same four controls apply to every category:

- **Name template** — `{name}`, `{index}`, `{date}` and `{format}`.
- **Folder** — same folder as the source, a fixed folder you pick, or a subfolder named after the file.
- **If the name exists** — ask me, overwrite, skip, or auto-rename.
- **Open output folder** straight from the app when the job finishes.

---

## Privacy

Files are read and written on this PC. Zouaouid MediaForge does not upload, sync or send your files anywhere, and it does not require an account. The only network traffic is licence verification and, if you ask for it, an update check.

---

## Requirements

- Windows 10 version 2004 (build 19041) or Windows 11.
- .NET 10 Desktop Runtime. The build is framework-dependent; if the runtime is missing, Windows prompts you to install it.
- No administrator rights. The installer is per-user.

Video conversion, PDF rendering and Word export need no extra downloads, because FFmpeg is bundled and PDF handling is part of the app.

---

## Install

[**Download Zouaouid.Tech.msi**](https://github.com/tetteykn/Zouaouid-MediaForge/releases/download/Zouaouid-MediaForge/Zouaouid.Tech.msi) — per-user install, no administrator rights required.

You can also browse the [Releases page](https://github.com/tetteykn/Zouaouid-MediaForge/releases).

Uninstall from Windows **Settings → Apps → Installed apps**. Program files are removed; your settings and activation stay in the registry so a reinstall keeps them.

---

## 💳 Pricing & Trial

- Zouaouid MediaForge includes a **free trial** with full functionality.
- After the trial, a **one-time purchase** activates the app permanently on your device.
- **No subscriptions. No recurring fees.**
- **Online recognition**: if the device is connected and a previous purchase is recognised, the app activates automatically — no key entry required.
- **Offline or server unavailable**: enter your activation key manually. Once activated, the app works fully offline.
- One license is active on one computer at a time, and the license is non-transferable.

---

## Third-party components

Zouaouid MediaForge bundles FFmpeg (LGPL-3.0 build) and uses PDFsharp (MIT), PdfPig (Apache-2.0), DocumentFormat.OpenXml (MIT) and Newtonsoft.Json (MIT). Licence texts, versions and source links are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Microsoft Word is never bundled; when it is installed, the app may use it to export DOCX files to PDF under your own Microsoft licence.

---

## Known limitations

- One file is processed at a time in each tool; there is no batch queue yet.
- AVIF, HEIC and WEBP input depend on the Windows imaging codecs installed on the machine, and WEBP output needs a WEBP encoder.
- PDF to Word rebuilds text, paragraph flow and simple tables. Scanned pages, complex layouts and unusual fonts are simplified.
- Without Microsoft Word installed, Word to PDF keeps text and paragraph flow but simplifies tables, images and right-to-left text.
- Video conversion is a conversion, not an editor: there is no trimming, cutting or timeline.

---

## 📞 Support & Contact

**Email** — zouaouidtech@gmail.com

[![YouTube](https://img.shields.io/badge/YouTube-Demo-red?logo=youtube)](https://www.youtube.com/channel/UCksGhlnuOhirbMzMG3yYJmg)

[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?logo=discord)](https://discord.com/invite/jRnaeTJ)

---

Copyright © 2026 Zouaouid Tech. All rights reserved. See [LICENSE.md](LICENSE.md).
