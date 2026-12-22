# Shining Soul II Editor

**Beta 1.0** · Game Boy Advance · Windows 10/11 x64 · Portable

[Download Beta 1.0](https://github.com/Eugzero0000/shiningsoul2editor/releases) | [Report a bug](https://github.com/Eugzero0000/shiningsoul2editor/issues) | [License](LICENSE.txt)

**Language / Lingua:** [English](#english) | [Italiano](#italiano)

---

## English

<details>
<summary>Contents</summary>

- [Main features](#main-features)
- [Download and startup](#download-and-startup)
- [ROM loading](#rom-loading)
- [Applying and saving changes](#applying-and-saving-changes)
- [Feedback and contacts](#beta-status-feedback-and-contacts)
- [Special thanks](#special-thanks)
- [License and third-party components](#license-and-third-party-components)

</details>

A map, sprite and game-data editor for **Shining Soul II for Game Boy Advance**, developed by [Eugzero0000](https://github.com/Eugzero0000).

This release provides a **Windows 10/11 x64 portable application** with two startup modes: a dedicated desktop window or your installed web browser. Both modes use the same local editor backend.

> [!WARNING]
> **This is a beta release.** Bugs, incomplete features and compatibility problems may occur. Keep your original ROM and save files, and test exported ROMs before using them for an ongoing playthrough.

### Main features

#### Maps and tiles

- View and edit graphical map layers.
- Select, copy, paste, fill, erase and flip groups of tiles.
- Edit functional tiles, including collisions, walkable terrain and traps.
- View and edit passages, destinations and arrival points.
- Preview and edit animated tiles.
- Export and import tileset graphics as BMP images.
- Edit palettes within the supported GBA colour limits.
- Assemble reusable map sections in a separate drawing workspace.

#### Sprites and world maps

- Browse game sprites and preview their animation frames.
- Export and import individual frames and spritesheets as BMP images.
- Automatically adapt imported colours to the supported palette.
- Edit world-map graphics, markers, positions and destinations.
- Navigate world-map views using mouse-wheel zoom and middle-button panning.

#### Enemies, NPCs and items

- Edit enemy statistics and drops.
- View and edit enemy placement, groups and activation zones.
- View and edit NPC placement and interaction functions.
- Edit NPC profiles and access their associated sprites.
- Edit item parameters, permitted classes, names and descriptions.
- Edit equipment modifiers.
- Access multilingual ROM texts where supported by the relevant editor.

#### Events and services

- Edit supported map events, music settings and map behaviour.
- Edit dialogue text with character and storage-limit checks.
- Edit shop inventories.
- Edit supported service screens, including their graphics and greeting text.

#### Experimental ROM expansion

A dedicated **ROM EXPANDER — EXPERIMENTAL** section can expand a supported ROM to **32 MiB** and manage additional resources within the space reserved during expansion.

Supported tools cover resources such as maps, tilesets, sprites, items, enemies, NPCs, palettes, texts, music, modifiers, shops, an additional bank and world-map content. Dedicated import/export formats allow supported resources to be reused between projects.

Expansion remains experimental: individual tools have their own limits and compatibility requirements. An expanded ROM must be kept together with its matching metadata file. Certain extensions, such as the additional bank, have specific save-format requirements: read the corresponding tool's instructions before using an existing save.

### Download and startup

1. Open [Releases](https://github.com/Eugzero0000/shiningsoul2editor/releases) and download **`SS2Editor-beta-1.0.zip`** from the Beta 1.0 assets.
2. Extract the **entire archive** into a writable folder.
3. Keep the `_internal` folder alongside `SS2Editor-beta-1.0.exe`.
4. Run **`SS2Editor-beta-1.0.exe`**.
5. Choose:
   - **Desktop window:** opens the editor in its own window, using the included web engine.
   - **Open in browser:** opens the editor in your default installed browser. This mode is useful if you encounter compatibility problems with the desktop window.

No Python installation is required.

In browser mode, keep the small server control window open. It lets you reopen the page and stop the editor. Closing a browser tab does not stop the server. **Export your ROM before stopping the editor**, otherwise changes left in memory will be lost.

Avoid editing the same project in multiple tabs: unapplied drafts belong to each individual page.

### ROM loading

**No ROMs or saved games are included.** The editor targets the European **AU2P** version of Shining Soul II.

To load your ROM automatically at startup, place it in the supplied `rom` folder beside the executable, using this exact filename:

```text
rom/Shining Soul II (Europe) (En,Fr,De,Es,It).gba
```

This works in both startup modes. If the file is absent, the application asks you to select a ROM.

For expanded projects, keep the corresponding **`.gba.ss2meta`** file beside the ROM. When using **Load ROM**, select the metadata too when required.

### Applying and saving changes

- **Apply changes** updates the ROM held in the editor's memory.
- **Export ROM** writes your work to a file.
- When exporting an expanded ROM, keep the **`.gba` and `.gba.ss2meta` files together**.
- In browser mode, available file-saving features depend on the browser. If direct folder saving is unavailable, use **ZIP export** and extract the ROM and metadata together.

The interface can be switched between **Italian and English** in settings using the gear button. This does not change the language of the texts stored in the ROM.

Browser preferences and desktop-window preferences are separate. Browser preferences may need to be selected again on a later launch.

### Beta status, feedback and contacts

This version may contain bugs or other issues, and **the English interface translation may still be imperfect**.

Bug reports on GitHub are welcome and appreciated. When reporting a problem, please include the affected editor section, the steps needed to reproduce it, any error message and whether you used desktop or browser mode.

- **Author and GitHub:** [Eugzero0000](https://github.com/Eugzero0000)
- **Discord:** `eugzero.` — the final dot is part of the username.

For clarification or other questions, feel free to contact the author on Discord.

### Special thanks

Special thanks to [MatyMeatBoy](https://github.com/MatyMeatBoy), author of [SS2Decomp](https://github.com/MatyMeatBoy/SS2Decomp), for the Shining Soul II decompilation project and the research into the game's code and data structures, which provided valuable references for developing this editor.

### License and third-party components

This editor was created exclusively for non-commercial purposes. **Any direct or indirect use of the original Editor contributions for commercial or profit-making purposes is prohibited**, under the terms of **`LICENSE.txt`** included in the download.

Third-party components retain their own licenses and rights; the non-commercial restriction does not replace those licenses. The distribution includes **`THIRD_PARTY_LICENSES`**, source-access information and instructions for replacing compatible LGPL libraries.

Source archives for the unmodified Qt/PySide components distributed with this beta are available separately from the proprietary Editor sources:

- [Qt 6.10.2 source archive, including Qt WebEngine and Chromium](https://download.qt.io/official_releases/qt/6.10/6.10.2/single/qt-everywhere-src-6.10.2.tar.xz)
- [PySide6 / Shiboken6 6.10.2 source archive](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.10.2-src/pyside-setup-everywhere-src-6.10.2.tar.xz)

Shining Soul II and its game assets belong to their respective rights holders. This license does not grant rights to the game, its ROM or its assets.

---

## Italiano

<details>
<summary>Indice</summary>

- [Funzioni principali](#funzioni-principali)
- [Download e avvio](#download-e-avvio)
- [Caricamento della ROM](#caricamento-della-rom)
- [Applicazione e salvataggio](#applicazione-e-salvataggio-delle-modifiche)
- [Segnalazioni e contatti](#stato-della-beta-segnalazioni-e-contatti)
- [Ringraziamenti speciali](#ringraziamenti-speciali)
- [Licenza e componenti di terzi](#licenza-e-componenti-di-terzi)

</details>

Editor di mappe, sprite e dati di gioco per **Shining Soul II per Game Boy Advance**, sviluppato da [Eugzero0000](https://github.com/Eugzero0000).

Questa versione offre un'applicazione **portable per Windows 10/11 x64**, avviabile in due modalità: finestra desktop dedicata oppure browser installato sul PC. Entrambe utilizzano lo stesso backend locale dell'editor.

> [!WARNING]
> **Si tratta di una versione beta.** Potrebbero essere presenti bug, funzionalità incomplete e problemi di compatibilità. Conserva ROM e salvataggi originali e verifica le ROM esportate prima di utilizzarle per una partita in corso.

### Funzioni principali

#### Mappe e tile

- Visualizzazione e modifica dei layer grafici delle mappe.
- Selezione, copia, incolla, riempimento, cancellazione e ribaltamento di gruppi di tile.
- Modifica dei tile funzionali, comprese collisioni, calpestabilità e trappole.
- Visualizzazione e modifica di passaggi, destinazioni e punti di arrivo.
- Anteprima e modifica dei tile animati.
- Esportazione e importazione delle grafiche dei tileset in BMP.
- Modifica delle palette entro i limiti cromatici supportati dal GBA.
- Composizione di parti di mappa riutilizzabili in uno spazio di disegno separato.

#### Sprite e mappe del mondo

- Esplorazione degli sprite del gioco e anteprima dei fotogrammi delle animazioni.
- Esportazione e importazione di frame singoli e spritesheet in BMP.
- Adattamento automatico dei colori importati alla palette supportata.
- Modifica delle grafiche delle mappe del mondo, dei segnalini, delle loro posizioni e destinazioni.
- Zoom con la rotella del mouse e spostamento della visualizzazione con il tasto centrale.

#### Nemici, NPC e oggetti

- Modifica delle statistiche dei nemici e dei loro drop.
- Visualizzazione e modifica del posizionamento dei nemici, dei gruppi e delle zone di attivazione.
- Visualizzazione e modifica del posizionamento degli NPC e delle funzioni di interazione.
- Modifica dei profili NPC e accesso ai relativi sprite.
- Modifica dei parametri degli oggetti, delle classi consentite, dei nomi e delle descrizioni.
- Modifica dei modificatori dell'equipaggiamento.
- Accesso ai testi multilingua della ROM nelle funzioni che lo supportano.

#### Eventi e servizi

- Modifica degli eventi mappa supportati, della musica e dei comportamenti delle mappe.
- Modifica dei dialoghi con controlli sui caratteri e sui limiti dello spazio disponibile.
- Modifica degli assortimenti dei negozi.
- Modifica delle schermate dei servizi supportate, comprese grafiche e testi di saluto.

#### Espansione sperimentale della ROM

La sezione dedicata **ROM EXPANDER — SPERIMENTALE** permette di espandere una ROM supportata a **32 MiB** e gestire risorse aggiuntive negli spazi riservati durante l'espansione.

Gli strumenti supportati comprendono risorse come mappe, tileset, sprite, oggetti, nemici, NPC, palette, testi, musiche, modificatori, negozi, una banca aggiuntiva e contenuti per le mappe del mondo. Formati dedicati di importazione ed esportazione permettono di riutilizzare le risorse supportate tra progetti.

L'espansione rimane sperimentale: ogni strumento ha limiti e requisiti di compatibilità specifici. Una ROM espansa deve essere conservata insieme al proprio file di metadati. Alcune estensioni, come la banca aggiuntiva, richiedono un formato di salvataggio specifico: leggi le indicazioni dello strumento prima di utilizzare un salvataggio esistente.

### Download e avvio

1. Apri [Releases](https://github.com/Eugzero0000/shiningsoul2editor/releases) e scarica **`SS2Editor-beta-1.0.zip`** dagli allegati della Beta 1.0.
2. Estrai **l'intero archivio** in una cartella scrivibile.
3. Mantieni la cartella `_internal` accanto a `SS2Editor-beta-1.0.exe`.
4. Avvia **`SS2Editor-beta-1.0.exe`**.
5. Scegli:
   - **Finestra desktop:** apre l'editor in una finestra propria, usando il motore web incluso.
   - **Apri nel browser:** apre l'editor nel browser predefinito installato sul PC. Questa modalità è utile in caso di problemi di compatibilità con la finestra desktop.

Non è necessario installare Python.

In modalità browser, mantieni aperta la piccola finestra di controllo del server: permette di riaprire la pagina e arrestare l'editor. Chiudere una scheda del browser non arresta il server. **Esporta la ROM prima di arrestare l'editor**, altrimenti le modifiche rimaste in memoria andranno perse.

Evita di modificare lo stesso progetto da più schede: le bozze non applicate appartengono alla singola pagina.

### Caricamento della ROM

**ROM e salvataggi non sono inclusi.** L'editor è sviluppato per la versione europea **AU2P** di Shining Soul II.

Per caricare automaticamente la ROM all'avvio, inseriscila nella cartella `rom` fornita accanto all'eseguibile, usando questo nome esatto:

```text
rom/Shining Soul II (Europe) (En,Fr,De,Es,It).gba
```

Questo vale per entrambe le modalità di avvio. Se il file manca, l'applicazione chiede di selezionare una ROM.

Per i progetti espansi, conserva il corrispondente file **`.gba.ss2meta`** accanto alla ROM. Quando usi **Carica ROM**, seleziona anche i metadati se richiesti.

### Applicazione e salvataggio delle modifiche

- **Applica modifiche** aggiorna la ROM caricata nella memoria dell'editor.
- **Esporta ROM** salva il lavoro in un file.
- Quando esporti una ROM espansa, conserva insieme i file **`.gba` e `.gba.ss2meta`**.
- In modalità browser, le funzioni di salvataggio disponibili dipendono dal browser. Se non puoi salvare direttamente in una cartella, usa **l'esportazione ZIP** ed estrai insieme ROM e metadati.

L'interfaccia è selezionabile in **italiano e inglese** dalle impostazioni, tramite il pulsante a ingranaggio. Questa scelta non cambia la lingua dei testi contenuti nella ROM.

Le preferenze del browser e della finestra desktop sono separate. Nel browser potrebbe essere necessario selezionarle nuovamente a un avvio successivo.

### Stato della beta, segnalazioni e contatti

Questa versione potrebbe contenere bug o altri problemi e **la traduzione inglese dell'interfaccia potrebbe essere ancora imperfetta**.

Le segnalazioni su GitHub sono gradite e ben accette. Per segnalare un problema, indica possibilmente la sezione coinvolta, i passaggi per riprodurlo, eventuali messaggi di errore e se stavi usando la modalità desktop o browser.

- **Autore e GitHub:** [Eugzero0000](https://github.com/Eugzero0000)
- **Discord:** `eugzero.` — il punto finale fa parte del nickname.

Per chiarimenti o altre domande puoi contattare l'autore su Discord.

### Ringraziamenti speciali

Un ringraziamento speciale a [MatyMeatBoy](https://github.com/MatyMeatBoy), autore di [SS2Decomp](https://github.com/MatyMeatBoy/SS2Decomp), per il progetto di decompilazione di Shining Soul II e lo studio del codice e delle strutture dati del gioco, che hanno fornito riferimenti preziosi per lo sviluppo di questo editor.

### Licenza e componenti di terzi

Questo editor è stato creato esclusivamente per finalità non commerciali. **È vietato qualsiasi uso commerciale o a scopo di lucro, diretto o indiretto, dei contributi originali dell'Editor**, secondo le condizioni di **`LICENSE.txt`** incluso nel download.

I componenti di terzi conservano le proprie licenze e i relativi diritti: il divieto non commerciale non sostituisce quelle licenze. La distribuzione include **`THIRD_PARTY_LICENSES`**, le informazioni di accesso ai sorgenti e le istruzioni per sostituire le librerie LGPL con versioni compatibili.

I sorgenti delle librerie Qt/PySide non modificate distribuite con questa beta sono disponibili separatamente dai sorgenti proprietari dell'Editor:

- [Sorgenti Qt 6.10.2, inclusi Qt WebEngine e Chromium](https://download.qt.io/official_releases/qt/6.10/6.10.2/single/qt-everywhere-src-6.10.2.tar.xz)
- [Sorgenti PySide6 / Shiboken6 6.10.2](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.10.2-src/pyside-setup-everywhere-src-6.10.2.tar.xz)

Shining Soul II e i relativi contenuti appartengono ai rispettivi titolari dei diritti. Questa licenza non concede diritti sul gioco, sulla ROM o sulle sue risorse.
