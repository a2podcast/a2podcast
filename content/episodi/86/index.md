+++
title = "IA locale: facciamo il punto"
date = 2026-12-07T06:59:00+01:00
episodeNumber = 86
slug = "86"
audioUrl = ""
spreakerEpisodeId = "76884190"
duration = "1:06:02"
description = "Filippo e Roberto spiegano come far girare i modelli di IA sul Mac. Dalla memoria unificata allo streaming da SSD, confrontano motori di inferenza, configurazioni Apple Silicon e costi del cloud."
tags = ["intelligenza-artificiale", "apple-silicon", "mac", "hardware"]
draft = false

[params]
hasTranscript = true
guest = ""
youtubeId = "S2Y5TT9DYX4"
+++

> Filippo e Roberto spiegano come far girare i modelli di IA sul Mac. Dalla memoria unificata allo streaming da SSD, confrontano motori di inferenza, configurazioni Apple Silicon e costi del cloud.

## Note dell’episodio

- Il seguito alla puntata sulle app gratuite per Mac. [A2 85 — 11 app gratuite per Mac che ti fanno risparmiare soldi](https://a2podcast.it/85/)
- L’utility con cui Filippo controlla temperature, spazio su disco e consumi dalla barra dei menu. [Vorssaint](https://vorssaint.com/)
- Tre strumenti per scaricare e provare modelli sul Mac. In puntata i conduttori confrontano le interfacce e la gestione dei modelli. [Ollama](https://ollama.com/), [LM Studio](https://lmstudio.ai/docs/app), [Unsloth Desktop](https://unsloth.ai/docs/desktop)
- Il motore usato da diverse interfacce, la specifica del formato GGUF e le librerie per eseguire modelli linguistici su Apple Silicon. [llama.cpp](https://github.com/ggml-org/llama.cpp), [GGUF](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md), [MLX LM](https://github.com/ml-explore/mlx-lm)
- Il motore di Salvatore Sanfilippo, detto antirez, e la documentazione sulla lettura degli esperti da SSD. [DwarfStar](https://github.com/antirez/ds4), [SSD streaming in DwarfStar](https://github.com/antirez/ds4/blob/main/docs/SSD_STREAMING.md)
- Le schede dei due modelli citati nelle prove su Mac Studio. DeepSeek riporta 284 miliardi di parametri totali per V4 Flash. Il pacchetto completo di Qwen3.8-Flash-Next per MoEspresso occupa circa 146 GB su disco. [DeepSeek-V4-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash), [Qwen3.8-Flash-Next per MoEspresso](https://huggingface.co/steadfastgaze/Qwen3.8-Flash-Next-MoEspressoV3)
- Il motore basato su MLX con cui Filippo ha provato Qwen3.8-Flash-Next su un M1 Max con 32 GB di memoria. [MoEspresso](https://github.com/steadfastgaze/MoEspresso)
- Il benchmark che Roberto cita parlando delle prestazioni per l’IA su processori diversi. [Geekbench AI](https://www.geekbench.com/ai/)
- L’interfaccia a nodi usata da Filippo per sperimentare con i modelli di generazione di immagini. [ComfyUI](https://github.com/Comfy-Org/ComfyUI)
- Le schede Apple con chip, memoria unificata, banda di memoria e opzioni di archiviazione. [Mac mini](https://www.apple.com/it/mac-mini/specs/), [MacBook Pro](https://www.apple.com/it/macbook-pro/specs/), [Mac Studio](https://www.apple.com/it/mac-studio/specs/)

## Sinossi[^sinossi-ai]

### 1. Vorssaint e il monitoraggio del Mac

Filippo torna su [Vorssaint](https://vorssaint.com/), una delle utility della [puntata 85](https://a2podcast.it/85/). Nella sezione Monitoraggio attiva «Nascondi l’icona dell’app mentre sono mostrate le metriche» e «Separa le metriche in elementi propri». Così temperature, memoria e traffico di rete sono visibili nella barra dei menu. Un clic su una metrica apre il dettaglio corrispondente. Filippo imposta anche un avviso quando lo spazio libero su disco scende sotto il 15%.

[![Impostazioni di monitoraggio di Vorssaint con le opzioni per nascondere l’icona e separare le metriche](vorssaint-impostazioni-monitoraggio.png)](vorssaint-impostazioni-monitoraggio.png)

*Le due opzioni evidenziate nella sezione Monitoraggio di Vorssaint.*

Il consumo è una delle misure che interessano a Filippo, perché tiene accesi più Mac e vi si collega da remoto. Sul suo Mac mini M4 vede circa 3 W quando la macchina resta quasi inattiva. Per il suo Mac Studio riferisce valori tra 17 e 20 W con un carico leggero. Roberto legge circa 6,5 W sul proprio MacBook Air mentre registra con microfono esterno, rete cablata e cuffie. Sono osservazioni raccolte sulle loro macchine durante attività diverse.

[![Barra dei menu con temperatura di CPU e GPU, memoria, disco, rete, ventole e potenza istantanea](vorssaint-barra-menu.png)](vorssaint-barra-menu.png)

*Le metriche di Vorssaint nella barra dei menu. La cattura mostra un assorbimento di 20 W.*

### 2. Perché eseguire i modelli sul Mac

La puntata riprende una relazione che Filippo ha tenuto a metà novembre e si concentra sui modelli linguistici testuali su hardware Apple. Uno dei motivi per cui Filippo ha iniziato a provarli è il lavoro in studio. I documenti delle pratiche possono contenere informazioni che vuole tenere sulla propria macchina. Un modello locale gli permette di sperimentare con quei documenti e di scegliere su quale versione eseguire le prove.

La prima scelta è tra un Mac fisso e un portatile. Filippo preferisce un desktop se la macchina è destinata a sessioni prolungate di inferenza. Il raffreddamento conta quando il chip lavora a lungo e un fisso può rimanere disponibile anche quando ci si collega da un altro computer. Roberto usa volentieri i portatili, ma fuori ufficio gli capita di ridurre i consumi per arrivare a fine lavoro con la batteria. Se serve un solo Mac da portare con sé, il portatile resta una scelta pratica. Le temperature più alte citate per alcuni M5 vengono da confronti e casi riferiti in puntata.

### 3. Prefill, decode e memoria unificata

Filippo distingue la lettura del materiale iniziale, o *prefill*, dalla generazione della risposta, o *decode*. Nel prefill il modello elabora il prompt e il materiale che lo accompagna. La GPU contribuisce a determinare quanto tempo passa prima del primo token. Se il motore può riusare il prefisso già elaborato, una domanda successiva richiede meno lavoro. Allegare il PDF di *Guerra e pace* alla domanda successiva aggiunge invece una lunga lettura prima che cominci la risposta.

Nel decode il modello genera un token alla volta. La larghezza di banda della memoria concorre a determinare quanto rapidamente la GPU può leggere i pesi e i dati necessari per ogni passo. Anche la capienza conta. Sul Mac Studio M1 Max da 32 GB di Filippo, un modello da una ventina di gigabyte può funzionare con un contesto breve. Una conversazione lunga o documenti estesi richiedono memoria aggiuntiva per il contesto, oltre a quella che usano macOS e le altre applicazioni.

> «Il passaggio di questo caricamento è il vero collo di bottiglia nella scrittura»
> — Filippo, 00:21:34

Roberto aggiunge il ruolo del Neural Engine. I TOPS e i TFLOPS possono riferirsi a operazioni e precisioni diverse. Per valutare i modelli linguistici discussi in puntata, guarda soprattutto a GPU, memoria disponibile e banda. Cita il Neural Engine per compiti mirati a basso consumo, ad esempio nell’audio e nell’analisi delle immagini.

### 4. Le app per iniziare e i motori di inferenza

Filippo ha usato a lungo [Ollama](https://ollama.com/), nato con un’interfaccia da terminale. Con la crescita dell’offerta cloud di Ollama, ha cercato strumenti più vicini al suo uso in locale. [LM Studio](https://lmstudio.ai/docs/app) consente di cercare e scaricare i modelli da un’interfaccia grafica e offre indicazioni sulla compatibilità con il Mac. Filippo suggerisce di provare [Unsloth Desktop](https://unsloth.ai/docs/desktop) a chi comincia. Cita la gestione della cache, il supporto per MCP e la possibilità di provare anche modelli che lavorano con immagini.

Un riferimento comune è [llama.cpp](https://github.com/ggml-org/llama.cpp), che si può usare direttamente da terminale e che supporta modelli impacchettati in [GGUF](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md). Per sfruttare Apple Silicon si possono invece provare gli strumenti basati su MLX, tra cui [MLX LM](https://github.com/ml-explore/mlx-lm). Quando si scarica un modello conviene verificare quale formato supporta il motore scelto, oltre alle dimensioni e al livello di quantizzazione del file.

### 5. DwarfStar e MoEspresso sul Mac Studio M1 Max

I motori specializzati partono da un insieme più ristretto di modelli e ottimizzano il modo in cui li eseguono. [DwarfStar](https://github.com/antirez/ds4), il progetto di Salvatore Sanfilippo, nasce intorno a [DeepSeek-V4-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash). Filippo racconta di essere riuscito a provarlo sul proprio Mac Studio da 32 GB grazie alla lettura di parte dei pesi da SSD. La generazione era lenta, ma per alcune domande di scrittura ha trovato le risposte vicine a quelle ottenute usando DeepSeek online.

Con [MoEspresso](https://github.com/steadfastgaze/MoEspresso), basato su MLX, Filippo ha eseguito [Qwen3.8-Flash-Next](https://huggingface.co/steadfastgaze/Qwen3.8-Flash-Next-MoEspressoV3) sullo stesso Mac. Riporta velocità nell’ordine di 8–10 token al secondo in una delle sue prove. La configurazione e il tipo di richiesta contano. Filippo precisa che i suoi test riguardano soprattutto la scrittura. Roberto cita [Geekbench AI](https://www.geekbench.com/ai/) e si chiede quali attività si riescano a svolgere anche con una macchina di fascia più bassa, come il MacBook Neo.

### 6. Immagini e rendering in locale

Filippo ha usato [ComfyUI](https://github.com/Comfy-Org/ComfyUI) per sperimentare con la generazione di immagini. Sul suo Mac Studio la memoria bastava per i modelli che stava provando, ma la generazione di una singola immagine poteva richiedere qualche minuto. Il tempo pesa soprattutto quando si producono più varianti, si controlla il risultato e si modifica un passaggio prima di rilanciare il lavoro. ComfyUI permette anche di intervenire su singole aree dell’immagine attraverso un flusso configurabile a nodi.

Roberto ha visto usare questi strumenti per elaborare diverse ipotesi di rendering a partire da un’immagine dello stato di fatto. Per il proprio lavoro con le immagini continua a usare servizi cloud, con cui riesce a iterare più velocemente.

> «Il flusso di lavoro cambia molto, soprattutto perché devi aspettare molto molto tempo per vedere i risultati»
> — Filippo, 00:40:13

### 7. Quantizzazione, modelli densi e streaming da SSD

I pesi di un modello occupano spazio su disco. La quantizzazione ne riduce la precisione numerica per contenere le dimensioni. Il compromesso si sente di più alle quantizzazioni spinte e dipende dal modello e dal compito. Filippo descrive le versioni a precisione mista provate con DwarfStar, in cui si conservano più bit per alcuni pesi e se ne usano meno per altri. Le risposte che ha confrontato con la versione online riguardano le sue prove di scrittura e domande specifiche.

In un modello denso viene usato lo stesso insieme di pesi per tutti i token. Un modello *Mixture of Experts* (MoE) indirizza invece ciascun token verso un sottoinsieme di esperti. In questo modo è possibile eseguire alcuni modelli molto grandi anche con meno RAM del necessario per tenerne tutti i pesi in memoria. I motori che supportano lo streaming da SSD tengono parte dei pesi in memoria e leggono dal disco quelli che servono quando non sono già disponibili. Un SSD più lento può allungare le attese. [Come funziona lo streaming da SSD in DwarfStar](https://github.com/antirez/ds4/blob/main/docs/SSD_STREAMING.md)

Nei test sul suo Mac Studio, Filippo mette a confronto un Qwen denso da 27 miliardi di parametri e Qwen3.8-Flash-Next, un MoE da 125 miliardi di parametri totali. Le velocità di generazione che riporta sono dello stesso ordine. Cita anche un MoE più piccolo con cui ha provato a gestire il calendario. L’interazione è più reattiva e qualche richiesta si blocca ancora.

### 8. Quali configurazioni Mac confrontare

Per un Mac dedicato all’inferenza, Filippo guarda soprattutto al Mac Studio. Il modello M5 Max parte da 36 GB di memoria unificata e 460 GB/s di banda. Per il suo uso Filippo passerebbe alla GPU da 40 core, che porta la banda a 614 GB/s e apre configurazioni da 48, 64 o 128 GB. Il Mac Studio M5 Ultra arriva a circa 1,2 TB/s. I MacBook Pro con M5 Max possono raggiungere anch’essi i 614 GB/s e aggiungono lo schermo e la batteria. Sul Mac mini M5 Pro, con una banda indicata da Apple di 307 GB/s, Filippo riporta l’esperienza positiva di un conoscente con la configurazione da 48 GB, usata con modelli di dimensioni più contenute. [Mac Studio](https://www.apple.com/it/mac-studio/specs/), [MacBook Pro](https://www.apple.com/it/macbook-pro/specs/), [Mac mini](https://www.apple.com/it/mac-mini/specs/)

[![Tabella di portatili e desktop Apple con chip, core GPU, memoria unificata e banda di memoria](mac-memoria-unificata-e-banda.png)](mac-memoria-unificata-e-banda.png)

*Confronto preparatorio del 23 novembre 2026. La banda riportata è quella teorica della memoria unificata.*

Anche l’SSD entra nel confronto. Per chi vuole tenere più modelli a disposizione, conta lo spazio occupato dai file. La velocità di lettura entra in gioco nel caricamento iniziale e durante lo streaming degli esperti. La schermata raccoglie prove su tagli di SSD e configurazioni differenti, con metodi di misura a volte diversi. È utile consultare i risultati per la singola configurazione provata.

[![Tabella delle velocità di lettura e scrittura sequenziale degli SSD su diverse configurazioni Mac](mac-velocita-ssd.png)](mac-velocita-ssd.png)

*Riepilogo dei benchmark raccolti per la puntata. Ogni riga si riferisce al Mac, al taglio di SSD e alla prova indicati.*

### 9. Spesa per i token e controllo sul lavoro

Roberto mette a confronto la spesa per la macchina e il tempo necessario a far girare i modelli con i costi ricorrenti del cloud. Per Filippo conta anche quali documenti può usare nel proprio lavoro e quali preferisce tenere sul Mac. Nel cloud, aggiunge Roberto, il conto dipende dalle richieste e può cambiare se il fornitore sostituisce il modello o sposta una funzione in un piano più costoso. Racconta il caso di un collega che ha visto aumentare rapidamente la propria spesa per i token.

> «Ti costa di più tenere tutto in locale o ti conviene tenerlo fuori?»
> — Roberto, 01:00:28

Roberto riprende anche un tema della puntata precedente. Alcuni servizi stanno introducendo restrizioni sui tipi di richieste che accettano, ad esempio quando si chiede a un modello di riprodurre le funzioni di un programma. Per chi costruisce un flusso attorno a un modello, una modifica può cambiare disponibilità, risultati e costi delle richieste. Roberto si chiede quanto margine di scelta offriranno i modelli con pesi scaricabili nei mesi successivi.

[^sinossi-ai]: Questa sinossi è generata con l’intelligenza artificiale a partire dalla trascrizione della puntata.
