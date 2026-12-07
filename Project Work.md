## **🚀 Progetto StartupFlow: Suite Gestionale**

## **👥 Tool**

* **Stack:** VS Code \+ Live Share (Collaborazione Real-time)  
* [link live share vscode](https://prod.liveshare.vsengsaas.visualstudio.com/join?2CF9F870E1E8254069C68BEE69776EA7003D)

---

## **🏗️ Architettura Tecnica**

Il software è una **SPA (Single Page Application)** progettata per centralizzare l'amministrazione aziendale attraverso uno stack moderno:

* **Frontend:** HTML5/CSS3 (Grid/Flexbox) per una dashboard responsive e Mobile First.  
* **Interattività:** JavaScript Vanilla per calcoli real-time, AJAX/Fetch e Drag\&Drop.  
* **Backend:** PHP per la logica di business, gestione sessioni e upload file.  
* **Database:** MySQL relazionale per l'integrità dei dati tra clienti, fatture e log.

---

## **📋 Moduli Core & Implementazione**

| Modulo | Funzionalità | Dettagli Tecnici |
| :---- | :---- | :---- |
| **📑 Fatturazione** | Creazione pro-forma e calcoli automatici. | Logica JS per calcolo IVA/Imponibile; righe dinamiche in HTML. |
| **⏰ Scadenziario** | Monitoraggio pagamenti con alert visivi. | Confronto date in PHP; classi CSS dinamiche (`.scaduto`, `.pagato`). |
| **📦 Note Spese** | Tracking costi operativi e archiviazione scontrini. | Sistema di upload file in PHP con salvataggio path su DB MySQL. |
| **🔥 Burn-Rate Meter** | Indicatore di sostenibilità finanziaria. | Query SQL `SUM` su entrate/uscite; barra di progresso JS. |
| **⏱️ Time-Tracker** | Cronometro per ore dedicate ai task. | Funzioni `setInterval()` in JS e salvataggio asincrono via AJAX. |
| **📂 Archivio Documenti** | Storage sicuro per contratti e NDA. | File system protetto (non pubblico) servito tramite script PHP. |
| **🎯 CRM Pipeline** | Gestione Lead e opportunità di vendita. | Layout a colonne con API **Drag & Drop** per cambio stato lead. |

---

## **🗄️ Struttura Database (Schema Relazionale)**

* **Utenti:** Login, password hash e ruoli.  
* **Clienti:** Anagrafica e status nel CRM.  
* **Fatture:** Relazione `1:N` con Clienti, gestione totali e flag pagamento.  
* **Documenti:** Mapping dei file fisici associati a ogni cliente.

---

## **🎯 Obiettivi Pedagogici (Skill-set)**

* **HTML/CSS:** Strutturazione di form complessi e Dashboard professionali.  
* **JavaScript:** Gestione dell'asincronicità e manipolazione avanzata del DOM.  
* **PHP:** Sicurezza (protezione SQL Injection/XSS) e gestione file system.  
* **MySQL:** Progettazione di database relazionali e query ottimizzate (JOIN).

## **📑 Appendice Tecnica: Esempi di Implementazione**

Di seguito sono riportati i frammenti di codice core utilizzati per le funzionalità principali del portale.

## **1\. JavaScript: Calcolo Real-Time (Modulo Fatturazione)**

*Gestisce il calcolo dinamico di IVA e Totale durante l'inserimento dei dati.*

| Codice JS |
| :---- |
| `const prezzoInput = document.querySelector('#prezzo'); const quantitaInput = document.querySelector('#quantita'); const displayTotale = document.querySelector('#totale-calcolato');`  `function calcolaFattura() {`   `const imponibile = prezzoInput.value * quantitaInput.value;`   `const iva = imponibile * 0.22;`   `const totale = imponibile + iva;`   `displayTotale.innerText = '€ ' + totale.toFixed(2); }`  `// Event listener per aggiornamento istantaneo [prezzoInput, quantitaInput].forEach(el => el.addEventListener('input', calcolaFattura));` |

---

## **2\. PHP: Logica Burn-Rate (Financial Health)**

*Calcola la sostenibilità finanziaria incrociando i dati del database.*

| Codice PHP |
| :---- |
| `// Calcolo delle uscite mensili tramite query SQL $sql = "SELECT SUM(importo) as totale FROM spese WHERE MONTH(data) = MONTH(NOW())"; $res = $conn->query($sql); $burn_rate = $res->fetch_assoc()['totale'];`  `$capitale_attuale = 50000; // Esempio dato statico $mesi_rimanenti = $capitale_attuale / $burn_rate;`  `echo "Sostenibilità stimata: " . round($mesi_rimanenti, 1) . " mesi.";` |

---

## **3\. SQL: Schema Relazionale (Database)**

*Definizione delle tabelle e delle chiavi esterne per l'integrità dei dati.*

| Codice SQL |
| :---- |
| `CREATE TABLE clienti (`   `id INT AUTO_INCREMENT PRIMARY KEY,`   `ragione_sociale VARCHAR(255),`   `p_iva VARCHAR(11) UNIQUE );`  `CREATE TABLE fatture (`   `id INT AUTO_INCREMENT PRIMARY KEY,`   `cliente_id INT,`   `totale DECIMAL(10,2),`   `is_paid BOOLEAN DEFAULT FALSE,`   `FOREIGN KEY (cliente_id) REFERENCES clienti(id) );` |

---

## **4\. CSS: Feedback Visivo (Scadenziario)**

*Stili per evidenziare lo stato dei pagamenti.*

| Codice CSS |
| :---- |
| `.scaduto {`   `color: #ff0000;`   `font-weight: bold;`   `animation: flash 1s infinite; }`  `@keyframes flash {`   `50% { opacity: 0.5; } }` |

---

