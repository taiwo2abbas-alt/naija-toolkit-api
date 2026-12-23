# Naija Toolkit API

A small, fast API with Nigerian data that developers need all the time. It has no paid upstream services, so almost every naira of revenue is profit.

| Endpoint | What it does |
|---|---|
| `GET /v1/nuban/validate?account_number=&bank_code=` | Checks a 10-digit account number against a bank using the CBN NUBAN check digit |
| `GET /v1/nuban/banks?account_number=` | Lists the banks an account number could belong to (useful for "suggest bank" dropdowns) |
| `GET /v1/banks` | 25 commercial banks with CBN and NIBSS codes |
| `GET /v1/phone/lookup?number=` | Normalises any Nigerian mobile format to local / E.164 and detects the original network |
| `GET /v1/phone/prefixes` | All mobile prefixes by network (NCC allocation table) |
| `GET /v1/states?include_lgas=false` | 36 states + FCT with code, capital, geopolitical zone and LGA count |
| `GET /v1/states/{state}` | One state with all its LGAs (`lagos`, `LA`, `abuja`, `fct` all work) |
| `GET /v1/lgas/search?q=` | Search the 774 LGAs by name |
| `GET /v1/naira/words?amount=` | `1250000.50` becomes "one million, two hundred and fifty thousand naira, fifty kobo only" |

Interactive docs are at `/docs` once it's running.

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
pytest -q                                 # 6 tests
uvicorn app.main:app --reload             # http://localhost:8000/docs
```

## Deploy (about 10 minutes)

Option A, Render:
1. Push this folder to a new GitHub repo.
2. On render.com, choose New > Blueprint and select the repo. `render.yaml` sets everything up.
3. Leave `RAPIDAPI_PROXY_SECRET` empty for now. You'll get the value from RapidAPI in step 5 below.
4. Note: Render's free tier goes to sleep after inactivity, which makes the first request slow. Once you have paying users, move to the cheapest paid plan.

Option B, any Docker host (Railway, Fly.io, Koyeb, a VPS): `docker build -t naija-api . && docker run -p 8000:8000 -e RAPIDAPI_PROXY_SECRET=... naija-api`

## List it on RapidAPI

1. Sign up at rapidapi.com and open the Provider dashboard (Studio). Choose Add API Project.
2. Name: Naija Toolkit. Category: Data (or Finance). Paste the description below.
3. Under Definitions, import `openapi.json` from this folder. All endpoints and parameters get created automatically.
4. Under Gateway > Base URL, enter your deployed URL, for example `https://naija-toolkit-api.onrender.com`.
5. Under Gateway > Security, copy the X-RapidAPI-Proxy-Secret. Set it as the `RAPIDAPI_PROXY_SECRET` environment variable on your host, then redeploy. After that, the API only answers requests that come through RapidAPI, so nobody can use it for free by calling your server directly.
6. Under Monetize, add the plans below and connect your payout method in Settings > Payouts. Before you build anything else, check which payout options (PayPal, Payoneer or bank) work from Nigeria.
7. Set the API to Public.

### Suggested pricing

| Plan | Price | Quota |
|---|---|---|
| Basic | Free | 500 requests/month, hard limit |
| Pro | $9/month | 20,000 requests/month |
| Ultra | $29/month | 150,000 requests/month |
| Mega | $79/month | 1,000,000 requests/month |

### Listing description (copy and paste)

> The all-in-one Nigeria developer toolkit. Validate NUBAN bank account numbers offline with the official CBN check-digit algorithm, and suggest which bank an account belongs to. Detect the MTN, Airtel, Glo or 9mobile network from any phone format and convert it to E.164. Get all 36 states + FCT with capitals, geopolitical zones and all 774 LGAs. Convert naira amounts to words for invoices, receipts and cheques. It's fast and has no third-party dependencies. Built for fintech onboarding forms, e-commerce checkouts, KYC flows and logistics apps.

## Limitations (also mention these in your docs)

- A valid NUBAN check means the account number is correctly formed. It doesn't confirm that the account exists or show the account holder's name. That requires a paid NIBSS-connected provider (a possible future paid tier).
- Wallet accounts at OPay, PalmPay and Moniepoint are often phone numbers and don't reliably follow the check digit. The API flags these with `looks_like_phone_number`.
- The network is based on the NCC prefix allocation. Ported numbers may now be on a different network.

## Data sources

- NUBAN algorithm: [CBN Revised Standards on NUBAN](https://www.policyvault.africa/wp-content/uploads/2024/09/NGA2313.pdf)
- Mobile prefixes: [NCC Mobile Number Allocation Table](https://ncc.gov.ng/operators/mobile-number-allocation-table)
- LGAs: [xosasx/nigerian-local-government-areas](https://github.com/xosasx/nigerian-local-government-areas) (774 LGAs)

## Ideas to grow revenue

- Add `POST /v1/nuban/bulk` (up to 100 numbers per call) and put it only in the paid plans.
- Add wards (about 8,800) and postal codes.
- Add Nigerian public holidays, plus a working-days calculator for payroll and loan apps.
