[README.md](https://github.com/user-attachments/files/35504520/README.md)
# Ricettario X100VI

Webapp per creare, modificare e inviare ricette (film simulation) ai banchi personalizzati C1–C7 della Fujifilm X100VI, tramite cavo USB e WebUSB.

Autore: [CairnDebil](https://github.com/CairnDebil)

## Come si usa

1. Sulla fotocamera: **Impostazioni rete/USB → Modalità connessione → USB RAW CONV./BACKUP RESTORE**.
2. Collega la X100VI al computer con un cavo USB-C dati.
3. Apri `index.html` con Chrome o Edge (anche su Android). Safari e Firefox non supportano WebUSB.
4. Premi **Collega fotocamera**, poi fai subito **Backup C1–C7**.
5. Scegli una ricetta, scegli il banco e premi **Invia ricetta al banco**. La webapp rilegge ogni valore per verificarlo.

## Pubblicarla su GitHub Pages

Crea un repository (es. `CairnDebil/ricettario-x100vi`), carica `index.html`, poi in *Settings → Pages* scegli il branch `main`. Sarà raggiungibile da `https://cairndebil.github.io/ricettario-x100vi/`.

## Note

- Le ricette restano nel browser: usa **Esporta** per salvarne una copia.
- ISO e compensazione dell'esposizione non fanno parte del banco C e vanno impostati sulla fotocamera.
- Scrivere i banchi via USB non è una funzione ufficiale Fujifilm: si usa a proprio rischio.

## Crediti

Codici delle proprietà e regole di scrittura da [ILFforever/fujifilm-ptp-recipes](https://github.com/ILFforever/fujifilm-ptp-recipes) (CC BY 4.0) e [FilmKit](https://github.com/eggricesoy/filmkit) (MIT).
