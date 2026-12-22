# Assistente di migrazione ad AWS (n8n)

Prototipo didattico: a partire da un form, il workflow propone una bozza di architettura AWS per un'azienda inventata e ne stima il costo mensile in un report HTML.

![Workflow](workflow.png)

## Come funziona

1. Form n8n con i requisiti (utenti, dati, budget, alta disponibilità).
2. Un nodo Code valida i dati e assegna la taglia.
3. Gemini (`gemini-3.5-flash-lite`) sceglie tra due schemi, EC2 + RDS oppure Lambda + DynamoDB, e motiva la scelta.
4. Un nodo Code applica le regole di architettura e calcola i costi.
5. Il report HTML viene scaricato a fine form.

L'IA propone e scrive i testi. Lo schema, le regole e i calcoli sono definiti nel codice.

## Esempi

| Azienda (inventata) | Scelta | Stima mensile | Budget |
|---|---|---|---|
| Lucana Arredi Srl | EC2 + RDS Multi-AZ | 299,35 EUR | 400 EUR |
| Studio Verdi | Lambda + DynamoDB | 4,15 EUR | 50 EUR |

## Come provarlo

1. In n8n importa `aws-migration-assistant.json`.
2. Nel nodo Gemini seleziona la tua credenziale con la chiave API.
3. Esegui il workflow e compila il form.

Non serve un account AWS.

## Limiti

- Non crea risorse su AWS.
- I prezzi sono indicativi e verificati solo in parte (regione Milano, dicembre 2026). Lo storage RDS, le taglie piccola e grande e le voci Lambda, API Gateway e DynamoDB sono stime da confermare.
- La stima esclude IVA, backup, monitoraggio, supporto, costi di migrazione e disco delle istanze EC2.
- Il traffico è ipotizzato: 2 MB e 20 richieste per utente al giorno.
- I testi generati dall'IA possono contenere supposizioni e vanno rivisti.

## Nota

Progetto realizzato con il supporto di strumenti di IA, a scopo di apprendimento.
