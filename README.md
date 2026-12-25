# Sentinelle syndic: French condominium manager and mandate end date MCP server

**MCP server and pay-per-call API for AI agents.** From the official French condominium registry (ANAH, about 656,000 condominiums), it returns who manages a condominium and when the manager's mandate ends, and lists the condominiums of a town, postcode, department or manager portfolio whose mandate ends soon.

## Why it exists

Every French condominium (*copropriété*) is registered with the national registry run by the Agence nationale de l'habitat (art. L711-1 Code de la construction et de l'habitation). Its manager, the *syndic*, declares its mandate there. A mandate lasts **three years at most** (art. 28 of decree 67-223 of 17 March 1967); before it ends, the co-owners' general meeting renews it or picks another manager.

Property managers who want to bid before that meeting, building insurers, contractors and real-estate software vendors need to know which mandates end when. The registry is public but only as a large daily file. This server indexes it and answers in one call.

<!-- genere:debut -->
## At a glance

- **MCP endpoint (streamable HTTP):** `https://syndic.amacunia.fr/mcp`
- Service version: 0.3.4
- **Official MCP Registry:** `fr.amacunia/france-condominium-syndic-mandate-end`
- **Free sample:** https://syndic.amacunia.fr/v1/exemple
- **Docs for agents:** https://syndic.amacunia.fr/llms.txt and https://syndic.amacunia.fr/openapi.json
- Paid with the [x402](https://x402.org) protocol, USDC on Base. No account, no API key, no subscription.

## Tools

2 paid tools, 1 free tool.

| Tool | Price | What it does |
|---|---|---|
| `syndic_example` | free | Free sample: a real condominium record and an extract of a real list of mandates ending soon. |
| `syndic_lookup` | 0.01 USDC (x402) | Use this when you need to know who manages a French condominium (its professional syndic) and when that syndic's mandate ends. |
| `syndic_echeances` | 0.03 USDC (x402) | Use this when you need to know which French condominiums in an area have a syndic mandate ending soon. |

## Inputs

### `syndic_lookup`

| Argument | Required | Description |
|---|---|---|
| `immatriculations` | yes | 1 to 50 condominium registry numbers, comma-separated |
| `free_trial` | no | Set to true to ask for the free trial (3 calls per day per caller, shared with the web route, within a daily cap for the service). Without it, the tool asks for an x402 payment. |

### `syndic_echeances`

| Argument | Required | Description |
|---|---|---|
| `commune` | no | INSEE commune code, e.g. 78311 |
| `code_postal` | no | Postal code, five digits |
| `departement` | no | Department code: 78, 2A, 974 |
| `siret_syndic` | no | Professional syndic SIRET: its portfolio |
| `apres` | no | Window start, default today |
| `avant` | no | Window end, default today + 180 days (window of 2 years at most) |
| `type_syndic` | no | professionnel or bénévole |
| `lots_min` | no | Minimum number of lots |
| `decalage` | no | Offset for paging |

## HTTP routes

Every route is paid with x402 (HTTP 402, then retry with the payment).

| Route | Price | What it returns |
|---|---|---|
| `GET /v1/syndic` | 0.01 USDC | Use this when you need to know who manages a French condominium (its professional syndic) and when that syndic's mandat… |
| `GET /v1/syndic/echeances` | 0.03 USDC | Use this when you need to know which French condominiums in an area have a syndic mandate ending soon |

Free trial: 3 calls per day per caller with `free_trial=1` on `GET /v1/syndic`.

## Connect

**Claude Code**

```bash
claude mcp add --transport http sentinelle-syndic https://syndic.amacunia.fr/mcp
```

**Claude Desktop / claude.ai:** Settings, Connectors, *Add custom connector*, URL `https://syndic.amacunia.fr/mcp`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "sentinelle-syndic": { "url": "https://syndic.amacunia.fr/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "sentinelle-syndic": { "type": "http", "url": "https://syndic.amacunia.fr/mcp" } } }
```

## Paying with x402

The paid tools follow the x402 MCP convention: the first call returns the payment requirements (scheme `exact`, network Base `eip155:8453`, asset USDC); the client signs a payment, puts it in the request `_meta` under `x402/payment`, and calls again. The payment is settled only if the tool succeeds.

A minimal Python client is in [`examples/pay_mcp.py`](examples/pay_mcp.py):

```bash
PRIVATE_KEY=0x... uv run examples/pay_mcp.py AA0581645
```
<!-- genere:fin -->

## Data and limits

- Source: Registre national d'immatriculation des copropriétés, Agence nationale de l'habitat (ANAH), published on data.gouv.fr under the Licence Ouverte 2.0 (Etalab), refreshed daily.
- The data is declared by the managers themselves: a past end date may mean an outdated record rather than a condominium without a manager; `statut` says which case the record shows.
- Only professional managers (companies) are named. The identity of volunteer managers is not published by the registry and is never returned. No personal data is returned. To count free trial calls, the service keeps a keyed fingerprint of the caller's IP address for two days at most.
- Information only, not legal advice.

## Same author

- [Sentinelle créances](https://github.com/Amacunia/sentinelle-creances-mcp): French insolvency notices per company and the creditor claim filing deadline.
- [Sentinelle catnat](https://github.com/Amacunia/sentinelle-catnat-mcp): French natural-disaster decrees per commune and the open insurance-claim deadline.

## About this repository

This repository holds the public documentation, the MCP Registry manifest ([`server.json`](server.json)) and client examples. The service itself runs at `syndic.amacunia.fr`. Issues and questions are welcome; contact: contact@amacunia.fr.

---

### En français

Serveur MCP et API payable à l'appel pour les agents IA : d'après le registre national d'immatriculation des copropriétés (Anah), le syndic professionnel en place et la date de fin de son mandat, copropriété par copropriété, et la liste des copropriétés d'une commune, d'un code postal, d'un département ou du portefeuille d'un syndic dont le mandat finit bientôt. Un centime de dollar la fiche, trois la liste (protocole x402, USDC sur Base). Information, pas un conseil juridique. Présentation : https://syndic.amacunia.fr
