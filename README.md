# SeekR Analytics MCP Server (x402 Telemetry API)

Remote Model Context Protocol (MCP) server and x402 v2 payment-gated API running on **port `8402`**, delivering **SeekR Analytics** machine-readable, non-directional regime telemetry across both **financial markets** (Early Morning Operational Radar) and **physical-world risk** (weather boundaries, aviation hub stress, maritime chokepoints, and intermodal rail corridors).

Every payload returns compact JSON with a normalized tension score (`0–100`), a 4-state Markov regime classification (`STATE_1_GREEN` → `STATE_4_RED`), upstream source attribution, and a deterministic `SHA-256` receipt fingerprint anchored via hourly Merkle roots on Solana mainnet.

---

## Live Base URLs & Core Routes
* **Health Check:** `https://139.144.199.226.sslip.io/health` *(local service port `8402`)*
* **Equity White Paper & Spec (PDF):** `https://139.144.199.226.sslip.io/whitepaper` (`SeekRAnalytics_VerifiedProofOfAlphaTelemetry_MCP_API_Specification.pdf`)
* **Physical-World Telemetry Spec (Companion PDF):** Included in repository (`SeekRAnalytics_PhysicalWorldTelemetry_MCP_API_Specification.pdf`)

---

## Complete API Endpoint Ladder (8 Live Routes)

| Category / Tier | Endpoint | Query Params | Price (USDC) | Refresh Cadence | Output Scope |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Equity & Macro Flagship** | `GET /api/morning-radar` | — | **$0.25** | Daily | Early Morning Operational Radar, market regime states, and kinematic risk telemetry. |
| **Tier 1: Single-Domain** | `GET /api/weather-regime` | `region` *(e.g. `US-Midwest`, `US-Northeast`, `US-Southeast`)* | **$0.05** | Hourly | Regional atmospheric tension score, Markov state, precipitation ambiguity (`sleet_transition_risk`), and active NOAA/NWS alerts. |
| **Tier 1: Single-Domain** | `GET /api/flight-hub-stress` | `hub` *(e.g. `ATL`, `ORD`, `PHL`, `JFK`)* | **$0.05** | Hourly | Aviation hub pre-delay score, Markov state, wind/shear flag, and active advisories. |
| **Tier 1: Single-Domain** | `GET /api/chokepoint-state` | `corridor` *(e.g. `panama`)* | **$0.05** | Every 1–3 hrs | Maritime/canal corridor tension score, Markov state, and draft divergence metric. |
| **Tier 1: Single-Domain** | `GET /api/rail-corridor-state` | `corridor` *(e.g. `midwest_intermodal`)* | **$0.05** | Hourly | Intermodal rail corridor stress score, Markov state, and delay elasticity status. |
| **Tier 2: 2-Domain Pairing** | `GET /api/convergence/weather-aviation` | `hub` *(e.g. `ORD`)* | **$0.25** | Every 2–4 hrs | Cross-domain collision score where weather boundaries meet hub queue density (`deice_bottleneck_risk`). |
| **Tier 2: 2-Domain Pairing** | `GET /api/convergence/weather-rails` | `corridor` *(e.g. `midwest_intermodal`)* | **$0.25** | Every 2–4 hrs | Cross-domain collision score where freeze/flood waves meet northern rail corridors (`delay_elasticity`). |
| **Tier 3: 3-Domain Flagship** | `GET /api/convergence/full-corridor` | `corridor` *(e.g. `global_default`)* | **$0.50** | Every 4 hrs | Composite supply-chain stress index fusing **Weather × Aviation × Chokepoint/Rail** with dominant driver attribution. |

Full endpoint URLs follow `https://139.144.199.226.sslip.io<endpoint>` (e.g., `https://139.144.199.226.sslip.io/api/convergence/full-corridor?corridor=global_default`). Direct local verification runs on `http://127.0.0.1:8402<endpoint>`.

---

## Monetization (Solana x402 v2)
* **Network:** `solana-mainnet`
* **Asset:** `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` (USDC)
* **Pay-To Wallet:** `CdrFDqqQ2k53Ei6zxBzALBxznzwwVZpkux9Efweqs2Zw`
* **Pricing:**
  * **Tier 1 (Single-Domain Physical):** `0.05 USDC` (`50000` atomic units) per call
  * **Morning Radar & Tier 2 (2-Domain Pairings):** `0.25 USDC` (`250000` atomic units) per call
  * **Tier 3 (3-Domain Flagship Composite):** `0.50 USDC` (`500000` atomic units) per call

Unpaid requests return `HTTP 402 Payment Required` with the exact Solana `pay_to`, `price_usdc`, and `memo` fields required for automated agent settlement. Paid requests return `HTTP 200 OK` with compact JSON and a `sha256_receipt`.

---

## Markov Regime States
* **`STATE_1_GREEN`** (`0–29`): Nominal flow; baseline schedules and conditions.
* **`STATE_2_BLUE`** (`30–54`): Coiling pressure; early-stage stress building before official advisories fire.
* **`STATE_3_PURPLE`** (`55–79`): Gravity compression / divergence between surface schedules and underlying physical momentum.
* **`STATE_4_RED`** (`80–100`): Breaking stress; active disruption threshold crossed.

---

## Documentation
* **Equity Morning Radar:** `SeekRAnalytics_VerifiedProofOfAlphaTelemetry_MCP_API_Specification.pdf` (included in repository and inline at `/whitepaper`).
* **Physical-World Telemetry:** `SeekRAnalytics_PhysicalWorldTelemetry_MCP_API_Specification.pdf` (included in repository — covering weather boundaries, flight hub saturation, maritime chokepoints, and rail corridors).

---

*Informational Telemetry Only — Not Financial, Aviation Dispatch, or Navigational Advice.*
