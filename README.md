[![M.3D AI Studio — illustration of a synthetic facial mesh](M3D_Social.jpg)](https://zenodo.org/records/25390359)

# M.3D AI Studio

**AI-Assisted 3D Facial Landmark Detection, Anthropometry and Morphometric Analysis**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25390359.svg)](https://doi.org/10.5281/zenodo.25390359)  **[Download v1.0 for Windows x64](https://github.com/marciodemenezes/M3D-AI-Studio/releases/tag/v1.0)** · [Zenodo archive](https://zenodo.org/records/25390359#files)

[English](GUIDE.md#en) · [Português](GUIDE.md#pt) · [Italiano](GUIDE.md#it) · [Manuals](#manuals) · [Cite this software](#cite-version-10)

M.3D AI Studio helps researchers identify anatomical landmarks on 3D facial scans, review their locations on the surface and measure distances, angles and surface areas. You can also train a model locally using your own annotated scans and landmark protocol.

**Free for non-commercial academic research** under the [academic license](LICENCA_EN.txt). The Windows installer includes Python and CPU dependencies. Core analysis works offline. Optional NVIDIA GPU acceleration requires an initial download.

## Get started

1. Open the [v1.0 release](https://github.com/marciodemenezes/M3D-AI-Studio/releases/tag/v1.0). Under **Assets**, choose **`M3D_AI_Studio_V1.0_Setup.exe`**. The automatically generated source archives do not install the application.
2. Review the license and verify the checksum below. The installer is unsigned.
3. Install the application with separate folders for the program and your research data. Back up existing data before reinstalling.
4. Open a TOM, OBJ or STL file. Place landmarks manually or inspect the suggested positions on the 3D surface before measuring.

<details>
<summary>Verify the Windows installer · SHA-256 · Build R14.6</summary>

Run this command in PowerShell from the download folder and compare the result with the value below.

```powershell
Get-FileHash -Algorithm SHA256 -Path .\M3D_AI_Studio_V1.0_Setup.exe
```

`713FC53182CB0092CFA80C9D21D41D4C9CA7DF2363493CAB21F2C0AA656B795E`

</details>

## Research workflow

| Step | What you can do |
| --- | --- |
| Identify landmarks | Use MediaPipe with optional experimental calibration, detect physical markers on textured faces, apply a locally trained model or mark points manually. |
| Review in 3D | Inspect each point on the mesh and adjust its position before saving the review. |
| Measure | Calculate straight-line distances, three-point angles and surface areas along the mesh. |
| Export | Save results in CSV or Excel format, or generate Lua scripts for compatible software. |

<details>
<summary>Explore three interface examples from the English help guides</summary>

These screenshots show earlier interface layouts. Some labels and the subtitle differ from the current release. The synthetic mesh in the cover illustration is not a measurement result.

### Facial analysis

Select the scan and the analysis method. The preview panels let you compare the initial and reviewed results.

![Facial analysis workspace with file selection and preview panels](analysis26.png)

### Measurements

Select a distance, an angle or a surface area and review the measurement list.

![Measurement controls for distances, angles and surface areas](measure262.png)

### Model training

Choose a dataset and a landmark protocol before setting the training parameters.

![Training workspace showing dataset and protocol selection](train26.png)

</details>

**Research limitations.** Verify landmark positions manually. When evaluating a trained model, keep all scans of each participant in the same data split and test on independent participants. The software has not been validated for autonomous clinical diagnosis.

## Manuals

| Language | Quick start | PDF | License |
| --- | --- | --- | --- |
| English | [First analysis](GUIDE.md#en) | [User manual](M3D_AI_Studio_Manual_EN.pdf) | [Terms](LICENCA_EN.txt) |
| Português | [Primeira análise](GUIDE.md#pt) | [Manual do usuário](M3D_AI_Studio_Manual_PT.pdf) | [Licença](LICENCA_PT.txt) |
| Italiano | [Prima analisi](GUIDE.md#it) | [Manuale utente](M3D_AI_Studio_Manual_IT.pdf) | [Licenza](LICENCA_IT.txt) |

[Scientific description](M3D_AI_STUDIO_SCIENTIFIC_DESCRIPTION_PT_EN_IT.md) · [Release notes](CHANGELOG.md)

## Feedback

Use **Send Feedback** in the application to report an issue. Include the build, Windows version and steps to reproduce it. Keep facial scans, names, file paths and participant identifiers out of reports and public posts.

## Cite version 1.0

Menezes, M. de. (2027). *M.3D AI Studio: AI-Assisted 3D Facial Landmark Detection, Anthropometry and Morphometric Analysis* (Version 1.0) [Computer software]. Zenodo. [https://doi.org/10.5281/zenodo.25390359](https://doi.org/10.5281/zenodo.25390359)

**Márcio de Menezes** · Universidade do Estado do Amazonas (UEA), Brazil

## License and distribution

M.3D AI Studio is proprietary software available free of charge for non-commercial academic research under the [academic license](LICENSE_ACADEMICA_NAO_COMERCIAL.txt). The application source code is private. The Eigen source archives in this repository accompany the third-party notices.

[Copyright](COPYRIGHT.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Source availability](THIRD_PARTY_SOURCES.md) · [Third-party licenses](THIRD_PARTY_LICENSES.zip)
