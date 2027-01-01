# M.3D AI Studio

**AI-Assisted 3D Facial Landmark Detection, Anthropometry and Morphometric Analysis**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25390359.svg)](https://doi.org/10.5281/zenodo.25390359)

**[Download version 1.0 from Zenodo](https://zenodo.org/records/25390359#files)** · [English](GUIDE.md#en) · [Português](GUIDE.md#pt) · [Italiano](GUIDE.md#it)

M.3D AI Studio helps researchers locate anatomical landmarks on 3D facial scans, check their positions on the mesh and measure distances, angles and surface areas. Core analysis and model training run locally on Windows x64.

## Get started

1. Open the [Zenodo file list](https://zenodo.org/records/25390359#files) and download `M3D_AI_Studio_V1.0_Setup.exe`. The installer includes Python and CPU dependencies.
2. Check the [academic license](LICENCA_EN.txt) and verify the installer checksum below. The installer is unsigned.
3. Install the application and choose separate folders for the program and your research data.
4. Open a TOM, OBJ or STL surface. Place landmarks manually or review the suggested points in 3D before measuring.

<details>
<summary>Verify the Windows installer · SHA-256 · Build R14.6</summary>

Run this command in PowerShell from the download folder and compare the result with the value below.

```powershell
Get-FileHash -Algorithm SHA256 -Path .\M3D_AI_Studio_V1.0_Setup.exe
```

`713FC53182CB0092CFA80C9D21D41D4C9CA7DF2363493CAB21F2C0AA656B795E`

</details>

## Research workflow

| Task | Tools |
| --- | --- |
| Identify landmarks | MediaPipe, detection of physical markers on textured scans, locally trained models or manual placement |
| Review and measure | Interactive 3D editing, Euclidean distances, angles and surface areas on the mesh |
| Train a model | Custom landmark protocols and locally annotated datasets |
| Export results | CSV, Excel and Lua scripts for compatible software |

**Research use only.** Verify landmark positions manually and evaluate model performance on independent participants. The software has not been validated for autonomous clinical diagnosis.

## Manuals

| Language | Quick start | PDF | License |
| --- | --- | --- | --- |
| English | [First analysis](GUIDE.md#en) | [User manual](M3D_AI_Studio_Manual_EN.pdf) | [Terms](LICENCA_EN.txt) |
| Português | [Primeira análise](GUIDE.md#pt) | [Manual do usuário](M3D_AI_Studio_Manual_PT.pdf) | [Licença](LICENCA_PT.txt) |
| Italiano | [Prima analisi](GUIDE.md#it) | [Manuale utente](M3D_AI_Studio_Manual_IT.pdf) | [Licenza](LICENCA_IT.txt) |

[Scientific description](M3D_AI_STUDIO_SCIENTIFIC_DESCRIPTION_PT_EN_IT.md) · [Release notes](CHANGELOG.md)

## Cite version 1.0

Menezes, M. de. (2027). *M.3D AI Studio: AI-Assisted 3D Facial Landmark Detection, Anthropometry and Morphometric Analysis* (Version 1.0) [Computer software]. Zenodo. [https://doi.org/10.5281/zenodo.25390359](https://doi.org/10.5281/zenodo.25390359)

**Márcio de Menezes** · Universidade do Estado do Amazonas (UEA), Brazil

## License and distribution

M.3D AI Studio is proprietary software available free of charge for non-commercial academic research under the [academic license](LICENSE_ACADEMICA_NAO_COMERCIAL.txt). The application source code is private. The Eigen source archives in this repository accompany the third-party notices.

[Copyright](COPYRIGHT.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Source availability](THIRD_PARTY_SOURCES.md) · [Third-party licenses](THIRD_PARTY_LICENSES.zip)
