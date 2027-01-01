+++
title = "Collegarsi da remoto al proprio Mac in modo sicuro"
date = 2027-01-04T07:00:00+01:00
episodeNumber = 88
slug = "88"
audioUrl = ""
spreakerEpisodeId = "77339212"
duration = "52:30"
description = "Come si lavora da un MacBook Air su un Mac Studio con due monitor? Filippo e Roberto mostrano come usare Condivisione schermo, scegliere chi può accedere al Mac e riavviarlo con FileVault attivo. Per aiutare un familiare bastano Messaggi e FaceTime."
tags = ["mac", "macos", "sicurezza", "accesso-remoto", "iphone", "ipad"]
draft = false

[params]
hasTranscript = true
guest = ""
youtubeId = "MrcuDgGbPzo"
+++

> Come si lavora da un MacBook Air su un Mac Studio con due monitor? Filippo e Roberto mostrano come usare Condivisione schermo, scegliere chi può accedere al Mac e riavviarlo con FileVault attivo. Per aiutare un familiare bastano Messaggi e FaceTime.

## Note dell’episodio

- Apple spiega dove abilitare il servizio e come scegliere gli utenti autorizzati. [Attivare o disattivare la condivisione dello schermo del Mac](https://support.apple.com/it-it/guide/mac-help/mh11848/mac)
- La guida illustra come salvare una connessione e come regolare la risoluzione dello schermo virtuale. [Condividere lo schermo di un altro Mac](https://support.apple.com/it-it/guide/mac-help/mh14066/mac)
- I requisiti di rete e le condizioni in cui macOS oscura i monitor del Mac remoto. [Opzioni di tipi di condivisione dello schermo sul Mac](https://support.apple.com/it-it/guide/mac-help/mchl1883115d/mac)
- Dal Finder si può anche aprire una cartella condivisa su un Mac, un PC Windows o un NAS. [Connettere il Mac a server e computer condivisi](https://support.apple.com/it-it/guide/mac-help/mchlp1140/mac)
- Per mantenere sveglio il Mac mentre si è fuori casa, la scaletta della puntata suggerisce un’app gratuita. [Amphetamine sul Mac App Store](https://apps.apple.com/it/app/amphetamine/id937984704?mt=12)
- Filippo usa Tailscale per raggiungere i suoi Mac quando è fuori dalla rete di casa. La configurazione è il tema della puntata successiva. [Installare Tailscale su macOS](https://tailscale.com/docs/install/mac)
- Per sbloccare il disco dopo un riavvio via SSH occorre preparare il Mac prima di partire. [Consentire a un computer remoto di accedere a Mac](https://support.apple.com/it-it/guide/mac-help/mchlp1066/mac) · [Introduzione a FileVault](https://support.apple.com/it-it/guide/deployment/dep82064ec40/web)
- Come chiedere a un’altra persona di mostrare lo schermo durante una conversazione. [Messaggi su Mac](https://support.apple.com/it-it/guide/messages/icht11883/mac) · [Messaggi su iPhone](https://support.apple.com/it-it/guide/iphone/iph861568c10/ios) · [Messaggi su iPad](https://support.apple.com/it-it/guide/ipad/ipad3e06a37a/ipados)
- Apple distingue la condivisione dello schermo dal controllo remoto e indica le limitazioni per l’Unione europea. [FaceTime su iPhone](https://support.apple.com/it-it/guide/iphone/iph5d70f34a3/ios) · [FaceTime su iPad](https://support.apple.com/it-it/guide/ipad/ipada92df253/ipados)
- L’app che permette di usare l’iPhone dal Mac e l’assistente di cui Roberto parla a fine puntata. [Duplica iPhone](https://support.apple.com/it-it/120421) · [Skydive su Mac e Windows](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows)

## Sinossi[^sinossi-ai]

### 1. Il Mac in ufficio e i computer senza monitor

Roberto ha risolto il problema dell’accesso remoto portandosi dietro il portatile. Con la connessione che ha a casa, anche spostare un file di pochi megabyte può richiedere parecchio tempo. Filippo gli propone un’alternativa per i backup fuori sede. Potrebbe lasciare un Mac mini a casa dei suoceri, dove la linea è migliore, e raggiungerlo da casa.

Filippo ha cominciato a usare la condivisione dello schermo per lavorare da casa sul computer dell’ufficio. Oggi la usa anche quando i due Mac sono a pochi metri di distanza. In casa ha due o tre computer senza monitor né tastiera. Per aprire un’app o modificare un’impostazione gli basta un altro Mac collegato alla stessa rete, via Wi-Fi o cavo.

> «E io li governo, tra virgolette, utilizzando un altro Mac, in pratica.»\
> — Filippo, 05:13

Prima di uscire, Filippo si assicura che il Mac resti acceso e raggiungibile anche quando il monitor si spegne. Per collegarsi da fuori casa usa Tailscale. Nella puntata 88 mostra come preparare il computer e provare l’accesso nella rete locale. Nella successiva spiegherà come mettere in comunicazione i due Mac attraverso internet.

### 2. Attivare Condivisione schermo e scegliere chi può entrare

Sul Mac che resterà in ufficio, Filippo apre **Impostazioni di Sistema → Generali → Condivisione**. Nella prima schermata i numeri indicano dove trovare le due voci. Nella seconda è evidenziato l’interruttore **Condivisione schermo**, tra Condivisione file multimediali e Cache dei contenuti.

[![In Impostazioni di Sistema, il numero 1 indica Generali nella barra laterale e il 2 indica Condivisione nel pannello di destra.](generali-condivisione.png)](generali-condivisione.png)

*Sul Mac da controllare, apri Generali e scegli Condivisione.*

[![La riga Condivisione schermo è evidenziata tra Condivisione file multimediali e Cache dei contenuti. A destra ci sono l’interruttore e il pulsante informazioni.](attiva-condivisione-schermo.png)](attiva-condivisione-schermo.png)

*Attiva la terza voce e fai clic sulla ⓘ per scegliere chi può accedere.*

Il pulsante **ⓘ** accanto all’interruttore apre le opzioni di accesso. Nell’esempio Filippo ha scelto **Solo questi utenti** e nell’elenco compare il gruppo Amministratori. Roberto chiede se convenga autorizzare un solo utente standard. Con quell’account si possono svolgere le attività quotidiane, mentre per le operazioni riservate agli amministratori servono credenziali aggiuntive.

[![Condivisione schermo è attiva. Le richieste di controllo da parte di chiunque e l’accesso VNC tramite password sono disattivati. L’elenco degli utenti ammessi contiene solo il gruppo Amministratori.](accesso-vnc-utenti.png)](accesso-vnc-utenti.png)

*Con Solo questi utenti puoi aggiungere un account o un gruppo usando il pulsante + in basso a sinistra.*

Chi usa un visualizzatore VNC su Windows o Linux può aver bisogno dell’opzione che consente il controllo tramite password. Filippo fa notare che quella password è comune a chi la conosce. Per collegarsi da un altro Mac con l’app di Apple usa invece le credenziali del singolo account autorizzato. La cifratura della connessione e i privilegi dell’account proteggono due aspetti diversi dell’accesso.

### 3. Trovare il Mac e salvare la connessione

In fondo al pannello Condivisione compare il **nome host locale**. È l’indirizzo che si può usare nella rete di casa al posto dell’indirizzo IP. Nella schermata il riquadro rosso mette in evidenza il nome che termina in `.local` e il pulsante per modificarlo.

[![Un riquadro rosso ingrandisce il campo Nome host locale in fondo al pannello Condivisione. Accanto a MBA-M4-Bebop.local compare il pulsante Modifica.](nome-host-locale.png)](nome-host-locale.png)

*Nella rete di casa puoi usare il nome che termina in .local come indirizzo del Mac.*

Sul portatile Filippo apre l’app **Condivisione schermo**. Roberto vede un elenco lunghissimo di computer. Molti compaiono due volte perché Filippo ha salvato per ciascuno un collegamento per la rete domestica e uno per Tailscale. Tra le connessioni c’è anche il Mac di un collega a cui presta assistenza.

[![Icona blu con la sagoma di una persona davanti a due finestre. Sotto si legge Condivisione Schermo.app.](condivisione-schermo.png)](condivisione-schermo.png)

*Sul Mac da cui ti colleghi, cerca Condivisione schermo con Spotlight.*

[![Nella vista Tutte le connessioni compaiono più voci per il Mac Studio e il Mac mini M4. Alcune riportano la dicitura Tailscale. Il pulsante + è in alto a destra.](connessioni-salvate.png)](connessioni-salvate.png)

*Filippo salva collegamenti distinti per la rete di casa e per Tailscale.*

Per aggiungere un Mac si usa il pulsante **+**. Si può assegnare alla connessione un nome facile da riconoscere e indicare l’indirizzo del server e il nome utente. Nella scheda del Mac Studio di Filippo si vedono anche il tipo di condivisione e la scelta di un solo schermo virtuale.

[![La scheda del Mac Studio mostra l’indirizzo mac-studio, la modalità Prestazioni elevate, un solo schermo virtuale e la porta 5900.](impostazioni-mac-studio.png)](impostazioni-mac-studio.png)

*Per lavorare dal portatile, Filippo ha scelto un unico schermo virtuale.*

### 4. Dal Finder allo schermo o ai file

Filippo usa soprattutto **⌘K** nel Finder. La prima volta la finestra **Connessione al server** è vuota. Per aprire lo schermo del Mac Studio, nell’esempio scrive `vnc://mac-studio`. Dopo `vnc://` si può usare anche l’indirizzo IP del computer raggiungibile dalla propria rete.

[![Nella finestra Connessione al server del Finder, il campo in alto contiene vnc://mac-studio. Sotto compare l’elenco dei server preferiti.](finder-connessione-server.png)](finder-connessione-server.png)

*Con ⌘K apri la finestra in cui inserire l’indirizzo del Mac remoto.*

Se serve soltanto un documento, dalla stessa finestra si può aprire una cartella condivisa usando un indirizzo che inizia con `smb://`. Filippo fa l’esempio di un documento di Word di pochi kilobyte. Roberto racconta che con la sua linea si accorgeva del rallentamento già con file di qualche megabyte.

Per trovare i computer della rete locale senza digitare l’indirizzo, si può premere **Sfoglia** accanto a **Connetti**. La schermata mostra il passaggio dalla finestra del Finder all’elenco dei dispositivi. Filippo sceglie come esempio il Mac mini M4. Per controllare un PC Windows dal Mac, sul PC deve essere disponibile un server VNC.

[![Il numero 1 indica Sfoglia nella finestra Connessione al server. Il numero 2 indica la vista Rete del Finder, dove compaiono diversi Mac.](sfoglia-rete.png)](sfoglia-rete.png)

*Se i due Mac sono sulla stessa rete, premi Sfoglia e scegli il computer dall’elenco.*

### 5. Perché conta la velocità di upload

Guardare un video su YouTube senza interruzioni dice poco su come si lavorerà dal portatile sul Mac di casa. Il video arriva al portatile. Nella sessione remota, invece, è il Mac di casa a dover inviare continuamente le immagini della scrivania. Per questo Filippo controlla la velocità di **upload** della linea del Mac remoto.

> «Clicchi e poi aspetti due o tre secondi, perché si apra la finestra o faccia qualcosa.»\
> — Filippo, 23:52

Con una linea lenta, il primo clic può aver già aperto una finestra sul Mac remoto mentre sul portatile si vede ancora la scrivania. Se si clicca di nuovo nello stesso punto, si rischia di premere un pulsante nella finestra appena aperta. Per un intervento breve, Filippo sceglie la modalità Standard.

### 6. Accedere al Mac e scegliere la modalità

Nell’app Condivisione schermo, Filippo preme **Connetti** accanto al Mac Studio. Alla prima connessione macOS chiede nome utente e password. Su un computer personale, l’opzione **Ricorda password** permette di conservare le credenziali nel portachiavi. Se la sessione sul Mac remoto è bloccata, può servire la password una seconda volta per sbloccare la scrivania.

[![Un riquadro rosso evidenzia Connetti sulla riga del Mac Studio, subito a sinistra del pulsante informazioni.](connetti-mac-studio.png)](connetti-mac-studio.png)

*Per avviare una sessione salvata, fai clic su Connetti accanto al nome del Mac.*

[![La finestra di accesso a mac-studio mostra il nome utente oscurato, la password nascosta e la casella Ricorda password selezionata.](accesso-mac-studio.png)](accesso-mac-studio.png)

*Inserisci le credenziali dell’account autorizzato sul Mac remoto e premi Accedi.*

La modalità **Standard** funziona con la maggior parte delle connessioni. Per **Prestazioni elevate** servono due Mac con chip Apple, macOS Sonoma 14 o successivo e una rete veloce con poca latenza. Filippo ha provato a lavorare usando la connessione del telefono in un punto dove il segnale era debole. In quelle condizioni la modalità Standard era più pratica.

[![La finestra di scelta mostra Standard selezionata. Sotto Prestazioni elevate si legge che la modalità richiede una rete ad alta velocità.](tipo-condivisione.png)](tipo-condivisione.png)

*Con una connessione lenta, scegli Standard e premi Continua.*

### 7. Due monitor del Mac Studio sul MacBook Air

Nella barra degli strumenti, **Controllo** permette di passare dall’osservazione all’uso del mouse e della tastiera del Mac remoto. Se sta aiutando un collega, Filippo può limitarsi a guardare quello che il collega sta facendo. I pulsanti **App**, **Mission Control** e **Scrivania** sono comodi quando entrambi i Mac hanno il Dock a scomparsa sullo stesso bordo dello schermo.

[![Nella barra degli strumenti la freccia di Controllo è blu. Dinamica e HDR sono in grigio, seguite dai pulsanti App, Mission Control e Scrivania.](barra-controllo.png)](barra-controllo.png)

*In modalità Standard puoi disattivare Controllo per osservare ciò che fa l’altra persona.*

Il menu **Schermi** consente di scegliere un monitor, mostrarli entrambi o separarli in due finestre. Accanto ci sono i comandi per ingrandire o ridurre la vista. Ciascuno dei due monitor del Mac Studio ha una risoluzione di 2560 × 1440 pixel. Affiancati formano una scrivania larga 5120 pixel, difficile da leggere sul portatile.

[![Accanto al menu Entrambi gli schermi ci sono tre lenti con i simboli meno, uno e più. Il pulsante Adatta alla finestra è in grigio.](schermi-ingrandimento.png)](schermi-ingrandimento.png)

*Usa le lenti per ridurre la vista, tornare alle dimensioni reali o ingrandire un dettaglio.*

[![Nel menu Schermi è selezionata la vista combinata a 5120 × 1440 pixel. Le altre opzioni sono Schermo 1 e Schermo 2, ciascuno a 2560 × 1440, e Separa le finestre.](scelta-monitor.png)](scelta-monitor.png)

*Per leggere meglio sul portatile, scegli un monitor alla volta oppure apri i due schermi in finestre separate.*

Con **Prestazioni elevate** Filippo usa uno schermo virtuale e attiva **Dinamica**. La risoluzione del Mac remoto si adatta alle dimensioni della finestra sul MacBook Air. Nella prima immagine si vedono i due monitor affiancati in modalità Standard. Nella seconda la scrivania occupa un unico schermo con le proporzioni del portatile.

[![La finestra di Condivisione schermo mostra due monitor affiancati. L’orologio e il campo di accesso sono sul monitor di sinistra.](mac-studio-due-monitor.png)](mac-studio-due-monitor.png)

*In modalità Standard, i due monitor del Mac Studio occupano una sola finestra molto larga.*

[![La schermata di accesso del Mac Studio occupa un unico schermo. Un ingrandimento al centro mostra il pulsante Dinamica nella barra degli strumenti.](mac-studio-dinamica.png)](mac-studio-dinamica.png)

*Con Prestazioni elevate e Dinamica attiva, lo schermo virtuale segue le dimensioni della finestra sul MacBook Air.*

Chi passa davanti alla scrivania in ufficio può vedere il documento aperto da casa? Con la condivisione Standard, chi è davanti al monitor può vedere la sessione condivisa. Apple specifica che con **Prestazioni elevate**, quando si accede come utente già connesso al Mac remoto, i monitor fisici collegati a quel Mac si oscurano.

### 8. Riavviare il Mac con FileVault attivo

Filippo distingue il riavvio dallo spegnimento. Se spegne un Mac che si trova in un’altra stanza, può andare a riaccenderlo. Se è fuori casa rischia di perdere l’accesso. Per i Mac fissi segnala anche l’opzione che fa ripartire il computer al ritorno della corrente dopo un blackout.

Con **FileVault** attivo, al riavvio serve una password per sbloccare il disco. Filippo ricorda quanto fosse scomodo doverla digitare su un computer a cui aveva tolto monitor, mouse e tastiera. In Obsidian si è appuntato il comando `sudo fdesetup authrestart`, che sui Mac compatibili consente un singolo riavvio autenticato.

Su un Mac con chip Apple e **macOS Tahoe 26 o successivo**, si può sbloccare FileVault via SSH dopo il riavvio. Occorre avere già attivato **Login remoto** nelle impostazioni di Condivisione e il Mac deve poter raggiungere la rete. Filippo si collega dal Terminale, inserisce le credenziali e, completato l’avvio, torna a usare Condivisione schermo.

### 9. Aiutare un familiare con Messaggi e FaceTime

Quando un familiare chiede aiuto, Filippo preferisce vedere direttamente cosa compare sul suo schermo. Su Mac apre la conversazione in **Messaggi** e dal menu **Conversazione** può offrire il proprio schermo o chiedere all’altra persona di condividere il suo. I due possono parlare mentre seguono i passaggi. Roberto ricorda che già nel 2007 iChat offriva la condivisione dello schermo in Mac OS X Leopard.

Su iPhone e iPad si parte dalla conversazione in Messaggi e si tocca il pulsante **FaceTime**. Se è il familiare ad avere il problema, si sceglie **Chiedi di condividere lo schermo**. L’altra persona deve accettare la richiesta. In Italia si può vedere lo schermo durante la chiamata e indicare dove toccare. Apple segnala che il controllo remoto di iPhone e iPad via FaceTime è indisponibile nell’Unione europea.

[![Il menu di FaceTime su iPhone elenca FaceTime audio, FaceTime video, Condividi il mio schermo e Chiedi di condividere lo schermo.](messaggi-facetime.png)](messaggi-facetime.png)

*Per vedere lo schermo della persona che stai aiutando, scegli l’ultima voce e attendi che accetti.*

A Filippo è capitato due volte di trovare Messaggi configurato male sul Mac di chi gli chiedeva aiuto. In quei casi ha dovuto ripiegare su una videochiamata, guidando a voce l’altra persona tra i pulsanti. Roberto gli chiede se potrebbe usare lo stesso sistema per raggiungere il proprio Mac lasciato incustodito in casa.

> «Perché tu comunque devi autorizzare e non puoi farlo in autonomia.»\
> — Filippo, 43:24

Per un Mac incustodito serve quindi predisporre l’accesso dal pannello Condivisione prima di uscire.

### 10. Chi può agire sul computer

La limitazione di FaceTime porta Filippo e Roberto a discutere di interoperabilità. Filippo cita anche Duplica iPhone, l’app che consente di usare il telefono dal Mac. Si chiede quali funzioni Apple potrebbe rendere disponibili ad altri produttori e torna all’esempio di Windows, dove per accedere al Mac si ricorre a un visualizzatore VNC.

Roberto chiude con un altro caso in cui si concede a qualcuno di intervenire sul computer. Con **Skydive** si può chiedere a voce a un assistente di usare le app sul Mac. Roberto pensa ai documenti e ai dati personali che conserva sul computer e si chiede quali operazioni sia disposto a delegare.

> «Certamente questo qui è come avere un’altra persona in mezzo tra te e il tuo computer.»\
> — Roberto, 49:45

[^sinossi-ai]: Questa sinossi è generata con l’intelligenza artificiale a partire dalla trascrizione della puntata.
