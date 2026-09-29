---
title: Domande frequenti
description: Query comuni o domande frequenti
solution: Experience Manager Forms
feature: Adaptive Forms
topic: Administration
topic-tags: introduction
role: Admin, Developer
level: Beginner, Intermediate
exl-id: 3a29f8d4-8ea0-49eb-bfe0-0eab5f0c52c7
TQID: 'https://experienceleague.adobe.com/yp0Kt5IApys-pqUHzqYJlzY9zhMg7z26v-bB0Fp9fjI'
product_v2:
  - id: e8f6de9b-cf88-4405-8d10-15efa08c230e
    internal-label: Experience Manager Forms
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: d49d6117-dd89-469c-a774-cc96b7eee433
    internal-label: Administration
  - id: e72c079d-d036-46d5-b43d-29b276a174c2
    internal-label: Authoring and publishing content
subfeature_v2:
  - id: a26f372d-6d7c-452b-81df-594dd4365ae1
    internal-label: Adaptive Forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: e40aeabffdc79dbf5d42a89b8e37c298e016cb90
workflow-type: tm+mt
source-wordcount: '1917'
ht-degree: 4%
---
# Domande frequenti{#frequently-asked-questions}

1. **Quale versione di AEM Forms è supportata dal servizio di conversione automatica dei moduli (AFCS)?**
   <p>Il servizio di conversione automatica dei moduli (AFCS) supporta AEM 6.5 Forms, AEM 6.5 LTS Forms e AEM Forms as a Cloud Service. Funziona sia con AEM Forms su OSGi che con AEM Forms su JEE. Per AEM 6.5 e AEM 6.5 LTS, è necessario disporre del pacchetto del componente aggiuntivo AEM Forms più recente oltre all'istanza di authoring di AEM e <a href="https://experienceleague.adobe.com/docs/experience-manager-65/forms/adaptive-forms-core-components/enable-adaptive-forms-core-components.html?lang=it">abilitare i componenti core del modulo adattivo</a> se si desidera utilizzare modelli e temi basati su componenti core. Per istruzioni dettagliate, consulta <a href="configure-service.md">Configurare il servizio Automated Forms Conversion</a>.</p> 
    <br>

1. **È possibile installare il servizio on-premise?**
   <p>Adobe addestra regolarmente gli algoritmi AI e ML del servizio di conversione automatica dei moduli (AFCS, Automated Forms Conversion Service) con nuovi set di dati per migliorare l’accuratezza della conversione. Gli algoritmi aggiornati vengono distribuiti periodicamente al servizio di conversione in esecuzione su Adobe Cloud. Tutti i clienti del servizio usufruiscono degli algoritmi aggiornati. Pertanto, l’implementazione centrale ospitata sul cloud è ideale per consentire al servizio di conversione automatica dei moduli (AFCS, Automated Forms Conversion Service) di apprendere e apportare miglioramenti continui a tutti i clienti.</p> 
    <p>Il servizio converte i moduli vuoti in moduli adattivi. Il servizio non supporta i moduli compilati e l’estrazione di dati dai moduli compilati. Rimuovere i dati dai moduli compilati e rimuovere o le informazioni proprietarie dai moduli prima di inviarli al servizio per la conversione</p> <br>

1. **Il servizio supporta tutti i formati di PDF forms? Quali sono tutte le lingue supportate?**
   <p>Il servizio può convertire PDF forms non interattivo, XDP e PDF forms basati su XFA e AcroForms in moduli adattivi. Il servizio non supporta moduli digitalizzati o compilati. Per altre limitazioni, consulta l'articolo <a href="known-issues.md">problemi noti</a>.<br /> </p> 
    <p>Stiamo aggiungendo regolarmente il supporto per altri tipi di origine. Mantieni la sezione <a href="introduction.md">supportedPDF forms</a> nella tua watchlist per un aggiornamento regolare sulle nuove funzioni e funzionalità aggiunte.</p>

   Il servizio può convertire in moduli adattivi solo i moduli in lingua inglese, francese, tedesca, spagnola, italiana e portoghese. Puoi tradurre i moduli adattivi generati in un&#39;altra lingua utilizzando [flusso di lavoro di traduzione AEM.](https://helpx.adobe.com/it/experience-manager/6-5/forms/using/using-aem-translation-workflow-to-localize-adaptive-forms.html)</br> </br>

1. **Il servizio può produrre un XDP invece di un modulo adattivo?**
   <p>Il servizio non produce un output XDP. Aggiungiamo regolarmente funzionalità e al servizio. Mantieni la sezione <a href="introduction.md">lingue supportate e PDF forms</a> nella tua watchlist per un aggiornamento regolare sulle nuove funzionalità e funzionalità aggiunte.</p> <br>

1. **Qual è il tipo di schema generato?**
   <p>Puoi utilizzare il servizio per generare: </p>

   * un modulo adattivo associato a uno schema JSON e
   * un modulo adattivo non associato ad alcuno schema <br><br>

1. **È possibile convertire un modulo di Microsoft Word in moduli adattivi?**
   <p>No, il servizio non converte un modulo di Microsoft Word in un modulo adattivo. È possibile salvare un modulo di Microsoft Word in un modulo di PDF e convertire il modulo di PDF in un modulo adattivo. Il processo completo è </p> <br>

   1. Utilizzare Adobe Acrobat per [convertire il documento di Word in un PDF non interattivo](https://helpx.adobe.com/it/acrobat/how-to/create-pdf-files-word-excel-website.html).
   1. Utilizza Adobe Acrobat per [convertire il PDF forms prodotto in PDF Form compilabile](https://helpx.adobe.com/it/acrobat/how-to/convert-word-excel-paper-pdf-forms.html).
   1. Utilizza Adobe Acrobat per aggiornare e correggere manualmente i campi del modulo.
   1. Salvare il modulo PDF. Ora è possibile utilizzare il modulo con il servizio di conversione per generare un modulo adattivo. È inoltre possibile utilizzare il modulo come modello di documento di record.


1. **Il servizio può convertire i moduli cartacei digitalizzati e i moduli colorati in moduli adattivi?**
   <p>Il servizio può convertire PDF forms a colori in moduli adattivi. Il servizio non supporta moduli digitalizzati o compilati. Per altre limitazioni, consulta l'articolo <a href="known-issues.md">problemi noti</a>.</p> <br>

1. **È possibile convertire un modulo digitalizzato o solo l&#39;immagine di un modulo in un modulo adattivo?**
   <p>Il servizio non supporta la conversione di moduli digitalizzati o di immagini di moduli in moduli adattivi pronti all’uso. Tuttavia è possibile utilizzare Adobe Acrobat per convertire l’immagine del modulo in un modulo PDF, quindi utilizzare il servizio per convertire il modulo PDF in un modulo adattivo. Utilizza sempre un’immagine di alta qualità del modulo in Acrobat per migliorare la qualità della conversione.</p> <br>

1. **Alcuni moduli basati su XDP utilizzano frammenti di modulo. Dove caricare questi frammenti di modulo?**
   <p class="MsoNormal">Carica i frammenti di modulo nella cartella di conversione e mantieni la struttura originale delle cartelle. Consente di preservare i percorsi relativi utilizzati nei moduli basati su XDP e nei frammenti di modulo.</p> <br>

1. **Il servizio supporta i moduli XDP associati allo schema? Se a uno schema è associato un XDP, è necessario incorporare lo schema in XDP?**
   <p>Sì, il servizio supporta moduli XDP associati a schema e richiede che lo schema sia incorporato nel modulo XDP di origine. Quando si converte un modulo XDP associato a schema, il servizio genera uno schema JSON. Lo schema JSON è strutturalmente simile allo schema XSD dei moduli XDP di origine.</p> <br>

1. **Impossibile convertire i moduli. Qual è il motivo e come risolvere il problema?**
I motivi più comuni per cui la conversione non riesce sono:</p>
   * Per la conversione vengono forniti PDF forms protetti. Non utilizzare PDF forms protetto da password o protetto per la conversione.
   * Connessione Internet interrotta. Assicurati di essere connesso a Internet durante la conversione.
   * In Source PDF è disponibile un&#39;immagine del modulo anziché del modulo effettivo.
   * Il servizio non è configurato correttamente, l’URL del servizio non è stato fornito o l’URL del servizio fornito non è corretto. Controlla la [configurazione del servizio](configure-service.md#configure-the-cloud-service) in **[!UICONTROL AEM]** > **[!UICONTROL Tools]** > **[!UICONTROL Cloud Services]** > **[!UICONTROL Automated Forms Conversion configuration]**.
   * Configurazione IMS non configurata correttamente. Esegui un controllo di integrità sulla configurazione IMS per assicurarti che funzioni correttamente. Per verificare se la configurazione IMS è corretta o meno:
     1. Vai a `http://[servername]:[port]/libs/cq/adobeims-configuration/content/configurations.html`
     2. Seleziona la configurazione. Fare clic su **[!UICONTROL Check Health]** dall&#39;intestazione e fare clic su **[!UICONTROL Check]**. In caso di esito positivo, viene visualizzato il messaggio **[!UICONTROL Token retrieved successfully!]**. <br> <br>

1. **L&#39;utilizzo di tipi di carattere personalizzati influisce sulla conversione?**
   <p>Quando un modulo PDF non interattivo viene convertito in un modulo adattivo, per migliorare la qualità della conversione, i font vengono incorporati nel modulo PDF. Il supporto per l'incorporamento di tipi di carattere è limitato a PDF forms non interattivo. Per ottimizzare la conversione di AcroForm e PDF forms basati su XFA, vengono utilizzati font di fallback.</p> 
    <p>Solo i moduli disponibili nella directory dei font personalizzati elencata nel campo <strong>Directory dei font del cliente</strong> della configurazione del servizio Gestione font <strong> CQ-DAM-Handler-Gibson</strong> sono incorporati in un modulo PDF non interattivo.</p> 
    <p> </p> <br>

1. **Il servizio identifica e utilizza i font del PDF di origine nei moduli adattivi di output?**
   <p>Lo stile e il layout di un modulo HTML dinamico sono generalmente diversi da quelli di un modulo PDF o cartaceo. Per supportare layout e stili coerenti nelle organizzazioni, i moduli adattivi utilizzano <a href="https://helpx.adobe.com/it/experience-manager/6-5/forms/using/themes.html">temi per assegnare uno stile a un modulo</a>. Il servizio di conversione utilizza i font e gli stili di font specificati nel tema applicato durante la conversione. È possibile modificare i font e gli stili dei font del tema per conferire un aspetto distinto ai componenti di un modulo adattivo.</p> <br>

1. **Il servizio estrae automaticamente JavaScript dai moduli basati su XDP e lo applica ai moduli adattivi corrispondenti?**
   <p>Il servizio non converte automaticamente gli script di moduli basati su XFA o Acro Forms nelle regole dei moduli adattivi corrispondenti. Gli autori dei moduli possono utilizzare l'<a href="https://helpx.adobe.com/it/experience-manager/6-5/forms/using/rule-editor.html">editor di regole</a> per aggiungere interattività a un modulo adattivo.</p> <br>

1. **Alcuni oggetti modulo non vengono convertiti correttamente in componenti modulo adattivi. Come risolvere il problema?**
   <p>Il servizio AFCS (Automated Forms Conversion Service) è stato addestrato su un ampio insieme di moduli. Tuttavia, le applicazioni basate su AI/ML sono limitate dai relativi dati e modelli di formazione. Potrebbero esistere più tipi di campo, layout, pattern e contesto distinguibili dalla percezione umana, ma difficili per il riconoscimento automatico. Il servizio potrebbe non identificare tali oggetti o riconoscerli in modo errato. È possibile utilizzare l'editor <a href="review-correct-ui-edited.md" target="_blank">Revisione e correzione</a> per apportare le modifiche necessarie nel layout del modulo di input basato su un semplice modulo cartaceo.</p> <br/>

1. **Alcune correzioni vengono ripetute nei moduli. Il servizio è in grado di identificare e correggere tutte queste istanze nelle conversioni future?**

   Il servizio fornisce una formazione coerente sui moduli e sui modelli. Apprende nuovi pattern su base giornaliera. Deve ancora iniziare ad applicare automaticamente le correzioni ripetute nei moduli. Tieni d’occhio i moduli in prerelease per verificare la disponibilità di questa funzione. <br/><br/>

   Puoi utilizzare il metamodello per mappare gli oggetti modulo al componente modulo adattivo desiderato e preconfigurare convalide, regole, pattern di dati, testo della guida e proprietà di accessibilità per i componenti. Tutte le proprietà specificate vengono applicate durante la conversione. Puoi utilizzare il metamodello per applicare proprietà comuni ai campi. Consente di ridurre alcuni problemi ripetuti nei moduli.<br/><br/>

1. **Quali sono le opzioni per i moduli con dati sensibili, ad esempio informazioni personali (PII)?**
Il servizio supporta solo moduli vuoti o non compilati. Non caricare moduli compilati o con informazioni personali (PII, personally identifiable information). Inoltre, rimuovi i dati precompilati, le informazioni personali identificabili (PII), riservate e proprietarie nei moduli sorgente. <br/>

1. **Dove posizionare l&#39;intestazione e i piè di pagina?**
   <p>Posiziona intestazione e piè di pagina in un modello di moduli adattivi. Se il modulo PDF di origine include intestazione e piè di pagina, durante la conversione il servizio rileva e sostituisce l’intestazione e il piè di pagina rilevati con l’intestazione e il piè di pagina disponibili nel modello di modulo adattivo. Se nel modulo adattivo sono inclusi altri tipi di intestazione o piè di pagina, puoi utilizzare l'editor <a href="review-correct-ui-edited.md">Rivedi e correggi</a> per correggere o rimuovere tali intestazioni o piè di pagina.</p> <br />

1. **Quanto tempo viene risparmiato dal servizio rispetto al processo manuale di pianificazione, creazione di risorse (temi, modelli), creazione e pubblicazione di un modulo adattivo?**
   <p>La quantità di tempo dipende dalle dimensioni e dalla complessità dei moduli di input e dal numero di richieste. Il servizio intende ridurre in modo significativo il time-to-value convertendo PDF forms in moduli adattivi a un ritmo molto più rapido rispetto al processo manuale di conversione dei moduli. </p> <br />

1. **Come procedere in caso di errore relativo alle librerie RSA? Il messaggio di errore è simile al messaggio indicato di seguito:** <br/>
   `*ERROR* [0:0:0:0:0:0:0:1 [1565757652491] POST /content/dam/formsanddocuments/demo004.affBatchProcessor.html HTTP/1.1] org.apache.sling.engine.impl.SlingRequestProcessorImpl service: Uncaught Throwable java.lang.NoClassDefFoundError: Could not initialize class com.rsa.cryptoj.o.dl at com.rsa.jsafe.JSAFE_SecureRandom.getInstance(Unknown Source) at com.adobe.internal.pdfm.util.Util.appendRandomNumberToPrefix(Util.java: 169) [com.adobe.aemfd.adobe-aemfd-assembler:6.0.34] at com.adobe.internal.pdfm.logging.JobLog.&amp;lt;init&amp;gt;(JobLog.java:126) [com.adobe.aemfd.adobe-aemfd-assembler:6.0.34]` <br>
   L&#39;errore sopra riportato si verifica quando la delega di avvio non è configurata per le librerie RSA/BouncyCastle. Per risolvere il problema, effettua le seguenti operazioni:
   <p> </p>

   1. Arresta l’istanza di AEM. Passare alla cartella `[AEM installation directory]\crx-quickstart\conf\`. Apri il file sling.properties per la modifica. Se utilizzi `[AEM installation directory]\crx-quickstart\bin\start.bat` per avviare un&#39;istanza di AEM, modifica il file sling.properties che si trova in `[AEM_root]\crx-quickstart\`.
   1. Aggiungi le seguenti proprietà al file sling.properties:<br/> `sling.bootdelegation.class.com.rsa.jsafe.provider.JsafeJCE=com.rsa.*`<br />  `sling.bootdelegation.class.org.bouncycastle.jce.provider.BouncyCastleProvider=org.bouncycastle.*`<br /> `sling.bootdelegation.xerces=org.apache.xerces.*`
   1. Salva e chiudi il file. <br/>
   1. Avvia l&#39;istanza di AEM.<br/>
   <br/>

1. **Come modificare automaticamente le maiuscole/minuscole del testo del modulo adattivo?**
   <p>Puoi utilizzare l’editor di stili o temi adattivo per modificare le maiuscole/minuscole di un campo di modulo adattivo. Ad esempio, puoi aprire l’editor tema e impostare il valore della proprietà Case di tutto il testo del modulo su maiuscolo, minuscolo o camelCase. Puoi anche utilizzare l’opzione CSS Override nell’editor di temi per creare diversi tipi di stili.</p>

1. **Posso usare i tag di testo di Adobe Sign con il servizio di conversione automatica dei moduli (AFCS)?**
   <p> Quando si utilizza il servizio AFCS (Automated Forms Conversion Service) per convertire un modulo di PDF in un modulo adattivo e il modulo di PDF dispone di tag di testo Adobe Sign, tali tag vengono convertiti nei campi del modulo adattivo corrispondenti e i dettagli del firmatario vengono compilati automaticamente.  La funzione è disponibile solo per Acro Forms e i moduli adattivi supportano un numero limitato di campi Adobe Sign.</p>  </br>

1. **Come si crea un modulo PDF abilitato per Adobe Sign?**
   </p>Per creare un modulo PDF abilitato per Adobe Sign:</p>

   Aggiungi [tag di testo Adobe Sign](https://helpx.adobe.com/it/sign/using/text-tag.html) ai nomi dei campi o utilizza l&#39;opzione [Converti in modulo Adobe Sign](https://helpx.adobe.com/it/sign/using/create-forms-with-acrobat.html).

