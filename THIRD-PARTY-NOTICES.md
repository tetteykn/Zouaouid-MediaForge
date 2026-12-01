# Third-party notices

Zouaouid MediaForge uses the following third-party components. Their licences are
recorded here before any build that ships with them.

## PDFsharp-GDI 6.2.4

- Project: https://github.com/empira/PDFsharp
- Licence: MIT
- Licence text: https://licenses.nuget.org/MIT
- Use: creating, merging, splitting and importing PDF pages; drawing text into PDF.

## PdfPig 0.1.16

- Project: https://github.com/UglyToad/PdfPig
- Licence: Apache-2.0
- Licence text: https://licenses.nuget.org/Apache-2.0
- Use: reading PDF text and page content.

## DocumentFormat.OpenXml 3.3.0

- Project: https://github.com/dotnet/Open-XML-SDK
- Licence: MIT
- Licence text: https://licenses.nuget.org/MIT
- Use: reading and writing Word (.docx) documents.

## Windows.Data.Pdf (operating system API)

- Part of Windows 10/11, accessed through the Windows SDK projections.
- Not redistributed with the application.
- Use: rendering PDF pages for previews and PDF-to-image conversion.

## Microsoft Word (optional, not redistributed)

- Not bundled with the application.
- When a licensed Microsoft Word installation is present, the app can use it through
  COM automation to export DOCX files to PDF with full layout, table, font and
  right-to-left fidelity.
- When Word is not available, the built-in text/layout converter is used instead.
- Use of the installed Word copy is governed by the user's own Microsoft licence.

## FFmpeg (bundled executable)

- Bundled at `GUI_App\Tools\ffmpeg\ffmpeg.exe` and copied to `Tools\ffmpeg\` in the
  output folder. Never installed machine-wide.
- Build: BtbN FFmpeg-Builds, `N-129410-g7deb6639f9-20261130`, LGPL-3.0 build
  (`ffmpeg-master-latest-win64-lgpl.zip`).
- Licence: GNU Lesser General Public License, version 3.
- Licence text: `GUI_App\Tools\ffmpeg\LICENSE.txt` (also copied to the output).
- Source and build information: `GUI_App\Tools\ffmpeg\SOURCE.txt`.
- FFmpeg source: https://ffmpeg.org/source.html and https://github.com/BtbN/FFmpeg-Builds
- Use: video/audio conversion and audio extraction.

## Newtonsoft.Json 13.0.3

- Project: https://github.com/JamesNK/Newtonsoft.Json
- Licence: MIT
- Licence text: https://licenses.nuget.org/MIT
- Use: validation/activation responses.
