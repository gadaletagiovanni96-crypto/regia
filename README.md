# Regia — console audio per la recita

Un solo file (`index.html`), nessuna installazione: aprilo con **Google Chrome** o **Microsoft Edge** (doppio clic sul file).

## Come si usa
1. **Aggiungi tracce**: trascina i file audio nella finestra (o usa il pulsante). Sono pronte subito, senza attese.
2. Le tracce appaiono appese alla **corda**, nell'ordine dello spettacolo. Trascina la maniglia ⋮⋮ per riordinarle, doppio clic sul titolo per rinominarle.
3. Premi **GO** (o la **barra spaziatrice**): parte la traccia evidenziata in verde (PROSSIMA) e la corda avanza alla successiva.
4. Ogni traccia ha un **tasto diretto** (1–9, 0, poi Q, W, E, R…): premendolo parte subito quella traccia.
5. Su ogni traccia: manopole **Bassi / Medi / Alti / Volume**, regolabili anche mentre suona (trascina su/giù, rotella, doppio clic = 0).

| Tasto | Azione |
|---|---|
| Spazio / Invio | GO (traccia successiva) |
| 1…9, 0, Q, W, E… | Avvia subito la traccia corrispondente |
| ← → | Sposta la "prossima" |
| Tab | Apre / chiude il pannello dei sottofondi |
| Shift + 1…9, 0 | Avvia / ferma il sottofondo corrispondente |
| P | Pausa / riprendi |
| F | Sfuma tutto |
| Esc | Stop immediato |

- **Al GO**: scegli se la traccia in onda viene sfumata (con i secondi indicati), fermata o lasciata suonare.
- **Uscita audio**: scegli la periferica in alto. Se i nomi non compaiono, clicca "mostra nomi" e consenti l'accesso (serve solo al browser per mostrarli).
- **Sottofondi & effetti** (fascia in basso): tracce che **non fanno avanzare la scaletta** e non interrompono la traccia in onda. Partono e si fermano (con una breve sfumatura) col loro pulsante o con Shift + numero. Hanno anche loro EQ e volume. Per aggiungerle usa «Aggiungi sottofondo» o trascina i file sulla fascia; con le frecce ↓ / ↑ sposti una traccia dalla scaletta ai sottofondi e viceversa.
- **Pannello sottofondi a scomparsa**: si apre e si chiude con **Tab** (o cliccando la barra in basso). Da chiuso, la barra mostra quale sottofondo è in onda o in pausa. Shift + numero funziona anche a pannello chiuso.
- **Ripresa**: un sottofondo interrotto (dal suo pulsante, da una canzone della scaletta, da Esc o da «Sfuma tutto») riparte dal punto in cui era stato fermato. Il pulsante ⏮ lo riporta all'inizio; «Dall'inizio» in alto azzera anche i sottofondi.
- **Sottofondo e scaletta si escludono**: se parte una canzone della scaletta i sottofondi si fermano subito, e se parte un sottofondo si ferma subito la canzone in onda (la scaletta non avanza).
- **Stems (togliere la voce o altri strumenti)**: pulsante «Stems» in alto → spunta i brani da analizzare → «Analizza». Un modello di intelligenza artificiale (HTDemucs di Meta, licenza MIT) divide il brano in Voce, Batteria, Basso e Altro. Sui brani analizzati compare la scheda **STEMS** con le quattro manopole e il pulsante **🎤 Senza voce**. Serve internet solo la prima volta (scarica il modello, ~170 MB, che poi resta salvato). Con scheda video (WebGPU) l'analisi dura pochi minuti per brano; sul solo processore è molto più lenta. Fatela durante le prove: il risultato resta salvato.
- **Loop** (↻) per le musiche d'atmosfera.
- Clic sulla forma d'onda in basso per spostarti nella traccia in onda; negli ultimi 10 secondi il riquadro lampeggia.
- La scaletta (file audio compresi) viene salvata nel browser e ritrovata alla riapertura.

## Smartphone e tablet
L'interfaccia si adatta da sola (sul PC resta identica):
- **Tablet**: stessa disposizione del PC, con le impostazioni raccolte nel menu ☰ e i comandi Pausa / Sfuma / Stop sempre visibili.
- **Smartphone verticale**: le canzoni scorrono una alla volta con il dito; in basso la traccia in onda, Pausa / Sfuma / Stop e il grande pulsante GO.
- **Smartphone orizzontale**: canzoni a sinistra, comandi di regia in colonna a destra.
- Per riordinare le canzoni col dito, trascina la maniglia ⋮⋮ (la lista scorre da sola vicino ai bordi).
- Lo schermo resta acceso durante lo spettacolo; su iPhone/iPad l'audio suona anche con l'interruttore silenzioso attivo (iOS 16.4 o successivo).
- Su iPhone/iPad il browser non permette di scegliere la periferica d'uscita: il comando viene nascosto e si usa l'uscita del sistema (cuffie, Bluetooth, AirPlay…).
- Sul telefono la pagina va aperta da un indirizzo web (es. GitHub Pages): i file locali non si aprono comodamente da smartphone.
