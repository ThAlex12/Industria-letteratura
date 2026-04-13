# Medusa starter per Hostinger

Questo ZIP è una base pronta da caricare su **Hostinger > Node.js > Carica i tuoi file**.

## Cosa fa
- prepara un backend **Medusa**
- usa le configurazioni base richieste per Hostinger
- include un file `.env.hostinger.example` da importare nelle variabili ambiente

## Prima di caricare
Ti servono:
1. un database **PostgreSQL**
2. un database **Redis**
3. un dominio o sottodominio per il backend

## Su Hostinger
Quando carichi lo zip:
1. scegli **Node.js 20** o superiore
2. framework: se non riconosce Medusa, scegli **Other**
3. importa le variabili ambiente dal file `.env.hostinger.example`
4. modifica i valori reali

## Comandi consigliati in Hostinger
- Build command: `npm run build`
- Start command: `npm run start:hostinger`

## Modalità semplice
Se vuoi una sola app:
- `MEDUSA_WORKER_MODE=shared`
- `DISABLE_MEDUSA_ADMIN=false`

## Modalità corretta per produzione
Fai due deploy separati con lo stesso codice.

### Deploy server
- `MEDUSA_WORKER_MODE=server`
- `DISABLE_MEDUSA_ADMIN=false`

### Deploy worker
- `MEDUSA_WORKER_MODE=worker`
- `DISABLE_MEDUSA_ADMIN=true`

## URL di test
Dopo il deploy:
- `https://tuodominio/health`
- `https://tuodominio/app`

## Nota importante
Questo ZIP prepara **il backend Medusa**. Lo storefront cliente va ospitato separatamente.
