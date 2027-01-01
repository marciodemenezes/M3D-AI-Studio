# M.3D AI Studio 1.0 — Componentes de terceiros / Third-party components / Componenti di terzi

**PT** · A licença acadêmica rege os componentes proprietários do M.3D AI Studio. Os componentes de terceiros mantêm suas licenças. A tabela identifica as versões de referência e os canais de acesso ao código. Para o Certifi, abra o link e baixe o arquivo de código-fonte indicado abaixo. Os avisos dos fornecedores acompanham a distribuição Windows na pasta de licenças. Um pacote de origem pode conter módulos opcionais ausentes do executável.

**EN** · The academic license applies to the proprietary components of M.3D AI Studio. Third-party components retain their own licenses. The table identifies reference versions and source locations. For Certifi, follow the link and download the source archive named below. Vendor notices accompany the Windows distribution in the licenses folder. Upstream packages may contain optional modules not included in the executable.

**IT** · La licenza accademica si applica ai componenti proprietari di M.3D AI Studio. I componenti di terzi mantengono le rispettive licenze. La tabella indica le versioni di riferimento e dove reperire il codice sorgente. Per Certifi, segui il collegamento e scarica l’archivio dei sorgenti indicato di seguito. Gli avvisi dei fornitori accompagnano la distribuzione Windows nella cartella delle licenze. I pacchetti originali possono contenere moduli facoltativi non inclusi nell’eseguibile.

## Variante Windows x64 / Windows x64 variant / Variante Windows x64

**PT** · A distribuição Windows não inclui o plug-in de vídeo FFmpeg do OpenCV nem as variantes ASIO do PortAudio. OpenCV Contrib e PortAudio convencional x64 permanecem. Essa exclusão não é uma declaração sobre código estaticamente incorporado a outros produtos. A licença e os avisos do modelo Face Landmarker são separados dos do runtime MediaPipe. Consulte os textos integrais em licenses.

**EN** · The Windows distribution does not ship the OpenCV FFmpeg video plug-in or the ASIO variants of PortAudio. OpenCV Contrib and regular Windows x64 PortAudio are retained. The exclusion is not a statement about code statically incorporated into other products. Face Landmarker model terms are separate from the MediaPipe runtime terms. See the complete notices in licenses.

**IT** · La distribuzione Windows non include il plug-in video FFmpeg di OpenCV né le varianti ASIO di PortAudio. Sono mantenuti OpenCV Contrib e il PortAudio standard per Windows x64. L'esclusione non riguarda eventuale codice incorporato staticamente in altri prodotti. I termini del modello Face Landmarker sono distinti da quelli del runtime MediaPipe. I testi integrali sono nella cartella licenses.

## Certifi · MPL 2.0

- [Código-fonte / Source code / Codice sorgente — certifi-2026.11.20.tar.gz](https://pypi.org/project/certifi/2026.11.20/#files)
- SHA-256 (tar.gz): `af1cb240a8133f105aa52684a3a3258339d7f2fd0bd4e2812698ff5cf5588c4e`
- [Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/)

This package contains a modified version of ca-bundle.crt:

ca-bundle.crt -- Bundle of CA Root Certificates

This is a bundle of X.509 certificates of public Certificate Authorities
(CA). These were automatically extracted from Mozilla's root certificates
file (certdata.txt).  This file can be found in the mozilla source tree:
https://hg.mozilla.org/mozilla-central/file/tip/security/nss/lib/ckfw/builtins/certdata.txt
It contains the certificates in PEM format and therefore
can be directly used with curl / libcurl / php_curl, or with
an Apache+mod_ssl webserver for SSL client authentication.
Just configure this file as the SSLCACertificateFile.#

***** BEGIN LICENSE BLOCK *****
This Source Code Form is subject to the terms of the Mozilla Public License,
v. 2.0. If a copy of the MPL was not distributed with this file, You can obtain
one at http://mozilla.org/MPL/2.0/.

***** END LICENSE BLOCK *****
@(#) $RCSfile: certdata.txt,v $ $Revision: 1.80 $ $Date: 2011/11/03 15:11:58 $


**Runtime/redistributable references:** [Microsoft Visual Studio 2022 REDIST](https://learn.microsoft.com/en-us/visualstudio/releases/2022/redistribution), [Visual Studio 2026 REDIST](https://learn.microsoft.com/en-us/visualstudio/releases/2026/redistribution), [Microsoft runtime downloads](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist). Intel components retain Intel copyright, warranties and other terms set out in their included original documents. The inclusion of supplier references does not imply endorsement.

## Referências / References / Riferimenti

| Componente / Component | Versão / Version / Versione | Projeto, código ou termos / Project, source or terms / Progetto, sorgenti o condizioni |
|---|---|---|
| Jinja2 | 3.1.6 | <https://pypi.org/project/Jinja2/3.1.6/> |
| MarkupSafe | 3.0.4 | <https://pypi.org/project/MarkupSafe/3.0.4/> |
| certifi | 2026.11.20 | <https://pypi.org/project/certifi/2026.11.20/> |
| cffi | 2.1.1 | <https://pypi.org/project/cffi/2.1.1/> |
| contourpy | 1.4.0 | <https://pypi.org/project/contourpy/1.4.0/> |
| cycler | 0.12.1 | <https://pypi.org/project/cycler/0.12.1/> |
| filelock | 4.3.3 | <https://pypi.org/project/filelock/4.3.3/> |
| fonttools | 4.69.1 | <https://pypi.org/project/fonttools/4.69.1/> |
| fsspec | 2026.9.0 | <https://pypi.org/project/fsspec/2026.9.0/> |
| kiwisolver | 1.5.1 | <https://pypi.org/project/kiwisolver/1.5.1/> |
| matplotlib | 3.11.2 | <https://pypi.org/project/matplotlib/3.11.2/> |
| mediapipe | 1.3.0 | <https://pypi.org/project/mediapipe/1.3.0/> |
| mpmath | 1.3.0 | <https://pypi.org/project/mpmath/1.3.0/> |
| networkx | 3.7 | <https://pypi.org/project/networkx/3.7/> |
| numpy | 2.5.5 | <https://pypi.org/project/numpy/2.5.5/> |
| opencv-contrib-python | 5.1.0.95 | <https://pypi.org/project/opencv-contrib-python/5.1.0.95/> |
| packaging | 26.4 | <https://pypi.org/project/packaging/26.4/> |
| pillow | 12.3.0 | <https://pypi.org/project/pillow/12.3.0/> |
| pyinstaller | 6.22.3 | <https://pypi.org/project/pyinstaller/6.22.3/> |
| pyparsing | 3.3.3 | <https://pypi.org/project/pyparsing/3.3.3/> |
| python-dateutil | 4.0.0 | <https://pypi.org/project/python-dateutil/4.0.0/> |
| setuptools | 84.2.1 | <https://pypi.org/project/setuptools/84.2.1/> |
| sounddevice | 0.5.6 | <https://pypi.org/project/sounddevice/0.5.6/> |
| sympy | 1.14.0 | <https://pypi.org/project/sympy/1.14.0/> |
| torch | 2.15.0+cpu | <https://github.com/pytorch/pytorch/tree/v2.15.0> |
| typing_extensions | 4.16.0 | <https://pypi.org/project/typing_extensions/4.16.0/> |
| tzdata | 2026.6 | <https://pypi.org/project/tzdata/2026.6/> |
| vtk | 9.7.2 | <https://pypi.org/project/vtk/9.7.2/> |
| CPython | 3.15.1 | <https://www.python.org/downloads/release/python-3151/> |
| OpenCV | 5.1.0 | <https://github.com/opencv/opencv/tree/5.1.0> |
| OpenBLAS | 0.3.34.237.2 (scipy-openblas64, ILP64) | [Exact Windows wheel and build provenance](https://pypi.org/project/scipy-openblas64/0.3.34.237.2/#files) |
| GNU Fortran runtime | GCC Runtime Library Exception 3.1 | [GCC](https://gcc.gnu.org/git/?p=gcc.git;a=tree;f=libgfortran) · [Exception](https://gcc.gnu.org/onlinedocs/libstdc++/manual/license.html) |
| Microsoft Visual C++ | x64 | <https://learn.microsoft.com/en-us/visualstudio/releases/2026/redistribution> |
| Intel OpenMP | Intel REDIST 2026.2.0.864 (x64) | [Intel NuGet REDIST, package license](https://www.nuget.org/packages/intelopenmp.redist.win/2026.2.0.864/License) |
| Intel oneMKL | 2026.2.0 / build 20260915 | [Notices 2026.2](https://www.intel.com/content/www/us/en/docs/onemkl/developer-reference-c/2026-2/notices-and-disclaimers.html) |
| oneDNN | 3.13.3 · b38f97eb6f2173513112f15a0481750b8a66e901 | [License](https://raw.githubusercontent.com/uxlfoundation/oneDNN/b38f97eb6f2173513112f15a0481750b8a66e901/LICENSE) · [Notices](https://raw.githubusercontent.com/uxlfoundation/oneDNN/b38f97eb6f2173513112f15a0481750b8a66e901/THIRD-PARTY-PROGRAMS) |
| Intel IPPICV/IW (OpenCV) | 2026.1.0 Windows x64 | [Pinned archive and checksum](https://raw.githubusercontent.com/opencv/opencv/5.1.0/3rdparty/ippicv/ippicv.cmake) |
| Google Face Landmarker | float16 v1 | <https://huggingface.co/litert-community/MediaPipe-FaceLandmarker> |
| PortAudio | Windows x64 | <https://www.portaudio.com/license.html> |
| XlsxWriter | 3.3.5 | <https://pypi.org/project/XlsxWriter/3.3.5/> |
| Inno Setup | 7.1.1 | <https://jrsoftware.org/files/is/license.txt> |

**PT** · A tabela não substitui os avisos e os termos integrais aplicáveis aos binários. A versão de cada projeto não identifica necessariamente todos os componentes compilados dentro dele.

**EN** · This table does not replace the full notices and terms applicable to binaries. A project version does not necessarily identify every component compiled into it.

**IT** · La tabella non sostituisce gli avvisi e le condizioni integrali applicabili ai binari. La versione di un progetto non identifica necessariamente tutti i componenti compilati al suo interno.

### XlsxWriter 3.3.5 (bundled source)

BSD 2-Clause License

Copyright (c) 2013-2026, John McNamara <jmcnamara@cpan.org>
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## Avisos adicionais / Additional notices / Note aggiuntive

**PT** — O runtime MediaPipe do Google (1.3.0, revisão dd1d0716a979cc3c94803df6c65c0cde3c53726e) foi adaptado para Windows x64: compilação facial, correções de portabilidade MSVC/LiteRT e ligação ao OpenCV privado 5.1.0 sem FFmpeg. O modelo Google Face Landmarker float16 v1 não foi alterado. As importações PE de 2 módulos NumPy e 230 módulos VTK foram ajustadas no empacotamento para referenciar o runtime oficial pelo nome original; as bibliotecas não foram recompiladas. O plug-in OpenCV FFmpeg avulso e o PortAudio ASIO não são incluídos.

**EN** — Google MediaPipe 1.3.0 (revision dd1d0716a979cc3c94803df6c65c0cde3c53726e) was modified for Windows x64: a facial-only build, MSVC/LiteRT portability changes, and linkage against private OpenCV 5.1.0 built without FFmpeg. The Google Face Landmarker float16 v1 model is unmodified. PE imports in 2 NumPy and 230 VTK modules were adjusted during packaging to resolve the official runtime under its original name; the libraries were not rebuilt. The standalone OpenCV FFmpeg plug-in and PortAudio ASIO are not included.

**IT** — Il runtime Google MediaPipe 1.3.0 (revisione dd1d0716a979cc3c94803df6c65c0cde3c53726e) è stato adattato per Windows x64: compilazione limitata al volto, modifiche di portabilità MSVC/LiteRT e collegamento a OpenCV privato 5.1.0 compilato senza FFmpeg. Il modello Google Face Landmarker float16 v1 è invariato. In fase di pacchettizzazione, le importazioni PE di 2 moduli NumPy e 230 moduli VTK sono state adattate al nome originale del runtime ufficiale; le librerie non sono state ricompilate. Il plug-in OpenCV FFmpeg separato e PortAudio ASIO non sono inclusi.

- Google Face Landmarker float16 v1: SHA-256 64184E229B263107BC2B804C6625DB1341FF2BB731874B0BCC2FE6544E0BC9FF. Apache-2.0; see separate model attribution in licenses/reviewed.
- Upstream [MediaPipe source](https://github.com/google-ai-edge/mediapipe/tree/dd1d0716a979cc3c94803df6c65c0cde3c53726e), [OpenCV 5.1.0 source](https://github.com/opencv/opencv/tree/5.1.0) and ZIP-independent vendor license texts are preserved separately. The inclusion of notices does not imply vendor endorsement.
- [Microsoft Visual Studio Community 2026 terms](https://visualstudio.microsoft.com/license-terms/vs2026-ga-community/), [Microsoft REDIST 2026](https://learn.microsoft.com/en-us/visualstudio/releases/2026/redistribution), [deployment guide](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files). The app-local Microsoft VC145.CRT x64 runtime consists of original files from the stable Community REDIST folder, version 14.52.37029.0, including CONCRT140.dll (SHA-256 8EFDA0374A4B4DF975FEEEFBEA3D86CAFDD36802A0144C3D261295BD268071C7, Microsoft Authenticode Valid in QA). No runtime DLL modification, standalone redistribution grant, or endorsement is implied. See licenses/reviewed/MICROSOFT_VISUAL_CPP_RUNTIME.txt.

## Eigen - complementary exact source for the QA14 build (MPL 2.0)
Both Eigen origins recorded by the facial QA14 configured build are provided by the original publisher. Recipients can obtain the corresponding source of these third-party components from the exact version links (no proprietary M.3D source is required):
- https://gitlab.com/libeigen/eigen/-/archive/ea13a98decd497a8c5588fb5de71b57bcf10d864/eigen-ea13a98decd497a8c5588fb5de71b57bcf10d864.tar.gz — SHA-256 35C6126E246585D9CF6600B65471582C2701AAE64B784A6FD19168A90CFC841E.
- https://gitlab.com/libeigen/eigen/-/archive/dcbaf2d608f306450f1e74949eb87e9a22a7ef4b/eigen-dcbaf2d608f306450f1e74949eb87e9a22a7ef4b.tar.gz — SHA-256 A71517B3815984C1A8174DB1EBC58A17D4F5C23C06E377BBC4A5DFC85855A516.
License: https://www.mozilla.org/en-US/MPL/2.0/.
