# ProjectWork-2026

ProjectWork-2026 è una web app gestionale locale costruita come SPA per XAMPP, con interfaccia HTML/CSS/JS e backend PHP + MySQL.

## Descrizione

Il progetto include moduli per:
- Fatturazione e pro-forma
- Scadenziario pagamenti
- Note spese con upload di scontrini
- Time tracker e work log
- Archivio documenti
- CRM/lead management

## Tecnologie

- HTML5, CSS3, JavaScript vanilla
- PHP 7/8 per API e logica server
- MySQL per database relazionale
- XAMPP come ambiente di sviluppo locale

## Struttura del repository

- `index.html` — entry-point che carica il contenuto principale
- `HTML/` — template delle pagine interne
- `CSS/` — file di stile
- `JS/` — script client-side e logica interattiva
- `PHP/` — script backend, connessione DB, upload file
- `SQL/` — schema del database e dump di esempio
- `uploads/` — archiviazione file caricati (scontrini, documenti)

## Come avviare

1. Avvia XAMPP e abilita Apache e MySQL.
2. Copia la cartella `project-work26` in `C:\xampp\htdocs\` se non è già presente.
3. Importa gli script SQL in MySQL usando phpMyAdmin o la riga di comando:
   - `SQL/schema.sql`
   - `SQL/db_spese_faturazioni.sql`
   - `SQL/timetracker.sql`
4. Apri il browser su `http://localhost/project-work26/index.html`.

> Nota: per eseguire correttamente le funzioni PHP e il salvataggio dati, usa sempre un server locale come XAMPP.

## Convenzioni di sviluppo

- Evita framework frontend e toolchain Node.js.
- Mantieni le convenzioni italiane per date, valuta e testo.
- Preferisci modifiche minime e compatibili con l'ambiente XAMPP.

## File chiave

- `Project Work.md` — panoramica architetturale e descrizione dei moduli
- `PHP/config.php` — configurazione connessione database
- `PHP/db.php` — helper di accesso al database
- `JS/timetracker.js` — gestione cronometro e work log
- `HTML/spese_fornitori.html` — esempio di pagina caricata dal frontend

## Licenza

Progetto distribuito con licenza contenuta nel file `LICENSE`.
