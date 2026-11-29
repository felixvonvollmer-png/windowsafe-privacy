---
title: Informativa sulla privacy di WindowSafe
lang: it
---

# Informativa sulla privacy di WindowSafe

**Testo tradotto automaticamente. In caso di dubbio vale la versione inglese: https://felixvonvollmer-png.github.io/windowsafe-privacy/privacy-en.html**

Versione 0.1.1 · Ultimo aggiornamento: 29 novembre 2026

WindowSafe è un'estensione di Firefox che conserva una copia di sicurezza locale delle tue finestre e schede normali, così puoi riaprire una finestra andata persa. Questa pagina spiega in parole semplici cosa salva e cosa non salva.

**In breve:** WindowSafe funziona solo sul tuo computer. Non ha server, account, tracciamento né analisi, e l'estensione stessa non invia nulla da nessuna parte.

## Cosa salva WindowSafe

Per le tue finestre normali di Firefox salva:

- gli indirizzi (URL) e i titoli delle schede aperte e il loro ordine
- i gruppi di schede e se una scheda è bloccata o con l'audio disattivato
- il container di una scheda (se usi i container di Firefox)
- dimensione e posizione della finestra
- il nome della finestra e il gruppo di finestre che assegni in WindowSafe

## Dove viene salvato

- **Nel tuo profilo Firefox**, nell'archivio proprio dell'estensione (un database IndexedDB), più alcuni indicatori di sessione di breve durata.
- **Come file**: un backup giornaliero nella cartella dei download di Firefox (sottocartella `WindowSafe`) e le esportazioni che crei tu stesso in una posizione a tua scelta.

Questi dati e file salvati **non sono cifrati**. Contengono indirizzi e titoli delle schede, che possono essere sensibili (per esempio indirizzi di pagine interne o personali). Conserva i file dove conservi gli altri file personali.

## Cosa WindowSafe non salva mai

- finestre private (l'estensione non può essere eseguita al loro interno)
- contenuti delle pagine
- password
- cookie (vedi la nota sulle autorizzazioni qui sotto)
- cronologia di navigazione
- qualsiasi cosa tu digiti nelle pagine web

## Nessuna trasmissione

WindowSafe non invia i tuoi dati da nessuna parte. L'estensione non contiene richieste di rete, non carica codice remoto e dichiara "nessuna raccolta di dati" nel proprio manifest. L'importazione legge solo un file che scegli tu e non sostituisce né elimina mai i dati esistenti.

## Autorizzazioni e perché servono

- `tabs`: leggere finestre e schede (indirizzo, titolo, ordine, stato bloccato) per salvarle e riaprirle.
- `tabGroups`: salvare e ripristinare i gruppi di schede.
- `sessions`: contrassegnare le finestre con i marcatori propri di Firefox, così che una finestra venga riconosciuta di nuovo dopo un riavvio.
- `storage`, `unlimitedStorage`: conservare la registrazione locale; i profili grandi richiedono più della quota predefinita.
- `alarms`: pianificare il backup giornaliero e i nuovi tentativi senza tenere l'estensione sempre in esecuzione.
- `downloads`: scrivere il backup giornaliero e le tue esportazioni come file e gestire solo i file di backup di WindowSafe.
- `contextualIdentities`: leggere l'elenco dei container, così che una finestra venga riaperta nel container giusto.
- `cookies`: Firefox fornisce il container di una scheda solo con questa autorizzazione. WindowSafe la usa solo a questo scopo e non legge, non salva e non modifica mai i cookie.

WindowSafe non richiede accesso ai siti web.

## Eliminare i tuoi dati

- **Rimuovere l'estensione** elimina l'archivio dell'estensione nel tuo profilo.
- I **file di backup** nella cartella dei download (sottocartella `WindowSafe`) e le **esportazioni** sono file normali. Non vengono eliminati quando rimuovi l'estensione; eliminali tu stesso.

## Link esterni (solo se fai clic)

WindowSafe contiene due link. Non viene contattato nulla finché non fai clic su di essi.

- **Feedback**: apre un modulo Google. Ciò che scrivi lì arriva allo sviluppatore ed è trattato da Google; si applica l'informativa sulla privacy di Google. Il modulo non chiede un indirizzo e-mail; non inserire dati personali né nulla che non vuoi condividere.
- **Dona**: apre PayPal. Si applica l'informativa sulla privacy di PayPal; WindowSafe non riceve alcun dato di pagamento.

## Minori

WindowSafe è un'utilità generica e non si rivolge ai minori. Non raccoglie dati personali da nessuno.

## Modifiche

Se questa informativa cambia, la nuova versione sarà pubblicata insieme all'estensione e la data qui sopra sarà aggiornata.

## Contatto

Per domande, segnalazioni di errori e idee, usa il modulo di feedback: https://forms.gle/yt7xFvQc5UJGzPXV7

Il modulo non chiede un indirizzo e-mail né altri dati personali. Non inserirne.

---

[English](privacy-en.html) · [Deutsch](privacy-de.html) · [All languages](index.html)
