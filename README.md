# Scheda Personaggio D&D

Scheda 5e interattiva, in un singolo file HTML, pensata per gestire tutto ciò
che cambia durante una sessione: punti ferita (attuali e temporanei), slot
incantesimo, risorse a consumo (Wild Shape, Channel Divinity, cariche…),
condizioni, note, inventario e monete.

I dati si salvano **automaticamente nel browser** (IndexedDB): chiudi e riapri
la pagina e ritrovi tutto com'era. Puoi gestire **più personaggi** e passare
dall'uno all'altro dal menù in basso. L'**export/import JSON** resta come
backup e come modo per spostare un personaggio su un altro dispositivo.

## Come si usa

- Modifica qualsiasi campo: il salvataggio è automatico (vedi "salvato ✓" in basso).
- **＋ Nuovo** crea un personaggio vuoto; **⎘ Duplica** copia quello attivo;
  **🗑 Elimina** rimuove quello attivo (ne resta sempre almeno uno).
- **⬇ Esporta** scarica il personaggio attivo come file `.json`.
- **⬆ Importa** carica un `.json` come **nuovo** personaggio (non sovrascrive).
- Clicca il titolo di un blocco per comprimerlo/espanderlo; "Espandi/Comprimi
  tutto" in cima sistemano la vista in un colpo.

Al primo avvio trovi un personaggio di esempio (Magnus) da cui partire o che
puoi eliminare.

## ⚠️ Dove sono i dati (importante)

Il salvataggio è **locale al singolo browser e dispositivo**. Questo significa:

- Non si sincronizza da solo tra PC e tablet. Per spostare un personaggio,
  usa Esporta su un dispositivo e Importa sull'altro.
- Se cancelli i dati di navigazione del sito, o usi la modalità in incognito,
  i personaggi salvati vengono persi. Tieni un export `.json` come backup.
- GitHub Pages ospita solo file statici: non c'è un database sul server, quindi
  non è tecnicamente possibile una sincronizzazione automatica senza un
  servizio esterno.

## Pubblicare su GitHub Pages

1. Crea un repository nuovo su GitHub e carica questi file (vedi sotto).
2. Sul repository vai su **Settings → Pages**.
3. Alla voce **Build and deployment → Source** scegli **GitHub Actions**.
4. Fai un push sul branch `main` (o premi "Run workflow" nella scheda Actions):
   il workflow incluso pubblica il sito automaticamente.
5. Dopo un minuto il sito è online all'indirizzo:
   `https://TUO-UTENTE.github.io/NOME-REPO/`

Ogni push successivo su `main` riaggiorna il sito da solo.

### Caricare i file da riga di comando

```bash
git init
git add .
git commit -m "Scheda D&D iniziale"
git branch -M main
git remote add origin https://github.com/TUO-UTENTE/NOME-REPO.git
git push -u origin main
```

In alternativa puoi trascinare i file nella pagina web del repository
("Add file → Upload files").

## Uso in locale, senza GitHub

Basta aprire `index.html` con un doppio clic nel browser: funziona tutto,
salvataggio automatico incluso. (Alcuni browser limitano IndexedDB su
`file://` in modo aggressivo; se noti che non salva, apri la pagina tramite un
piccolo server locale, ad esempio `python3 -m http.server`.)

## Struttura del repository

```
index.html                    la scheda (tutto qui: HTML, CSS, JS)
.github/workflows/deploy.yml  pubblicazione automatica su Pages
.nojekyll                     evita che GitHub processi il sito con Jekyll
.gitignore
README.md
```

## Note tecniche

- Nessuna dipendenza esterna, nessuna build: è puro HTML/CSS/JS.
- Storage: IndexedDB (database `dnd-schede`, store `personaggi`); l'ultimo
  personaggio aperto è ricordato in `localStorage`.
- Ottimizzata anche per tablet (layout a due colonne in orizzontale, controlli
  più grandi per il tocco).
