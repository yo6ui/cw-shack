# CW Shack

**A complete CW (Morse) QSO station in your browser** — decoder, keyer with macros, CAT rig control, callsign lookup and logbook in a single web page. No installation, no server.

**▶ [Open the app / Deschide aplicația](https://yo6ui.github.io/cw-shack/)** · [Download / Descarcă](../../releases)

*Română mai jos ↓*

![CW Shack](screenshots/cw-shack.png)

## Features

- **Adaptive CW decoder**
  - Learns each operator's speed, dah/dit ratio and spacing, including Farnsworth spacing and hand keying.
  - Copes with fading, QRN and noise: spectral squelch, peak hold, and removal of weak edge elements.
  - Re-decodes the current line in hindsight and corrects words with a dictionary (`UR5NN5NNBK` → `UR 5NN 5NN BK`). It puts broken callsigns back together (`G0AR B5NN` → `G0ARB 5NN`) and writes contest cut numbers as digits (`5NN T41` → `5NN 041`).
  - Starts a new line when another station starts transmitting. It recognises the other station by tone, speed and keying style.
  - Locks on to fast, heavily weighted contest senders that used to be read as a much slower speed.
- **Sources**
  - Your rig through the sound card.
  - Any web SDR in a browser tab: WebSDR, KiwiSDR, OpenWebRX, or your own remote SDR.
  - Input gain (−20…+30 dB), so you don't have to touch the Windows volume.
  - Audio files.
  - A built-in test generator with noise, fading, QRM and QRN.
- **Transmit**
  - Keyer with typed text, prosigns, and macros in three sets: Normal, Short QSO, Contest (with serial numbers).
  - 30 macros per set: F1–F10, Ctrl+F1–F10 and Shift+F1–F10. Save all macros to a file and load them back (backup, another computer, sharing).
  - Automatic speed: sends at the correspondent's measured speed.
  - The text still waiting to go out can be edited while transmitting (fix a wrong callsign from a macro before it is sent).
  - Keying by serial DTR/RTS, through the rig's own keyer over CAT, or as an audio tone.
- **CAT**: Yaesu FT-991A, FTDX101D / MP, FTDX10, FTX-1 and Icom IC-7300 (CI-V). Tested on the FT-991A; the other models follow the manufacturers' CAT manuals, so reports are welcome.
  - Shows the frequency and mode, keeps the rig in CW-U / CW-L, Zero-in.
  - **📻 Radio window**: frequency by digit with the mouse wheel, bands, modes, filter (NAR / WIDTH), preamp (IPO / AMP1 / AMP2), power.
  - **S-meter and SWR bars**, and an automatic RST from the S-meter.
- **Callsign lookup** on QRZ.com or HamQTH (name, QTH, locator, local time for GM/GA/GE). Shows whether you have worked the station before.
- **Logbook**
  - Kept in the browser and editable.
  - ADIF export and import, CSV export.
  - Automatic backup to your chosen folder.
- **Waterfall** with click-to-tune, signal envelope view, DSP listening filters, and recordings (.wav + decoded text).
- **Interface in English, Romanian and Hungarian**, with a built-in manual (❓ Help, in English and Romanian).

## Getting started

1. **Use it online**: open [https://yo6ui.github.io/cw-shack/](https://yo6ui.github.io/cw-shack/) in **Chrome** or **Edge**.
   **Or download it**: get `index.html` from the [Releases](../../releases) page and double-click it.
2. Choose the audio input (Audio menu) and press **▶ Start**. Click a signal in the waterfall.
3. In the **TX** menu enter your callsign and station data. Connect the keying port and/or CAT.
4. Read the manual (❓ Help) for the details, including FT-991A setup (menu 060 PC KEYING = DTR, CAT RATE).

**Requirements:** a desktop Chromium browser (Chrome, Edge). Serial ports (Web Serial), tab audio capture and the working folder are not available in Firefox or Safari.

**Privacy:** settings, log and QRZ/HamQTH passwords stay in your browser, on your computer. The app connects only to QRZ.com / HamQTH (callsign lookup, with your account) and Open-Meteo (weather for `{WX}`, from your locator).

⚠ Test transmitting into a dummy load or at low power first.

## License

Copyright © 2026 **YO6UI**.

Free software under the **GNU General Public License v3** (see [LICENSE](LICENSE)).
- You may use, study, modify and redistribute it.
- Any redistributed version, modified or not, must stay under GPL-3.0 with its source code available.
- It must keep the original author attribution, *“CW Shack — © YO6UI”*. This is an additional term under GPL-3.0 section 7(b).

Bug reports, ideas and recordings of signals that decode badly are welcome in [Issues](../../issues).

---

# CW Shack (română)

**Stație CW completă în browser**: decodor, keyer cu macrouri, CAT, căutare indicativ și log, toate într-o singură pagină web. Fără instalare.

## Ce face

- **Decodor CW care se adaptează singur**
  - Învață viteza, raportul linie/punct și pauzele fiecărui operator, inclusiv spațierea Farnsworth și manipularea de mână.
  - Rezistă la fading, QRN și zgomot.
  - Redecodează rândul cu ce a învățat între timp și corectează cuvintele cu dicționarul. Reface indicativele rupte (`G0AR B5NN` → `G0ARB 5NN`) și scrie cu cifre numerele de concurs „tăiate” (`5NN T41` → `5NN 041`).
  - Trece pe rând nou când emite altă stație.
  - Prinde și stațiile rapide de concurs, cu manipulare „grea”, pe care înainte le citea ca pe o viteză mult mai mică.
- **Surse:** stația, prin placa de sunet; orice SDR web (WebSDR, KiwiSDR, OpenWebRX), prin sunetul tabului; fișiere audio; generator de test. Câștig reglabil la intrare (−20…+30 dB).
- **Emisie**
  - Text și prosemne, macrouri în trei seturi: Normal, QSO scurt, Concurs (cu număr de concurs).
  - 30 de macrouri pe set: F1–F10, Ctrl+F1–F10 și Shift+F1–F10. Se pot salva într-un fișier și încărca înapoi.
  - Viteză automată, după viteza corespondentului.
  - Textul care încă nu a plecat se poate modifica în timpul emisiei.
  - Manipulare pe DTR/RTS, prin keyer-ul stației (CAT) sau ca ton audio.
- **CAT**: Yaesu FT-991A, FTDX101D / MP, FTDX10, FTX-1 și Icom IC-7300 (CI-V). Testat pe FT-991A; celelalte modele urmează manualele CAT ale producătorilor.
  - Frecvența și modul, ține stația pe CW-U/CW-L, Zero-in.
  - **Fereastra 📻 Radio**: frecvența pe cifre cu rotița mouse-ului, benzi, moduri, filtru (NAR / WIDTH), preamplificator, putere.
  - **S-metru și SWR** pe bare, plus RST automat din S-metru.
- **Căutare indicativ** pe QRZ.com sau HamQTH, cu „lucrat înainte”.
- **Log** cu editare, export/import ADIF, export CSV și copie automată în folderul ales.
- **Interfață în română, engleză și maghiară**, cu manual integrat (❓ Ajutor, în română și engleză).

## Cum începi

1. Deschide [https://yo6ui.github.io/cw-shack/](https://yo6ui.github.io/cw-shack/) în **Chrome** sau **Edge**. Sau descarcă `index.html` de la [Releases](../../releases) și deschide-l cu dublu-click.
2. Alege intrarea audio (meniul Audio), apasă **▶ Pornește** și dă click pe semnal în waterfall.
3. Din meniul **TX** completează datele stației tale și conectează portul de manipulare și/sau CAT-ul.
4. Detaliile, inclusiv setarea FT-991A, sunt în manual (❓ Ajutor).

**Confidențialitate:** setările, logul și parolele rămân doar în browserul tău. Aplicația se conectează doar la QRZ.com / HamQTH și la Open-Meteo.

⚠ Testează emisia întâi pe sarcină artificială sau cu putere mică.

## Licență

© 2026 **YO6UI**. Program liber, sub licența **GNU GPL v3**.
- Îl poți folosi, modifica și redistribui.
- Orice versiune redistribuită trebuie să rămână sub GPL-3.0, cu sursa disponibilă.
- Trebuie să păstreze mențiunea autorului original, *„CW Shack — © YO6UI”*.

73 de YO6UI
