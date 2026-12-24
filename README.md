# USB Digital Interface IC

**Interfaccia USB universale per modi digitali e controllo CAT/CI-V per apparati Icom (e non solo).**

Questo progetto nasce dall'esigenza di collegare radio datate (come la mia Icom IC-756 Pro 3) a un PC moderno per l'utilizzo dei modi digitali (FT8, FT4, PSK31, RTTY) e il controllo CAT, garantendo al contempo un **isolamento galvanico totale** per proteggere sia il PC che la radio.

Grazie a un semplice ponticello (J5), la stessa scheda può essere configurata per funzionare con **Icom (CI-V)** o con **Kenwood/Yaesu (CAT con TX/RX separati)**.

---

## ✨ Caratteristiche principali

- **Isolamento galvanico totale**: massa, segnali audio, PTT e Key-CW sono completamente isolati tra PC e radio.
- **Moduli già assemblati**: HUB USB, modulo audio CM108 e modulo seriale FTDI232RL per una realizzazione semplice e riproducibile.
- **Versatilità**: ponticello J5 per selezionare la modalità CI-V (Icom) o CAT (Kenwood/Yaesu).
- **Sezione audio isolata**: trasformatori 600:600 Ω con potenziometri per la regolazione dei livelli.
- **PTT e Key-CW isolati**: possibilità di usare il PC come keyer CW.
- **Protezione alimentazione**: fusibile rapido e diodo di protezione sull'ingresso 12V dall'ACC1.
- **PCB e contenitore 3D**: file disponibili per la realizzazione completa.

---

## 📦 Componenti principali

| Componente | Descrizione |
| :--- | :--- |
| **HUB USB** | Smista il segnale USB verso i moduli audio e seriale |
| **Modulo audio CM108** | Gestione dei segnali audio (RX/TX) |
| **Modulo FTDI232RL** | Comunicazione seriale CAT/CI-V |
| **Optoisolatori 6N137** | Isolamento veloce per CI-V, PTT e Key-CW |
| **Trasformatori audio 600:600 Ω** | Isolamento dei segnali audio |
| **Stabilizzatore L7805** | Alimentazione 5V isolata dal lato radio |
| **Transistor BC547** | Pilotaggio PTT e Key-CW |
| **Fusibile rapido** | Protezione dell'alimentazione dall'ACC1 |

---

## 📁 Struttura del repository

- **`Enclouser/`**: file STL per la stampa 3D del contenitore su misura.
- **`USB interface Simple andsolder/`**: schema elettrico, PCB e file di progetto (KiCad).
- **`README.md`**: questo file.

---

## 🔌 Collegamenti

### Icom (CI-V)
- **CI-V**: jack stereo 3,5 mm (TIP = segnale, Sleeve = GND1)
- **ACC1**: pin 2 (GND), pin 3 (PTT/SEND), pin 4 (MOD), pin 5 (AF)
- **Key-CW**: jack mono 3,5 mm

### Kenwood / Yaesu (CAT)
- Spostare il ponticello **J5** in modalità CAT.
- Utilizzare il connettore DB9 per collegare TXD, RXD e GND secondo il manuale della radio.

---

## ⚙️ Configurazione software

1. Collegare l'interfaccia al PC tramite USB.
2. Verificare in **Gestione Dispositivi** (Windows) o `ls /dev/tty*` (Linux) le due porte COM rilevate:
   - Una per il modulo **FTDI** (CAT)
   - Una per il modulo **CM108** (audio)
3. Configurare il software (es. WSJT-X) con la porta COM corretta e il baud rate appropriato.
4. Selezionare il dispositivo audio CM108 come ingresso/uscita.

---

## 🎥 Video di presentazione

Guarda il video completo sul canale YouTube: [link al video]

---

## 📜 Licenza

Questo progetto è rilasciato sotto licenza **MIT**. Sentiti libero di usarlo, modificarlo e condividerlo.

---

## 🙏 Ringraziamenti

Un grazie speciale a tutti gli iscritti al canale e a chi contribuisce con suggerimenti e miglioramenti.

**Mandi!** 🇮🇹
