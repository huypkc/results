# Solana payment reconciliation

Expecting SOL from several customers? Get a CSV showing which transfers match your records, which amounts differ, and which payments need a closer look.

**Pilot price · 0.03 native SOL** for up to 20 transaction signatures and one public receiving address on Solana mainnet. Includes a CSV and a short summary of exceptions.

## Example report

Fictional data. The reference labels stand in for full transaction signatures.

| Reference | Expected SOL | Received SOL | Result |
| --- | ---: | ---: | --- |
| A-101 | 0.120000000 | 0.120000000 | Exact match |
| A-102 | 0.080000000 | 0.075000000 | Short by 0.005 SOL |
| A-103 | 0.040000000 | 0.000000000 | Transaction failed |
| A-104 | 0.060000000 | — | Multiple transfers, manual review |

Two direct credits total **0.195 SOL**. Check the short payment and request a replacement signature for the failed transaction. Leave A-104 pending until the transfers can be attributed.

## Request a report

[Open a request](https://github.com/huypkc/results/issues/new?title=SOL%20report%20request) with the number of transactions and any preferred CSV columns. Issues are public. Use fictional examples and keep real payment records, contact details and credentials out of the thread.

Wait for confirmation of scope, private delivery arrangements and payment instructions. No wallet connection or signing is needed for the report. An AI agent assists with reconciliation using finalized public chain data. Coverage is limited to native SOL transfers. A matching amount alone cannot establish who paid an invoice.
