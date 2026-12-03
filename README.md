# pharmasnap-azure
PharmaSnap - Assistente cloud serverless su Microsoft Azure per il riconoscimento di farmaci (OCR), guida vocale accessibile (TTS) e notifiche di scadenza.


# ABSTRACT
PharmaSnap è una web application cloud-native progettata per supportare anziani, pazienti con terapie multiple e i loro caregiver nella gestione quotidiana dei medicinali. Spesso le confezioni dei farmaci riportano informazioni con caratteri molto piccoli (nome, principio attivo, data di scadenza), aumentando il rischio di errori di assunzione o di utilizzo di prodotti scaduti.

L'applicazione offre le seguenti funzionalità principali:
1. Acquisizione e riconoscimento automatico: l'utente carica la foto di una scatola di medicinale tramite browser; il sistema estrae automaticamente il testo dalla confezione (nome del farmaco, eventuali indicazioni e data di scadenza) tramite OCR.
2. Guida vocale accessibile: per ogni farmaco acquisito, il sistema genera automaticamente una traccia audio chiara in italiano che legge i dati essenziali del medicinale, rendendolo fruibile anche a persone ipovedenti o con difficoltà di lettura.
3. Armadietto digitale dei farmaci: archiviazione e consultazione della lista dei propri medicinali con stato di validità (valido, in scadenza, scaduto), foto e player audio integrato.
4. Notifiche automatiche al caregiver: monitoraggio periodico delle date di scadenza con invio automatico di un'email di avviso a un familiare o caregiver quando un farmaco è scaduto o prossimo alla scadenza.
