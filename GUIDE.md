# M.3D AI Studio | 1.0 | Build R14.6

M.3D AI Studio: AI-Assisted 3D Facial Landmark Detection, Anthropometry and Morphometric Analysis

Prof. Dr. Márcio de Menezes · Universidade do Estado do Amazonas (UEA)

[Português (Brasil)](#pt) · [English](#en) · [Italiano](#it)

[Zenodo (DOI)](https://doi.org/10.5281/zenodo.25390359) · [GitHub](https://github.com/marciodemenezes/M3D-AI-Studio)

<a id="pt"></a>

## Português (Brasil)

Software experimental para pesquisa em antropometria facial 3D. Suporta modelos TOM, OBJ e STL; identificação, revisão manual e calibração experimental de landmarks, treinamento local, distâncias, ângulos e áreas sobre a malha. Exporta CSV/Excel e scripts Lua para programas externos compatíveis. Não foi validado para diagnóstico clínico autônomo.

### Instalação

Windows 11 x64 recomendado; Windows 10 x64 a partir da versão 1809 é o limite de instalação declarado, não uma garantia de compatibilidade. CPU com suporte x86-64-v2, driver atualizado compatível com OpenGL 3.2 ou superior e tela 1920 x 1080 recomendada. GPU dedicada não é necessária para execução por CPU.


Estimativas preliminares (não mínimos medidos): 4 núcleos, 8 GB de RAM e SSD com 10 GB livres além dos dados. Recomendação para uso regular: 16 GB de RAM e 20 GB livres. Para treinamento maior, considere 32 GB de RAM e mais SSD. O download CUDA opcional ocupa cerca de 2,1 GB e requer pelo menos 9 GiB livres na unidade de dados locais do Windows. A compatibilidade e o desempenho dependem do hardware, dos drivers e do volume de dados.

[GitHub Releases](https://github.com/marciodemenezes/M3D-AI-Studio/releases) · Distribuição e atualizações

Feche o Studio se estiver aberto. Execute M3D_AI_Studio_V1.0_Setup.exe, leia e aceite os termos apresentados e escolha pastas separadas para programa e dados. Python e runtime CPU estão incluídos; não é necessário baixar componentes para análise local. A aceleração NVIDIA CUDA opcional requer internet no primeiro download (e espaço adicional). Antes de reinstalar, faça backup independente dos dados, protocolos e modelos. Se o instalador detectar versão anterior ou não verificada, desinstale preservando seus dados; selecione novamente a pasta de dados ao instalar. O idioma segue o sistema e é preservado em reinstalações compatíveis.

O instalador não tem assinatura digital. Baixe-o apenas de fontes oficiais do projeto e confira o SHA-256.

### Primeira análise

1. Em **Analisar face**, abra um TOM ou OBJ com textura. Para OBJ, mantenha o MTL e as imagens referenciadas. Confira a escala e a orientação.

2. Selecione MediaPipe, leia as limitações e confirme. Escolha o tipo de face e o protocolo. Execute a análise. Não é preciso treinar um modelo para usar esse método.

3. Salve as coordenadas iniciais. Abra a revisão 3D, corrija os pontos, confirme e salve as coordenadas revisadas em outro arquivo.

4. Em **Medições**, adicione as medidas desejadas e remova as demais. Calcule a lista inteira e salve em Excel ou CSV.

### Área superficial 3D

Marque o contorno em ordem. Para corrigir um ponto, selecione a linha e pressione **Delete**. Arraste com o botão esquerdo para girar ou com o direito para deslocar. Confira a região sombreada, calcule e salve.



### Ajuda e privacidade

Em **Ajuda**, abra os guias locais e o atlas. Use **Enviar feedback** para relatar problemas ou sugerir melhorias. O envio requer internet.

A análise e o treinamento são locais. O registro Clearcut está inativo na compilação facial. Isso não comprova ausência de tráfego de rede. Se o protocolo exigir isolamento de rede, trabalhe offline. Não inclua dados de participantes no feedback.

O instalador preserva um backup do runtime anterior em %LOCALAPPDATA%\M3D_AI_Studio\Backups em reinstalações compatíveis. Não reverta manualmente a pasta do runtime sem conferir a compatibilidade dos dados e o backup; solicite orientação técnica.

[Manual](M3D_AI_Studio_Manual_PT.pdf) · [Licença](LICENSE_ACADEMICA_NAO_COMERCIAL.txt) · [Descrição científica](M3D_AI_STUDIO_SCIENTIFIC_DESCRIPTION_PT_EN_IT.md) · [Histórico](CHANGELOG.md) · [Citação](CITATION.cff)

### Como citar

Ao usar o programa, cite a versão 1.0 pelo DOI abaixo.

Menezes, M. de. (2027). *M.3D AI Studio: AI-Assisted 3D Facial Landmark Detection, Anthropometry and Morphometric Analysis* (Version 1.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25390359

---

<a id="en"></a>

## English

Experimental research software for 3D facial anthropometry. Supports TOM, OBJ and STL models; landmark detection, manual review and experimental calibration; local training; distances, angles and surface areas on the mesh. Exports CSV/Excel and Lua scripts for compatible external software. It is not validated for autonomous clinical diagnosis.

### Installation

Windows 11 x64 recommended; Windows 10 x64 version 1809 or later is the declared installer limit, not a compatibility guarantee. An x86-64-v2 capable CPU and up-to-date OpenGL 3.2 or newer graphics driver are required; 1920 x 1080 display recommended. Allow 16 GB RAM and 20 GB free SSD space plus room for data. A dedicated GPU is not required for CPU operation.


Preliminary estimates (not measured minima): 4 CPU cores, 8 GB RAM, and 10 GB free SSD space beyond data. Recommended regular use: 16 GB RAM and 20 GB free. For larger training, consider 32 GB RAM and additional SSD space. The optional CUDA download is about 2.1 GB and requires at least 9 GiB free on the Windows local application data volume. Compatibility and performance depend on hardware, drivers and data volume.

[GitHub Releases](https://github.com/marciodemenezes/M3D-AI-Studio/releases) · Downloads and updates

Close Studio if open. Run M3D_AI_Studio_V1.0_Setup.exe, read and accept the terms, and choose separate program/data folders. Python and the CPU runtime are included; local analysis requires no further downloads. Optional NVIDIA CUDA acceleration requires internet for the first download and additional space. Back up your data, protocols and models independently before reinstalling. If Setup detects an older or unverified runtime, uninstall keeping your data, then select that data folder again in Setup. Setup follows the system language and retains it on compatible reinstalls.

The installer is not digitally signed. Obtain it only from the official project sources and verify its SHA-256.

### First analysis

1. In **Facial Analysis**, open a textured TOM or OBJ. For OBJ files, keep the MTL file and linked images together. Check scale and orientation.

2. Select MediaPipe, read the limitations, and confirm. Choose the face type and protocol. Run the analysis. This method requires no model training.

3. Save the initial coordinates. Open 3D review, correct the landmarks, confirm, and save the reviewed coordinates separately.

4. In **Measurements**, add the measurements you need and remove the rest. Calculate the entire list and save as Excel or CSV.

### 3D surface area

Mark the boundary in order. To remove a point, select its row and press **Delete**. Left-drag to rotate or right-drag to pan. Check the shaded region, calculate the area, and save.



### Help and privacy

Open **Help** for offline guides and the atlas. Use **Send Feedback** to report a problem or suggest an improvement. Sending feedback requires internet access.

Analysis and training run locally. Clearcut logging is disabled in the face-only build. This does not establish that there is no network traffic. Work offline if your protocol requires network isolation. Do not include participant data in feedback.

On compatible reinstalls, Setup keeps a backup of the preceding runtime under %LOCALAPPDATA%\M3D_AI_Studio\Backups. Do not manually restore a runtime without checking backup and data compatibility; seek technical guidance.

[User manual](M3D_AI_Studio_Manual_EN.pdf) · [License](LICENSE_ACADEMICA_NAO_COMERCIAL.txt) · [Scientific description](M3D_AI_STUDIO_SCIENTIFIC_DESCRIPTION_PT_EN_IT.md) · [Release notes](CHANGELOG.md) · [Citation](CITATION.cff)

### How to cite

If you use this software, please cite version 1.0 using the DOI below.

Menezes, M. de. (2027). *M.3D AI Studio: AI-Assisted 3D Facial Landmark Detection, Anthropometry and Morphometric Analysis* (Version 1.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25390359

---

<a id="it"></a>

## Italiano

Software sperimentale per la ricerca in antropometria facciale 3D. Supporta modelli TOM, OBJ e STL; individuazione, revisione manuale e calibrazione sperimentale dei punti di repere; addestramento locale; distanze, angoli e aree superficiali sulla mesh. Esporta CSV/Excel e script Lua per software esterni compatibili. Non è validato per la diagnosi clinica autonoma.

### Installazione

Windows 11 x64 consigliato; Windows 10 x64 dalla versione 1809 è il limite dichiarato del programma di installazione, non una garanzia di compatibilità. CPU x86-64-v2, driver grafico aggiornato con OpenGL 3.2 o superiore; schermo 1920 x 1080 consigliato. Non serve una GPU dedicata per l’elaborazione su CPU.


Stime preliminari (non requisiti minimi misurati): 4 core, 8 GB RAM e 10 GB liberi su SSD oltre ai dati. Uso ordinario consigliato: 16 GB RAM e 20 GB liberi. Per addestramenti più grandi, considera 32 GB RAM e più spazio SSD. Il download CUDA facoltativo è di circa 2,1 GB e richiede almeno 9 GiB liberi sull’unità dati locale di Windows. Compatibilità e prestazioni dipendono da hardware, driver e volume dei dati.

[GitHub Releases](https://github.com/marciodemenezes/M3D-AI-Studio/releases) · Download e aggiornamenti

Chiudi Studio se aperto. Esegui M3D_AI_Studio_V1.0_Setup.exe, leggi e accetta i termini e scegli cartelle separate per programma e dati. Python e il runtime CPU sono inclusi; l’analisi locale non richiede altri download. L’accelerazione NVIDIA CUDA opzionale richiede internet al primo download e spazio aggiuntivo. Esegui un backup separato di dati, protocolli e modelli. Se il programma di installazione trova una versione precedente o non verificata, disinstalla conservando i dati e seleziona nuovamente la cartella dei dati. La lingua segue il sistema e viene mantenuta nelle reinstallazioni compatibili.

L’installer non è firmato digitalmente. Scaricalo soltanto dalle fonti ufficiali del progetto e verifica lo SHA-256.

### Prima analisi

1. In **Analisi facciale**, apri un file TOM o OBJ con texture. Per i file OBJ, conserva il file MTL e le immagini collegate. Verifica scala e orientamento.

2. Seleziona MediaPipe, leggi i limiti del metodo e conferma. Scegli il tipo di viso e il protocollo. Avvia l’analisi. Questo metodo non richiede l’addestramento di un modello.

3. Salva le coordinate iniziali. Apri la revisione 3D, correggi i punti, conferma e salva le coordinate verificate in un altro file.

4. In **Misurazioni**, aggiungi le misure desiderate e rimuovi le altre. Calcola tutte le misure in elenco e salva in Excel o CSV.

### Area superficiale 3D

Traccia il contorno in sequenza. Per rimuovere un punto, seleziona la riga e premi **Canc**. Trascina con il tasto sinistro per ruotare il viso o con il destro per spostarlo. Controlla la zona evidenziata, calcola l’area e salva.



### Guida e riservatezza

Apri **Guida** per consultare le guide locali e l’atlante. Usa **Invia feedback** per segnalare problemi o suggerire miglioramenti. L’invio richiede una connessione a Internet.

L’analisi e l’addestramento avvengono in locale. Il logger Clearcut è inattivo nella versione dedicata al volto. Ciò non dimostra l’assenza di traffico di rete. Se il protocollo richiede l’isolamento dalla rete, lavora offline. Non inserire dati dei partecipanti nei messaggi di feedback.

Nelle reinstallazioni compatibili, la copia del runtime precedente rimane in %LOCALAPPDATA%\M3D_AI_Studio\Backups. Non ripristinare manualmente il runtime senza verificare la compatibilità dei dati e del backup; chiedi assistenza tecnica.

[Manuale](M3D_AI_Studio_Manual_IT.pdf) · [Licenza](LICENSE_ACADEMICA_NAO_COMERCIAL.txt) · [Descrizione scientifica](M3D_AI_STUDIO_SCIENTIFIC_DESCRIPTION_PT_EN_IT.md) · [Note di rilascio](CHANGELOG.md) · [Citazione](CITATION.cff)

### Come citare

Se utilizzi il software, cita la versione 1.0 indicando il DOI riportato di seguito.

Menezes, M. de. (2027). *M.3D AI Studio: AI-Assisted 3D Facial Landmark Detection, Anthropometry and Morphometric Analysis* (Version 1.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25390359

---

[Avisos / Third-party notices / Note di terze parti](THIRD_PARTY_NOTICES.md)
