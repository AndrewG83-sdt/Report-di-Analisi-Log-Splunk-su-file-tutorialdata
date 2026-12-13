# Analisi dei log con Splunk

Quanti tentativi di accesso falliti arrivano dallo stesso IP? E se subito dopo compare una sessione SSH aperta, quali verifiche servono prima di parlare di compromissione?

Ho lavorato sul dataset didattico `tutorialdata` di Splunk. Nel report parto dagli eventi di autenticazione, raggruppo gli errori per indirizzo sorgente e controllo a parte gli errori HTTP 500.

[Apri il report con le query SPL](./Report%20di%20Analisi%20Log%20%E2%80%93%20Splunk%20su%20file%20tutorialdata.pdf) · 7 pagine, in italiano

Per chi vuole andare direttamente alle query, nel paragrafo 2.4 ho cercato gli indirizzi con più di cinque tentativi falliti. È un criterio scelto per l’esercizio. Su un sistema reale valuterei anche l’intervallo di tempo e le abitudini di accesso degli utenti.
