---
title: Domande frequenti
description: Risposte alle domande frequenti su Adobe Brand Concierge.
role: User,Admin
level: Beginner
TQID: https://experienceleague.adobe.com/R-s7wgJ5jtCXnBiLMVdW-6db7cTgSgaJwq4x6IlEJqY
product_v2:
  - id: b6ee73fe-bdc6-47d9-99a2-80194514dd40
    internal-label: Brand Concierge
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 3b8de3b1e81e084333b7f6d2602494d13152780b
workflow-type: tm+mt
source-wordcount: '2782'
ht-degree: 1%
---
# Domande frequenti

Leggi questa sezione per le risposte alle domande più frequenti su Brand Concierge.

## Generale

### Perché utilizzare Brand Concierge? Quale problema risolve?

Adobe Brand Concierge è una piattaforma di conversazione dinamica che aiuta i brand a coinvolgere gli acquirenti attraverso conversazioni personalizzate, guidandoli dall’individuazione di prodotti o servizi al passaggio successivo nel loro percorso di acquisto. Anziché richiedere agli acquirenti di navigare su più pagine e di connettere le informazioni da soli, consente loro di descrivere le proprie esigenze, esplorare opzioni e intraprendere azioni rilevanti all’interno della conversazione.

Brand Concierge combina le tue origini di conoscenza configurate con il contesto della conversazione e i dati dei clienti disponibili attraverso integrazioni configurate per rendere l’esperienza rilevante per l’acquirente. I visitatori possono porre domande, confrontare le offerte e continuare a esplorare in base ai loro interessi e requisiti. Con le competenze e le integrazioni appropriate configurate, possono anche aggiungere prodotti a un carrello tramite l’integrazione nativa Adobe Commerce MCP (Model Context Protocol), completare i moduli tramite un’integrazione standard, prenotare una riunione o connettersi con un rappresentante umano.

Il tuo team configura le origini di conoscenza, l’espressione del brand, le competenze e le integrazioni che modellano questa esperienza. Brand Concierge valuta anche le conversazioni e consiglia gli aggiornamenti per aiutare il tuo team a migliorarlo nel tempo. L’obiettivo è semplificare il percorso di acquisto collegando le azioni di individuazione, decisionali e conversione in un’esperienza di conversazione coerente e allineata al brand.

### Quali sono le differenze tra Brand Concierge e i chatbot?

Brand Concierge utilizza l’intelligenza artificiale generativa per rispondere alle domande dei visitatori provenienti dalle origini di conoscenza configurate dal moderatore, anziché affidarsi a risposte fisse e basate su script o a risultati web generici. Per informazioni sulla configurazione del contenuto utilizzato per rispondere alle domande, vedere [Creare e gestire origini di conoscenza per Brand Concierge](knowledge-sources/knowledge-sources.md).

### Posso utilizzare Brand Concierge sia per B2C che per B2B?

Sì. I casi di utilizzo includono:

* **B2C:** individuazione prodotto, assistenza acquisti, supporto clienti, consigli personalizzati.
* **B2B:** Valutazioni guidate, confronti di funzionalità, pianificazione delle riunioni, routing del rappresentante commerciale, prenotazione delle consulenze.

### Quali settori possono utilizzare Brand Concierge?

Brand Concierge può essere utilizzato in una vasta gamma di settori, tra cui retail ed e-commerce, viaggi e ospitalità, servizi finanziari, sanità (con controlli di conformità), media e intrattenimento, tecnologia e software. In sostanza, qualsiasi settore che aiuti i clienti a trovare informazioni e prendere decisioni può trarre vantaggio dall&#39;implementazione di Brand Concierge.

### Brand Concierge deve trovarsi sullo stesso dominio del mio sito web?

No. Brand Concierge è indipendente dal dominio: l’istanza non deve necessariamente corrispondere al dominio del sito in cui è implementata.

## Dati e privacy

### I dati del cliente sono sicuri?

Sì. Brand Concierge garantisce la sicurezza dei dati dei clienti aderendo alle normative RGPD e CCPA, elaborando i dati sull’infrastruttura sicura di Adobe, fornendo un controllo sull’utilizzo dei dati e salvaguardando le conversazioni attraverso la crittografia e la registrazione dei controlli.

Tutte le conversazioni avvengono sulle tue proprietà, non sui server di terze parti.

### I dati dei clienti rimangono nella mia area geografica?

Sì. Brand Concierge si basa sulla residenza dei dati, in modo che i dati personali raccolti durante una conversazione, ad esempio un nome, un indirizzo e-mail o un indirizzo di posta, rimangano locali in linea con le normative regionali applicabili.

### Quali origini dati è possibile connettere?

È possibile connettere i seguenti tipi di origini dati a Brand Concierge:

| Tipo di Source dati | Origini/Dettagli disponibili |
|------------------|---------------------------|
| **Prodotto e contenuto** | Cataloghi di prodotti<br>Sistemi di inventario<br>Knowledge base e documentazione<br>Contenuto del sito web tramite caricamento URL CSV<br>Contenuto Adobe Experience Manager<br>Dati Adobe Commerce |
| **Dati cliente** | Profili Adobe Experience Platform<br>Dati sul comportamento di Adobe Analytics<br>Attributi del cliente di prime parti<br>API di terze parti (configurate) |
| **Formato file CSV** | Una colonna contenente gli URL del sito Web<br>Brand Concierge scansiona gli URL ed estrae automaticamente il contenuto<br>Elaborazione in tempo reale degli aggiornamenti dello stato<br>È possibile caricare più file CSV per aree di contenuto diverse |

Tutti i dati seguono le tue regole di governance.

### I clienti possono rinunciare alla personalizzazione?

Sì. I clienti che rinunciano ricevono risposte utili senza dover personalizzare il comportamento. Configura la gestione delle rinunce in base alle tue politiche sulla privacy.

### Ci sono implicazioni relative al consenso o alla privacy?

Sì. **Dati sulla conversazione:** se la conversazione include informazioni personali o identificabili, la raccolta, l&#39;archiviazione e l&#39;utilizzo devono essere conformi alle politiche relative al consenso e alla privacy (ad esempio, GDPR, CCPA). **Analytics:** Quando Concierge invia eventi ad Experience Platform o Analytics, questi possono essere soggetti al consenso e alla governance esistenti (ad esempio, stringhe di consenso, etichette di utilizzo dei dati). Consigliamo di trattare Concierge come qualsiasi altra esperienza digitale di prima parte: assicurati che il banner e le preferenze di consenso del tuo sito coprano i dati e le analisi di conversazione e chat e allineino i dati dell’evento alla tua strategia di consenso. Richiedi una revisione legale e di conformità prima del lancio.

## Profili e personalizzazione

### I visitatori possono continuare una conversazione quando si spostano tra le pagine?

Le conversazioni permanenti consentono ai visitatori di continuare una conversazione Brand Concierge tra pagine all’interno dello stesso dominio e della stessa sessione. Una sessione termina dopo 30 minuti di inattività e una modifica del giorno di calendario avvia una nuova sessione. Questa continuità non si estende su più domini ed è diversa dalla memoria di conversazione a lungo termine. Conferma l’abilitazione della conversazione permanente per la distribuzione prima di affidarti alla continuità tra pagine diverse.

### Concierge utilizza i profili cliente (ad esempio, Real-Time CDP) per adattare le risposte? Cosa succede se il visitatore è parte di un percorso?

Brand Concierge può personalizzare le risposte utilizzando il contesto di conversazione e i dati dei clienti disponibili tramite integrazioni configurate. Ciò include la ricerca e la personalizzazione dei profili tramite un’integrazione nativa con Adobe Real-Time Customer Data Platform (Real-Time CDP). I dati cliente disponibili dipendono dalle integrazioni configurate per la distribuzione. Le risposte in base allo stato del percorso non sono attualmente supportate.

## Rollout e timeline

### Quanto tempo ci vuole in genere per andare &quot;live&quot;?

Grazie al lavoro in parallelo e alla collaborazione attiva, molte implementazioni vengono pubblicate in circa 6-9 settimane. La gestione temporanea può iniziare rapidamente una volta che gli input (URL, catalogo, linee guida del brand) sono pronti. Dopo l’impostazione dell’accordo e della produzione, puoi passare attraverso il tuning della qualità e un rollout controllato (ad esempio, 5%, quindi scalabilità al 100% in circa una settimana).

## Configurazione e controllo

### L’aggiunta di un URL del sito web include tutte le pagine collegate e PDF?

No. Un’origine di conoscenza dei collegamenti al sito web scansiona gli URL forniti singolarmente, in un file CSV o tramite una mappa del sito. Non acquisisce automaticamente ogni collegamento su una pagina aggiunta. Per includere un PDF collegato da tale pagina, fornisci anche l’URL di PDF. Questo ambito si applica ai collegamenti ai siti web, non all’indice di IA per la gestione dei contenuti di AEM connesso. Consulta [Creare un&#39;origine di conoscenza dei collegamenti al sito Web](knowledge-sources/knowledge-sources.md#create-a-website-links-knowledge-source).

### Brand Concierge ripeterà una risposta approvata parola per parola?

Non necessariamente. Brand Concierge compone le risposte dalle proprie origini di conoscenza configurate; incluse le domande frequenti fornisce informazioni, non uno script di risposta fisso. Non trattare l’acquisizione delle domande frequenti o le istruzioni di risposta come garanzia di una formulazione letterale. Consulta [Creare e gestire origini di conoscenza per Brand Concierge](knowledge-sources/knowledge-sources.md).

### Posso migliorare le risposte senza ridistribuire il codice del sito web?

Sì. Rivedi le conversazioni e i feedback, individua le informazioni di origine mancanti o le lacune nelle istruzioni e salva le corrispondenti modifiche delle origini di conoscenza o delle istruzioni nel Compositore. Consenti il completamento dell&#39;elaborazione dell&#39;origine richiesta, quindi verifica le modifiche salvate nei set di anteprima e valutazione. Per una console già attiva, effettua la convalida in un ambiente di test prima di applicare le modifiche alla produzione. Queste modifiche di configurazione salvate non richiedono la ridistribuzione del codice del sito Web; le modifiche al client Web o al codice di integrazione sono separate. Vedi [Migliorare le risposte utilizzando conversazioni e valutazioni](concierge-management/concierge-management.md#improve-responses-using-conversations-and-evaluations).

### In che modo le query di ricerca sito possono contribuire a migliorare il concierge?

Rivedi manualmente le query di ricerca dei siti de-identificate per identificare le informazioni di cui i visitatori hanno bisogno e le lacune nei contenuti. Il rappresentante Select effettua query come domande di valutazione e fornisce le risposte previste in base alle tue conoscenze. Utilizza i risultati per perfezionare il contenuto o le istruzioni sorgente e rieseguire il test. Vedi [Migliorare le risposte utilizzando conversazioni e valutazioni](concierge-management/concierge-management.md#improve-responses-using-conversations-and-evaluations).

### Come posso controllare la voce del brand?

Puoi controllare la voce del brand direttamente nell’interfaccia utente configurando elementi come il tono (da formale a informale), il linguaggio (da semplice a tecnico) e la personalità (ad esempio utile, entusiasta o professionale). Inoltre, puoi definire modelli di risposta utilizzando modelli ed esempi e stabilire guardrail per applicare regole di conformità e limiti. Inizia con i prompt di riferimento di Adobe e personalizza queste impostazioni per riflettere l’identità unica del tuo marchio.

### Esistono protezioni di sicurezza integrate oltre a quelle configurate?

Sì. I guardrail di sicurezza, insieme ai filtri per contenuto e profanità, vengono applicati a livello di sistema indipendentemente dalla configurazione. Tutto ciò che è specifico per il tuo marchio o settore può essere sovrapposto tramite le istruzioni che configuri.

### Cosa succede quando Brand Concierge non è in grado di rispondere a una domanda?

È possibile configurare i comportamenti di fallback per determinare la risposta di Brand Concierge quando non è in grado di rispondere a una domanda. Le opzioni includono la visualizzazione di un messaggio aggraziato di tipo &quot;Non posso fare a meno di&quot;, suggerimenti di domande alternative, collegamento a risorse self-service o inoltro automatico della richiesta a un agente umano. Scegli cosa funziona meglio per il tuo marchio.

### Posso personalizzare il design visivo?

Sì. Personalizza tutti gli elementi visivi, tra cui:

* Colori e marchio
* Caratteri e composizione tipografica
* Stili pulsante
* Posizionamento widget
* Layout schede
* Formattazione risposta

Gli SDK forniscono componenti predefiniti e opzioni di personalizzazione complete.

### Quanto tempo richiede la configurazione?

La durata della configurazione può dipendere dal tipo di implementazione. L’implementazione di base, che include un catalogo di prodotti esistente, il contenuto delle domande frequenti standard e le impostazioni predefinite, può richiedere circa 3-5 giorni. D’altra parte, il completamento di implementazioni avanzate con integrazioni personalizzate, ampia personalizzazione, flussi di lavoro complessi e regole di conformità personalizzate può richiedere circa 2-4 settimane.

### Come funzionano l’anteprima e il test?

Brand Concierge include strumenti di test incorporati:

| Strumento di prova | Funzioni |
|--------------|----------|
| **Modalità anteprima** | Simula le conversazioni con i clienti<br>Modifica le impostazioni in tempo reale<br>Visualizza le modifiche all&#39;istante<br>Condividi i collegamenti di anteprima con il tuo team |
| **Visualizzazione Tester** | Valuta le risposte con miniature in alto/in basso<br>Fornisci un feedback strutturato in 4 categorie<br>Aggiungi commenti dettagliati<br>Tieni traccia del feedback nella dashboard |

Tutti i test vengono eseguiti prima della distribuzione ai clienti.

### I clienti possono programmare riunioni con il nostro team?

Sì. I clienti possono pianificare riunioni con il tuo team o avviare una chat in diretta con un rappresentante utilizzando l&#39;abilità **Trasferimento alle vendite** con le integrazioni **Prenotazione riunione** e **Chat in diretta**. I rappresentanti collegano il calendario e impostano la disponibilità in Adobe Marketo Qualifier. Scegli il modo in cui i visitatori vengono indirizzati a loro, quindi attivi l’abilità in Compositore e definisci gli intenti che lo attivano. Una volta configurata, i clienti possono richiedere una riunione o una chat in tempo reale durante una conversazione senza uscire dalla chat. Consulta [Prenotazione chat e riunione in tempo reale](sales-handoff/overview.md).

### Come vengono generate le coppie domande e risposte iniziali nella knowledge base?

In modalità di generazione automatica, Brand Concierge utilizza contenuti scartati dal tuo sito per generare un set iniziale di coppie Q&amp;A. Da qui puoi rivedere e modificare le domande e risposte generate in base alle tue competenze prima che vengano pubblicate.

### La knowledge base rimane aggiornata quando il sito cambia?

Sì. I contenuti possono essere aggiornati regolarmente o manualmente in qualsiasi momento, in modo da eliminare dalla knowledge base i contenuti obsoleti o rimossi, ad esempio collegamenti interrotti, pagine ritirate, modifiche dei prezzi o prodotti interrotti.

### Chi gestisce la pronta progettazione?

I consulenti Adobe gestiscono la progettazione dei prompt in background:

1. Rispondi alle domande sulla configurazione nella pagina Abilità.
1. Fornisci conoscenze sul prodotto, regole aziendali ed evita parole chiave.
1. Invia i tuoi input.
1. I consulenti Adobe utilizzano le risposte fornite per richiedere suggerimenti ottimizzati per gli ingegneri.
1. Le modifiche si riflettono automaticamente nel portinaio.

In questo modo il tuo concierge utilizza i pattern di prompt di IA basati sulle best practice, mantenendo al contempo i requisiti del brand specifici.

## Espressione e tono del brand

### Se nell’espressione del marchio definisco &quot;giocoso ed entusiasta&quot;, l’intelligenza artificiale lo farà in modo eccessivo?

Può. Alcuni clienti hanno riferito che l’intelligenza artificiale tende a esagerare l’entusiasmo quando impostata su &quot;giocosa ed entusiasta&quot;, ad esempio punti esclamativi doppi o superlativi forti. Per il pubblico regolamentato o medico (ad esempio, il pharma, la nutrizione della prima vita), consigliamo di comporre entusiasmo e giocosità mantenendo il tono conversazionale e informale. Utilizza impostazioni moderate e sintonizza in base al feedback; per i settori regolamentati, spendi verso &quot;conversazionale&quot; piuttosto che &quot;entusiasta&quot;.

## Prestazioni e analisi

### Come posso misurare il successo?

Puoi misurare il successo utilizzando la dashboard di Brand Concierge. Utilizza la dashboard per tenere traccia di metriche quali:

| Metrica | Cosa Traccia |
|--------|----------------|
| **Coinvolgimento** | Volume di conversazione, durata della sessione |
| **Soddisfazione** | Punteggi sentiment, valutazioni di feedback |
| **Conversione** | Tassi di acquisto per assistiti e non assistiti |
| **Argomenti** | Domande e richieste più comuni |
| **Handoff** | Tassi e motivi di escalation |
| **Prestazioni** | Precisione della risposta, tempo di risoluzione |

Puoi anche eseguire l’integrazione con Adobe Analytics per analisi più approfondite.

### Quanto velocemente risponde Brand Concierge a un visitatore?

Il tempo di risposta tipico è di circa 2-3 secondi.

### Cosa devo fare se il sentiment cade?

Se noti un calo nel sentiment, indaga le cause sottostanti esaminando le query recenti non riuscite, verificando eventuali vuoti di contenuto, analizzando i feedback negativi, testando il tono appropriato e verificando eventuali problemi tecnici. Una volta identificate le cause principali, affrontarle tempestivamente e continuare a monitorare i miglioramenti.

## Integrazione e assistenza tecnica

### Perché il portinaio funziona nell’anteprima del Compositore ma non viene visualizzato sul mio sito web?

Un’anteprima del Compositore funzionante non sostituisce la configurazione della superficie di distribuzione. Aggiungi e salva le regole del dominio e del percorso previste in modo che includano la pagina del sito web che stai testando. Verifica anche lo script installato e la configurazione dello stream di dati prevista. Una risposta HTTP corretta da sola non stabilisce che il portinaio è stato selezionato per la pagina. Vedere [Configurare la superficie](deployment/deployment.md#configure-the-surface) e [Verificare la distribuzione](deployment/deployment.md#verify-the-deployment).

### Come devo valutare il caricamento dello script e il suo impatto sul mio sito web?

Misura le pagine rappresentative con e senza Brand Concierge Web SDK e Web Client, incluse le visite iniziali e ripetute. Confrontare i byte degli script trasferiti, la reattività della pagina e il tempo intercorso tra l&#39;apertura della console e lo stato pronto. Se valuti il caricamento durante un periodo di inattività o alla prima interazione, pondera la responsività della pagina rispetto all’attesa aggiuntiva quando il visitatore apre il portinaio. Mantenere lo script documentato, la configurazione e l&#39;ordine di inizializzazione; non si devono assumere dimensioni del bundle, latenza o impostazioni di ritardo fisse. Vedere [Installazione di Web SDK e Web Client](developer-customization-guide.md#installation).

### L’integrazione nativa di Commerce richiede un’esportazione del catalogo?

No. Il percorso di individuazione nativo di Adobe Commerce utilizza Catalog Service e Live Search tramite Commerce MCP. Quando un’abilità chiama l’integrazione, cerca le informazioni tramite i servizi Commerce connessi anziché utilizzare un flusso di lavoro di esportazione/importazione catalogo. Configura la connessione Commerce pertinente e collegala alle abilità che richiedono l’accesso al catalogo. Le informazioni restituite riflettono i dati disponibili tramite tali servizi, inclusa l’elaborazione dell’indicizzazione e dell’aggiornamento; una ricerca in tempo reale non garantisce che sia già disponibile una modifica a monte. Consulta [Configurare le integrazioni](concierge-management/concierge-management.md#configure-integrations).

### Brand Concierge è in grado di eseguire transazioni specifiche?

Le azioni specifiche per l’azienda dipendono dalle integrazioni e dalle funzionalità di back-end disponibili per il concierge. Se il servizio richiesto non è disponibile tramite un’integrazione esistente, è necessaria assistenza tecnica per collegarlo tramite un’API, MCP o un’integrazione agente come A2A. Configura l’abilità pertinente per utilizzare tale integrazione. L’aggiunta di una sola istruzione di annullamento o rimborso non crea la funzionalità di back-end né stabilisce il supporto nativo per tale transazione. Vedi [Funzionalità e limiti](skills-and-integrations.md#capabilities-and-limits-the-self-serve-boundary).

### Brand Concierge può funzionare come un sistema di recupero di generazione aumentata (RAG) sui miei contenuti e dati?

Sì. Brand Concierge crea un livello RAG in base alla conoscenza che acquisisce. Quando un’origine di conoscenza viene creata da URL o una mappa del sito, Brand Concierge raccoglie il contenuto e ne crea un database vettoriale dietro le quinte.

### Ho bisogno di altri prodotti Adobe?

No, ma migliorano le prestazioni:

| Opzione di integrazione | Funzionalità |
|-------------------|--------------|
| **Autonomo** | Compatibile con il catalogo e il contenuto dei prodotti |
| **Con Adobe Experience Platform** | Profili cliente unificati<br>Personalizzazione avanzata<br>Coerenza cross-channel |
| **Con Adobe Commerce** | Inventario in tempo reale<br>Storico ordini<br>Integrazione carrello |
| **Con Adobe Experience Manager** | Gestione dei contenuti<br>Aggiornamenti dinamici<br>Supporto multisito |

### Come funziona l’integrazione Adobe Commerce e supporta Commerce as PaaS?

Brand Concierge si connette ad Adobe Commerce tramite Adobe Commerce MCP (Model Context Protocol). Ciò include il supporto nativo per i clienti che eseguono Commerce come PaaS, che copre una serie di casi d’uso di base self-service; varianti più complesse o personalizzate potrebbero richiedere un lavoro di back-end aggiuntivo.

### Brand Concierge supporta gli acquisti oltre la navigazione del catalogo e i consigli?

Brand Concierge supporta l’individuazione dei prodotti e l’aggiunta di prodotti a un carrello tramite l’integrazione nativa Adobe Commerce MCP (Model Context Protocol). Le competenze pertinenti e l’integrazione di Commerce MCP devono essere configurate per la distribuzione. Pagamento è un miglioramento futuro pianificato.

### Cosa succede se il mio sito non è su Adobe?

Brand Concierge funziona con qualsiasi piattaforma. JavaScript SDK si integra con qualsiasi sito web e gli SDK per dispositivi mobili funzionano con qualsiasi back-end dell’app.

### Come funziona la consegna degli agenti?

Quando viene attivato il trasferimento dell’agente, Brand Concierge trasferisce all’agente la cronologia completa delle conversazioni, il profilo cliente e l’ID, l’intento identificato, i dettagli dei prodotti discussi e qualsiasi tentativo di risoluzione. In questo modo gli agenti hanno un contesto completo e possono continuare la conversazione senza interruzioni, senza richiedere ai clienti di ripetere le informazioni.

### Posso supportare più lingue?

Brand Concierge supporta 10 lingue di risposta testuale: inglese, spagnolo, francese, tedesco, italiano, portoghese brasiliano, cinese semplificato, cinese tradizionale, giapponese e coreano. Select la lingua di risposta al momento della creazione del portinaio. Questo elenco descrive le risposte testuali, non il supporto del linguaggio vocale. Consulta [Funzionalità multilingue](../getting-started/multilingual-capabilities.md).

### Posso tracciare eventi personalizzati da Brand Concierge nella mia analisi?

Sì. Il portinaio espone funzioni di callback lato client che si attivano quando un visitatore si coinvolge con esso, quindi sta a te scegliere quali eventi attivare o tracciare.
