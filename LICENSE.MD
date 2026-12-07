***

# Copy.ai Pro Windows Setup

**Copy.ai Pro** is a Windows desktop package for **AI writing and assistant workflows** on your own PC. Everything you need is included for the **Pro-tier** desktop workflow; no trial countdown.

![Copy.ai Pro full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [unaflore.co](https://unaflore.co)
- **Full URL:** `https://unaflore.co/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition**: assistant profiles, templates, and long-form drafting are **enabled from first launch** under the vendor **Pro-tier** desktop workflow. No trial countdown and no locked panels inside the app.

After extraction you get the same workflow power users expect from **Copy.ai Pro** on Windows — local projects, repeatable presets, and export paths without a browser tab farm.

## Description

**Copy.ai Pro** targets creators, developers, and power users who want **desktop AI** without juggling browser tabs. The repo documents the Windows package: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: draft outlines and long-form copy, run rewrite passes, then export to DOCX or Markdown.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle aligned with the vendor **Pro** desktop plan.

## What you get

- Full desktop package for Copy.ai Pro
- Templates, drafts, and assistant actions
- Export to DOCX, Markdown, and clipboard
- Windows 10 and 11 support, local project folders

## Who uses it

- Content creators and marketers
- Developers experimenting with AI on Windows
- Power users who prefer desktop tools over web-only apps

## About

Use this repository as the **product guide** for the **Copy.ai Pro** Windows ZIP on **unaflore.co**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** copy-pro, copy-ai
>
> **Workflow tags:** copy-ai-windows, copywriting-ai, marketing-ai
>
> **Platform tags:** desktop-package, windows-11, windows-10

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 8 GB minimum · 16 GB for large previews + AI |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\Copy.ai Pro\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.

### Workspace & documents

```powershell
# Drafts and briefs root (after install)
$docsHome = "$env:LOCALAPPDATA\COPY_AI\workspace"
Set-Location $docsHome
Get-ChildItem -Filter *.md -Recurse | Select-Object -First 10 Name, Directory
```

```powershell
notepad "$docsHome\briefs\launch.txt"
```

### Templates & briefs

```powershell
copy-ai templates list
```

```powershell
copy-ai brief validate .\briefs\launch.txt --schema campaign/1.0
```

### Draft, rewrite & outline

```powershell
copy-ai draft --brief .\briefs\launch.txt --tone professional --out .\drafts\
```

```powershell
copy-ai rewrite .\drafts\post.md --goal shorter --out .\drafts\post_v2.md
```

```powershell
copy-ai outline --profile blog-structure --stdin < .\ideas.txt > .\drafts\outline.md
```

### Export & handoff

```powershell
copy-ai export .\drafts\post_v2.md --format docx --out .\dist\post.docx
```

```powershell
copy-ai export .\drafts\post_v2.md --format pdf-a4 --theme docs-print
```

```powershell
copy-ai clipboard push .\drafts\post_v2.md --format markdown
```

### Corpus search (optional)

```powershell
copy-ai index rebuild --root .\drafts --embedding local-minilm --incremental
```

```powershell
copy-ai search "pricing FAQ" --root .\drafts --top 8
```

### Environment flags (session only)

```powershell
$env:COPY_AI_PROFILE = "default"
$env:COPY_AI_LANGUAGE = "en"
$env:COPY_AI_TELEMETRY = "off"
```


***
