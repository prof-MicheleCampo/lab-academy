# Lab Academy – struttura iniziale

Applicazione autonoma React + Vite, predisposta per Netlify e Google Drive centrale.

## Requisiti

- Node.js 20 o successivo
- Account GitHub
- Account Netlify
- Progetto Google Cloud con Google Drive API abilitata
- OAuth 2.0 Client ID di tipo Web application

## Avvio locale

```bash
npm install
cp .env.example .env
npm run dev
```

Per testare le Netlify Functions in locale:

```bash
npm install -g netlify-cli
netlify dev
```

## Configurazione Google Cloud

1. Apri https://console.cloud.google.com/
2. Crea un progetto dedicato, ad esempio `Lab Academy`.
3. Abilita **Google Drive API**.
4. Configura la schermata di consenso OAuth.
5. Crea un OAuth Client ID di tipo **Web application**.
6. Aggiungi tra gli URI di reindirizzamento autorizzati:
   `https://TUO-SITO.netlify.app/.netlify/functions/google-oauth-callback`
7. Durante i test, aggiungi l'account amministratore tra gli utenti di test OAuth, se richiesto.

Lo scope usato è `https://www.googleapis.com/auth/drive.file`: permette all'app di creare e gestire i file e le cartelle creati/aperti con Lab Academy, senza ottenere accesso indiscriminato a tutto il Drive personale. La cartella principale viene creata dall'app stessa.

## Variabili d'ambiente Netlify

Inserisci in Netlify (Site configuration → Environment variables):

- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `GOOGLE_REDIRECT_URI`
- `OAUTH_STATE_SECRET` (stringa casuale lunga, almeno 32 caratteri)
- `DRIVE_ROOT_FOLDER_NAME` (facoltativo, predefinito `LAB_ACADEMY`)
- `GOOGLE_REFRESH_TOKEN` (si ottiene completando il flusso OAuth)

Non inserire mai segreti in file `VITE_*`, nel frontend o nel repository Git.

## Primo collegamento Drive

1. Pubblica il progetto su Netlify e imposta le prime cinque variabili (escluso il refresh token).
2. Apri il sito e premi **Configura collegamento Drive**.
3. Accedi con l'account Google centrale e autorizza l'app.
4. La pagina di callback mostra il refresh token una sola volta: copialo e salvalo nella variabile Netlify `GOOGLE_REFRESH_TOKEN`.
5. Esegui un nuovo deploy.
6. Torna su Lab Academy e premi **Verifica**. La funzione crea la cartella principale `LAB_ACADEMY` se non esiste.

## Stato di questa versione

Questa è la base tecnica iniziale: interfaccia, struttura React/Vite, funzioni Netlify per OAuth e verifica/creazione della cartella Drive. Non sono ancora implementati il caricamento e il salvataggio dei contenuti didattici, i ruoli completi, né i motori scientifici. Questi verranno aggiunti per fasi.

## Sicurezza e note operative

- Il refresh token è una credenziale sensibile: va conservato esclusivamente nelle variabili d'ambiente Netlify.
- La funzione iniziale di verifica Drive è una funzione di setup amministrativo. Prima di aprire l'app a docenti/studenti, le API di gestione dovranno essere protette da autenticazione e controllo del ruolo amministratore.
- Per un'app OAuth in modalità Testing, Google può far scadere i refresh token dopo 7 giorni per alcuni tipi di account/scope. Per un uso continuativo occorre configurare correttamente la schermata di consenso e verificare i requisiti di pubblicazione/verifica Google.
- La prima versione utilizza `drive.file`, scelta più restrittiva rispetto all'accesso completo a Drive.
- Le attività verranno archiviate su Drive in formati strutturati (JSON e allegati), non in Supabase.
