# Nocturne

> Aid without a surveillance trail.

Nocturne is a privacy-preserving humanitarian aid protocol built for the
[Brainwave 2026 Midnight Track](https://brainwave-2026-midnight-track.devpost.com/).
Recipients prove that they satisfy a campaign's eligibility policy on their own
device. Midnight verifies the zero-knowledge proof, rejects repeat claims with a
campaign-scoped nullifier, and exposes only aggregate accountability data.

**Live product:** https://nocturne-lab.oar-voguish-7e.chatgpt.site

## North-star goal

Make humanitarian aid independently auditable without turning vulnerable people
into entries in a permanent identity database.

## Why Nocturne should exist

Conventional aid systems often make a false trade: reveal recipient records to
prove that funds were distributed, or protect recipients and weaken donor
confidence. Nocturne separates those concerns.

| The public can verify | The network never learns |
| --- | --- |
| Campaign policy and state | Name or government ID |
| Amount released | Income and vulnerability score |
| Total unique claims | Household composition |
| Every nullifier is one-time | Recipient-to-region linkage |

## Product experience

- Editorial-quality, responsive relief operations dashboard.
- Four-step recipient claim flow with local credential processing.
- Campaign-scoped proof receipt and live aggregate updates.
- Privacy Lens that shows the exact data visible to recipients, donors,
  auditors, and network observers.
- Compact protocol explainer embedded in the product.
- Lace 4.x / PreProd connector source with an explicit guided-demo fallback.

## Midnight protocol

The Compact contract in [`protocol/contract/nocturne.compact`](protocol/contract/nocturne.compact)
implements:

- organizer authorization derived from a private witness;
- enrollment by eligibility commitment rather than recipient identity;
- a paused/active/closed campaign state machine;
- zero-knowledge set-membership checks;
- campaign-scoped nullifiers and one-time claim enforcement;
- a campaign cap and shielded voucher mint/send path; and
- public aggregate counters without recipient attributes.

```mermaid
flowchart TD
    A["Approved issuer"] -->|eligibility commitment| B["Campaign set"]
    C["Recipient device"] -->|private credential| D["Compact circuit"]
    B --> D
    D -->|valid proof + nullifier| E["Midnight ledger"]
    E -->|shielded voucher| C
    E -->|aggregate receipt| F["Donor / auditor"]
```

Private values are supplied through witnesses and stay on the claimant's device.
Only values explicitly passed through `disclose()` become public contract data.

## Repository map

```text
app/                    Product UI and guided proof experience
protocol/contract/      Compact contract, witnesses, generated-binding adapter
protocol/api/           Deploy/join/observe/call API layer
protocol/browser/       Lace connector and browser providers
protocol/tests/         Contract policy and authorization tests
docs/                   Architecture, security, judge demo, Devpost copy
public/og.png            Submission/social artwork
```

## Run the product UI

Requirements: Node.js 22.13 or later.

```bash
npm ci
npm run dev
```

Open the URL printed by Vite. Build the production artifact with:

```bash
npm run build
```

The public deployment is HTTPS. On local HTTP previews, a pure client SHA-256
fallback keeps the guided claim flow functional because Web Crypto may omit
`subtle`; production browsers use native Web Crypto.

## Compile and deploy the protocol

The Compact compiler and Docker proof server are external prerequisites. See
[`protocol/README.md`](protocol/README.md) for the exact local, Preview, and
PreProd workflow. A funded wallet is intentionally never committed to this
repository.

After deploying, set `VITE_DEFAULT_CONTRACT` to the returned contract address and
serve the compiled ZK artifacts from the application origin.

## Verification performed

- Production UI build succeeds.
- Browser claim journey completes from credential to receipt.
- Aggregate claim count and disbursement update after a valid proof.
- Wallet absence resolves to a clearly labeled guided-demo session.
- Desktop visual QA covers the dashboard, completed claim, privacy lens, and
  Compact architecture sections.

Compact compilation and a public-network transaction require the official
compiler, a local proof server, and wallet-owned tNIGHT/DUST. Those credentials
and binaries are not embedded in this package.

## Documentation

- [Devpost submission copy](docs/DEVPOST_SUBMISSION.md)
- [Architecture and privacy data flow](docs/ARCHITECTURE.md)
- [Security and threat model](docs/SECURITY.md)
- [Two-minute judge demo](docs/JUDGE_DEMO.md)

## License

MIT — see [LICENSE](LICENSE).
