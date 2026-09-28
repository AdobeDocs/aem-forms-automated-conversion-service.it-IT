---
title: Introduzione al servizio di conversione automatica dei moduli (AFCS)
description: Accelerazione della conversione dei moduli di stampa in moduli adattivi
solution: Experience Manager Forms
feature: Adaptive Forms, Foundation Components
topic: Administration
topic-tags: forms
role: Admin, Developer
level: Beginner, Intermediate
exl-id: edabeac8-cd66-48ca-a99f-9643a1c184cf
TQID: 'https://experienceleague.adobe.com/stoZAgMJGYjT1IKCcXBAe2JxWAvPJfwq0znNs757b0U'
product_v2:
  - id: e8f6de9b-cf88-4405-8d10-15efa08c230e
    internal-label: Experience Manager Forms
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: d49d6117-dd89-469c-a774-cc96b7eee433
    internal-label: Administration
  - id: 7da902b6-fe94-5180-8e7c-f6d1e38d01d5
    internal-label: Foundation Components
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: e40aeabffdc79dbf5d42a89b8e37c298e016cb90
workflow-type: tm+mt
source-wordcount: '769'
ht-degree: 57%
---
# Servizio di conversione automatica dei moduli (AFCS) {#introduction-to-automated-forms-conversion-service}

Il servizio AFCS (Automated Forms Conversion Service) consente di accelerare la digitalizzazione e la modernizzazione delle esperienze di acquisizione dati tramite la conversione automatica di PDF forms in moduli adattivi. Il servizio, basato su Adobe Sensei, converte automaticamente i moduli PDF in moduli adattivi facili da usare su diversi dispositivi, reattivi e basati su HTML5. Pur sfruttando gli investimenti esistenti nei moduli PDF e XFA, il servizio applica anche convalide, stili e layout appropriati ai campi del modulo adattivo durante la conversione. Il servizio consente di:

* Evitare la conversione manuale dei moduli di stampa in moduli adattivi, con risparmio di tempo e risorse
* Applicare modelli e convalide appropriati durante la conversione
* Generare documenti di record durante la conversione
* Raggruppare i campi più comuni in frammenti di modulo riutilizzabili
* Abilita Adobe Analytics durante la conversione

![È semplice. Tu ci fornisci i moduli di origine e ci lasci tutto. Ti forniamo splendidi moduli adattivi. Puoi sempre regolare l’output nel modo che preferisci. &#x200B;](assets/pdf-to-adaptive-form-gitx50.gif)

## Onboarding {#onboarding}

Il servizio è disponibile gratuitamente per i clienti AEM 6.5 Forms e AEM 6.5 LTS Forms On-Premise e per i clienti aziendali di Adobe Managed Service. Per richiedere l’accesso al servizio, puoi contattare il team di vendita Adobe o il tuo rappresentante Adobe. Il servizio è disponibile anche gratuitamente e preabilitato per i clienti AEM Forms as a Cloud Service.

Adobe abilita l’accesso per la tua organizzazione e fornisce i privilegi richiesti alla persona designata come amministratore dell’organizzazione. L’amministratore può concedere agli sviluppatori AEM Forms (utenti) dell’organizzazione l’accesso al servizio. Consulta [Configurazione del servizio di conversione automatica dei moduli](configure-service.md) per maggiori dettagli.

## PDF forms e lingue supportati {#supported-languages-and-pdf-forms}

Il servizio supporta moduli PDF non interattivi, moduli creati con Adobe Acrobat noti come AcroForms e moduli basati su XFA creati utilizzando AEM Forms o Adobe LiveCycle.

Il servizio supporta anche PDF forms abilitato per Adobe Sign. Se il modulo PDF di origine ha i tag di testo Adobe Sign, il servizio conserva tutte le informazioni relative ad Adobe Sign durante la conversione e associa le informazioni sul firmatario presente nel PDF di origine con i corrispondenti campi del modulo adattivo. La funzione è disponibile solo per AcroForms.

Il servizio può convertire i moduli in lingua inglese, francese, tedesca, spagnola, italiana e portoghese in moduli adattivi. Puoi anche tradurre i moduli adattivi generati in un&#39;altra lingua utilizzando [flusso di lavoro di traduzione AEM](https://helpx.adobe.com/it/experience-manager/6-5/forms/using/using-aem-translation-workflow-to-localize-adaptive-forms.html).

## Flusso di lavoro di conversione  {#conversion-workflow}

Il servizio di conversione automatica dei moduli (AFCS) viene eseguito su Adobe Cloud. Connetti la tua istanza AEM al servizio, carica i moduli nella tua istanza AEM e avvia la conversione. Il processo di conversione completo è descritto di seguito:

![Flusso di lavoro](assets/conversion-workflow.png)

### &#x200B;1. Configurare l’ambiente {#set-up-the-environment}

Il servizio di conversione automatica dei moduli (AFCS) viene eseguito su Adobe Cloud. [Configura l’account Adobe I/O della tua organizzazione e connetti la tua istanza AEM locale](configure-service.md) al servizio di conversione in esecuzione su Adobe Cloud. Per AEM 6.5 e AEM 6.5 LTS, è necessario abilitare i componenti core modulo adattivo se si utilizzano modelli e temi basati su Componenti core. Vedere [Configurazione del servizio](configure-service.md#referencepackage).

### &#x200B;2. Conversione di PDF forms in moduli adattivi {#use-the-conversion-service}

Dopo aver configurato l’ambiente di AEM Forms per convertire i moduli PDF in moduli adattivi, [carica i moduli PDF](convert-existing-forms-to-adaptive-forms.md) nella tua istanza AEM e [avvia la conversione](convert-existing-forms-to-adaptive-forms.md#run-the-conversion). Prima di caricare i moduli, considera quanto segue:

* Non caricare moduli protetti. Il servizio non può convertire i moduli crittografati e protetti da password.
* Non caricare moduli digitalizzati, colorati, compilati e in lingue diverse da inglese, francese, tedesco, spagnolo, italiano e portoghese. Tali moduli non sono supportati.
* Non caricare moduli PDF con spazi nel nome file.
* Non caricare [portfolio PDF](https://helpx.adobe.com/it/acrobat/using/overview-pdf-portfolios.html). Il servizio non converte un Portfolio PDF in un modulo adattivo.
* Apporta ai moduli PDF le modifiche descritte nell’articolo [Procedure consigliate e considerazioni](styles-and-pattern-considerations-and-best-practices.md).
* Leggi l’articolo [Problemi noti](known-issues.md) per evitare malfunzionamenti.

### &#x200B;3. Rivedere i moduli convertiti {#review-converted-forms}

I moduli reali possono presentare requisiti di acquisizione dati complessi in termini di layout dei campi, denominazione o suggerimenti impliciti che potrebbero non essere acquisiti con precisione da una logica di rilevamento basata su AI/ML. Una volta completata la conversione automatica, è possibile utilizzare l’[editor di revisione e correzione](review-correct-ui-edited.md) per rivedere il modulo convertito, apportare gli aggiornamenti necessari e generare un output migliorato più simile all’esperienza desiderata. Dopo aver apportato le modifiche necessarie, invia nuovamente il modulo per convertirlo.

Il tempo necessario per la conversione automatica dipende da vari fattori quali le dimensioni del modulo di input, la complessità del modulo e il prestito sulla coda di elaborazione del servizio. L’utente viene informato regolarmente dell’avanzamento tramite l’indicatore di stato sulla cartella/sul file. Al termine della conversione, viene inviata anche una notifica e-mail all’indirizzo e-mail configurato.

