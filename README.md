# QRGeoGuard Dataset

Synthetic data and QR-code image assets for QRGeoGuard, a location-aware QR payment-security project. The dataset can be used to evaluate QR validation, geofence checks, signed responses, transaction outcomes, and simulated attack scenarios.

> **Research/testing use only.** The data is supplied under the `synthetic` directory and represents simulated/test records, not verified real-world customer transactions. Public-key and signature fields are provided as dataset artifacts; do not treat the QR codes or account identifiers as production payment credentials.

## Repository contents

- `datasets/synthetic/` — 14 CSV tables
- `qr_png/` — 100 QR-code PNG images (QRG000001–QRG000100)

| CSV file | Records | Contents |
| --- | ---: | --- |
| attacks: `attack_scenarios.csv` | 1,500 | Simulated validation events and inputs |
| `expected_outcomes.csv` | 1,500 | Ground-truth labels, expected actions and reasons |
| `transactions.csv` | 5,000 | Simulated payment transactions and verdicts |
| `gps_measurements_simulated.csv` | 500 | Simulated GPS observations and expected actions |
| `qr_codes.csv` | 100 | QR payloads, signatures, destinations and image paths |
| `placements.csv` | 100 | Placement and geofence metadata |
| `terminals.csv` | 100 | Terminal metadata and public keys |
| `issuance_log.csv` | 100 | Issuance log records and proofs |
| `customers.csv` | 100 | Test customer identifiers and aliases |
| `bank_accounts.csv` | 200 | Simulated account identifiers and balances |
| `merchants.csv` | 50 | Merchant metadata |
| `banks.csv` | 6 | Provider metadata |
| `checkpoints.csv` | 1 | Signed issuance-log checkpoint |
| `issuer_keys.csv` | 1 | Issuer public key metadata |

Counts exclude CSV headers. Tables relate through identifiers such as `qr_id`, `merchant_id`, `placement_id`, `account_id`, and `case_id`. The `case_id` field joins attack scenarios to expected outcomes; `qr_codes.csv` contains image paths relative to the repository root.

## Getting started

Clone or download the repository and load the CSV files with your preferred data analysis tools. For example:

```python
import pandas as pd

transactions = pd.read_csv("datasets/synthetic/transactions.csv")
attacks = pd.read_csv("datasets/synthetic/attack_scenarios.csv")
outcomes = pd.read_csv("datasets/synthetic/expected_outcomes.csv")
evaluation = attacks.merge(outcomes, on="case_id")
print(evaluation["expected_action"].value_counts())
```

Keep the original tables and QR image paths intact when using the data for reproducible experiments. The QR images should be treated as test artifacts only.

## Dataset provenance

Uploaded from the QRGeoGuard project team's supplied `QRGeoGuard_Data_Only.zip`. The CSV and PNG contents are preserved in their original relative layout. No dataset license was supplied with the archive.
