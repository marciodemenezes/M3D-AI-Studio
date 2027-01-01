# Third-party source availability / Fontes de terceiros / Sorgenti di terze parti

The M.3D AI Studio application is proprietary academic/non-commercial research software. This document concerns third-party components only; their own licenses and notices remain applicable. See THIRD_PARTY_NOTICES.md and THIRD_PARTY_LICENSES.zip.

## MPL-2.0 covered source
The two exact upstream Eigen archives used by the facial MediaPipe build accompany this release; original links and hashes:
- Eigen ea13a98decd497a8c5588fb5de71b57bcf10d864: https://gitlab.com/libeigen/eigen/-/archive/ea13a98decd497a8c5588fb5de71b57bcf10d864/eigen-ea13a98decd497a8c5588fb5de71b57bcf10d864.tar.gz — SHA-256 35C6126E246585D9CF6600B65471582C2701AAE64B784A6FD19168A90CFC841E.
- Eigen dcbaf2d608f306450f1e74949eb87e9a22a7ef4b: https://gitlab.com/libeigen/eigen/-/archive/dcbaf2d608f306450f1e74949eb87e9a22a7ef4b/eigen-dcbaf2d608f306450f1e74949eb87e9a22a7ef4b.tar.gz — SHA-256 A71517B3815984C1A8174DB1EBC58A17D4F5C23C06E377BBC4A5DFC85855A516.
- Certifi 2026.11.20 source: https://files.pythonhosted.org/packages/51/33/4cd27639502f010084bcef7a2036391dd637439901341ce1a530f36f6e51/certifi-2026.11.20.tar.gz — SHA-256 AF1CB240A8133F105AA52684A3A3258339D7F2FD0BD4E2812698FF5CF5588C4E.
- MPL 2.0: https://www.mozilla.org/en-US/MPL/2.0/

## Upstream sources and build references
- Google MediaPipe 1.3.0 source (facial-only modified build): https://github.com/google-ai-edge/mediapipe/tree/dd1d0716a979cc3c94803df6c65c0cde3c53726e
- OpenCV 5.1.0: https://github.com/opencv/opencv/tree/5.1.0 ; OpenCV Contrib: https://github.com/opencv/opencv_contrib/tree/5.1.0
- Public Google Face Landmarker float16 v1 model: https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
- PyTorch 2.15.0: https://github.com/pytorch/pytorch/tree/v2.15.0
- NumPy 2.5.5: https://pypi.org/project/numpy/2.5.5/ ; VTK 9.7.2: https://pypi.org/project/vtk/9.7.2/
- SciPy OpenBLAS ILP64 0.3.34.237.2: https://pypi.org/project/scipy-openblas64/0.3.34.237.2/ ; exact build recipe: https://github.com/MacPython/openblas-libs/tree/596ed7c42625e6a85b03cd1112b019d2e4c4b350
- Intel OpenMP REDIST 2026.2.0.864: https://www.nuget.org/packages/intelopenmp.redist.win/2026.2.0.864/License ; Intel oneMKL 2026.2 notices: https://www.intel.com/content/www/us/en/docs/onemkl/developer-reference-c/2026-2/notices-and-disclaimers.html ; oneDNN 3.13.3: https://github.com/uxlfoundation/oneDNN/tree/b38f97eb6f2173513112f15a0481750b8a66e901
- Microsoft Visual Studio Community 2026 terms and permitted redistributables: https://visualstudio.microsoft.com/license-terms/vs2026-ga-community/ ; https://learn.microsoft.com/en-us/visualstudio/releases/2026/redistribution

The standalone OpenCV FFmpeg plugin and the PortAudio ASIO libraries are not distributed. The facial MediaPipe runtime is linked against a private FFmpeg-disabled OpenCV build. See the accompanying notices for the changes made to the MediaPipe runtime, the NumPy / VTK PE imports, and the original Microsoft redistributables.

PT: As fontes Eigen e Certifi referidas acima estão disponíveis nas versões exatas. Consulte os avisos de terceiros; a licença do M.3D não limita os direitos conferidos pelas licenças de terceiros.

IT: Le sorgenti Eigen e Certifi sopracitate sono disponibili nelle versioni esatte. Consultare le note di terzi; la licenza M.3D non limita i diritti concessi dalle licenze dei componenti di terzi.

