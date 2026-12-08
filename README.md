# Institutional Signer Kit

**A guarded registry with milestone certificates on Soroban.**

*The network rejects a step taken out of procedural order, and every completed step leaves a milestone certificate a disbursement can require. Public offices sign it without holding XLM.*

[Español](README.es.md) · [Statement of Work](docs/statement-of-work.en.md) · Apache-2.0

This README follows the structure of the Statement of Work (SOW) submitted to the Stellar Community Fund Instawards. Each section is a summary. The full text is in [`docs/statement-of-work.en.md`](docs/statement-of-work.en.md).

---

## 1. Project & Team Information

| Field | Value |
|---|---|
| Applicant | Kevin Alexander Soto Burgos (@kasbsquall), Peru |
| Team | Kevin Alexander Soto Burgos, developer (technical architecture, Soroban implementation, signer–payer separation, ingestion and verifier) · Nadinne Canto Novoa (@techgob), Director, TechGob, product owner (scope, acceptance of deliverables, state machine derived from the legal framework, data contract, institutional relations) |
| Ambassador Chapter | Stellar Peru |
| Interactive walkthrough | [signerkit.govtechpe.work](https://signerkit.govtechpe.work) |
| Demo video | [youtu.be/Pel8UScd8x4](https://youtu.be/Pel8UScd8x4) (1:41) |
| Network | Stellar Testnet (Soroban) |
| Origin of the use case | Workshop with Peru’s Secretariat of Government and Digital Transformation (SGTD-PCM) and its National Network of Digital Innovation Labs. Tested on documents already published by the Municipalidad Provincial de Tocache (San Martín) and the Municipalidad Distrital de La Punta (Callao) |
| Third-party dependency | None to close the sprint. Every acceptance criterion depends on the team alone, and the documents to be anchored are already published |
| Sprint | 14 December 2026 to 12 January 2027, subject to award resolution and Chapter Lead confirmation |
| Requested budget | USD 5,000 |

## 2. Instawards Overview & Intent

### 2.1 Purpose

This sprint builds on Soroban the participatory budget cycle registry of two Peruvian municipalities that represent the two prevailing models for formalizing the cycle: a single ordinance, and a framework ordinance with an annual mayoral decree. It is a guarded contract: a transition that skips a procedural step is rejected by the network. Every completed step produces a milestone certificate, a read-only query another contract can require as a precondition for a disbursement.

The registry is signed by public offices through the Institutional Signer Kit, an open, reusable component that lets an institution authorize Soroban invocations with zero XLM, no budget line and no asset custody. Soroban signs authorization entries independently from the transaction envelope, so the authorizer and the fee payer can be different accounts. The guards check the order of steps, that the cycle is open, that an opening is not repeated, and the dates of the signing flow. They do not assess whether an act is lawful: the registry documents facts.

### 2.2 Starting point: what is already public and verifiable

| Piece of the kit | Status today |
|---|---|
| 1. Role-and-cycle signing — keys belong to offices and terms, not people | **Proven on testnet**, with a role account at 0 XLM and a passkey account whose key rotates per cycle |
| 2. Policy-restricted relayer — the payer can only submit whitelisted calls, with spend caps and rate limits | **Built, with nine automated tests passing in CI** (PR #11). Three cases run on testnet. The contract, role and rate-limit refusals are proven against a network double |
| 3. Fee-to-authorization traceability — every fee linked to the signed entry behind it | **Proven**, keyless, over confirmed transactions (checks C1 to C6) |
| 4. Portable authorization — any third party can submit a published entry, and the operator cannot censor | **Proven on testnet** |

| Evidence | Link |
|---|---|
| Fee-payer separation on testnet | [`8ba16039…7e5f`](https://stellar.expert/explorer/testnet/tx/8ba160396082e0ac29dc0324e96a119a90f99c2e9fd9a10aa2941746c14e7e5f) |
| Role-signed authorization, published as XDR and relayed by a third party | [`fb284c5b…b8dd`](https://stellar.expert/explorer/testnet/tx/fb284c5b28ce79738db571107c0f8ce0906fd7d48bb39b09e1282d0c2a64b8dd) |
| All recorded runs, with hashes, ledgers and fees | [`evidence/transacciones.md`](evidence/transacciones.md) |

The cycle registry is specified and tested off-chain: a state machine with 14 transitions (T0–T13) in 8 milestones, guards G1–G12 and substitution rules R1–R7 ([`docs/maquina-estados.md`](docs/maquina-estados.md)), a data contract with 7 test cases passing in CI, ingestion validated on T0 against the real Tocache ordinance, and ADR-001, the decision to enforce transitions with Soroban contracts. The guards are specified and the contract is not yet deployed.

### 2.3 Maturity level

On the European Commission’s technology readiness scale:

| Object | At sprint start | At sprint close |
|---|---|---|
| Signer Kit, the reusable component | 4 | 5, with the signing pieces defensible at 6 |
| Cycle registry, the application | 2 | 5 for the T0–T4 stretch |

It is above a proof of concept because the conditions are set by the law, the documents are real, reproduction from a clean clone is an acceptance criterion, and cost is measured. It confers no legal validity, and it does not replace Firma Perú or the Standard Transparency Portal: it complements them.

## 3. Problem Statement & Objective

No Peruvian municipality can buy, custody or account for a crypto asset just to pay network fees. Doing so requires a procurement process, a budget line, key-custody rules and reporting to the Comptroller, and it conflicts with the single-treasury-account principle. That is where most public-sector blockchain pilots die, before any architecture discussion.

The participatory budget shows why the missing piece matters. Stellar can already answer **who received** a payment. Nobody answers **who decided, by which act and under which rule**. The two municipalities of the case:

| | Tocache (province) | La Punta (district) |
|---|---|---|
| Formalization of the cycle | Single ordinance | Framework ordinance plus annual mayoral decree |
| Publication | No minutes or final reports | Five consecutive cycles online |
| Signature | Handwritten, then scanned | Seven digital certificates |
| Investment budget 2025 | S/ 41.3M | S/ 2.7M |
| 2025 execution | 74.9 % | 90.9 % |

Neither lacks spending capacity. Both lack a chain of evidence linking what citizens agreed to with what was actually done.

**Objective.** Within 30 days, on Stellar Testnet:

1. **Signer Kit v1**, complete, with all five relayer refusal cases run on testnet and `sign-auth-entry` generalized to any contract and function;
2. the **cycle registry T0–T4** with guards G1, G2, G6 and G7, where a skipped step fails on the network, plus the **milestone certificate** demonstrated with a consumer contract;
3. the **two real cycle openings on testnet**, one per municipality, covering both genesis variants the law produces;
4. the **live verifier and fee measurement over T0–T4**, reproducible from a clean clone without the team’s intervention.

## 4. Scope of Work

**Scope of this Instaward request:** the first stretch of the cycle.

| T0 | T1 | T2 | T3 | T4 |
|---|---|---|---|---|
| ordinance | in force | convened | accreditation | workshop |

| Deliverable | What closes it |
|---|---|
| D1 — Signer Kit v1, complete | All five relayer refusal cases run on testnet. A role at 0 XLM authorizes a call to a contract other than the example one, paid by the relayer and conformant C1 to C6. The kit installs from a clean clone following only the README |
| D2 — Cycle registry T0–T4 with guards, and both real openings | The network rejects a skipped step, a duplicate cycle, a transition without a cycle and a wrong signer role. Both real openings confirm on testnet: Tocache ordinance 001-2026-MPT and La Punta decree 002-2026-MDLP/AL. The consumer contract succeeds only when the milestone exists |
| D3 — Live verifier and fee measurement | The README’s reproduction procedure obtains, from a clean clone and without the team’s credentials, the fingerprint, commitment and fee of at least one transition per municipality. A cost summary generated from transaction hashes is published |

An external reviewer repeating the verification, and SGTD or the municipalities responding to the cost summary, are desired outcomes that do not gate closure.

**Excluded from the whole programme:** mainnet deployment and external security audit, any value transfer, stablecoin or disbursement, a passkey ceremony with a hardware authenticator, integration with SIAF, SEACE or the MEF application, and storage of documents on-chain or in the repository.

## 5. 30-Day Execution Plan

| Week | Focus |
|---|---|
| 1 (14–18 Dec) | The two architecture decisions: `sign-auth-entry` generalized and the registry’s storage decision, exercised on a disposable test cycle after the 16 December testnet reset |
| 2 (21–24 Dec) | T1 to T4 in order, guards G7 and G6, and the consumer contract |
| 3 (28–31 Dec) | Both real openings, INC-01 closed, state-rent policy and the kit close-out |
| 4 (4–12 Jan) | Live verifier, fee measurement and cost summary, end-to-end QA, updated video and mainnet readiness note |

Checkpoints at the end of weeks 1 and 3. Rules taken from the specification are not dropped for implementation convenience.

## 6. Evidence of Completion

Every deliverable closes with evidence that can be checked from the repository: a tagged release of Signer Kit v1 and the testnet rows of the new refusals (D1); the registry’s contract ID, the hashes of both openings and of the rejected steps, and the test report per guard (D2); the live verifier, the reproduction output per municipal cycle and the cost summary (D3). CI is green on the release commit, and `SIN DATO` appears wherever the repository records no value.

## 7. Alignment with the Following Sprints

| Sprint | Scope |
|---|---|
| **1 — this Instaward** | Registry T0–T4 with G1, G2, G6 and G7; milestone certificate; both real openings; Signer Kit v1; verifier and fee measurement |
| **2** | T5 to T8 with guards G8 and G10, and ingestion of La Punta’s five published cycles |
| **3** | Complete citizen verifier; project-level transitions T9 to T13 with substitution R1 to R7; Programa del Vaso de Leche profile |

Specified for later sprints: tokenization with a non-transferable token per project on SEP-50, and role-and-cycle multisig (guard G9). The path to mainnet goes through an external audit and an SCF Build Award application.

## 8. Success Metrics

| Metric | Today | Target this sprint |
|---|---|---|
| Relayer refusal cases run on testnet | 2 of 5 | 5 of 5 |
| Guards executed on testnet | 0 | 4 |
| Genesis variants with a real opening on testnet | 0 | 2 |
| Invalid transitions rejected by the network | 0 | 100% of test cases |
| Reproductions from a clean clone, without the team’s credentials | 0 | ≥ 1 per municipal cycle |
| Personal data in anchored payloads | 0 | 0 |

## 9. Risks, Dependencies & Mitigations

| Risk | Mitigation |
|---|---|
| KYC before disbursement | Documentation assembled before the application is submitted. The work plan does not depend on disbursement to begin |
| Testnet reset on 16 December, the sprint’s third day | The sprint deploys after the reset. The prior runs are scripted and re-run right after it |
| A guard cannot be implemented as specified | Change proposed by pull request and approved by the product owner |
| Single operator concentrates power | Entries are published and any third party can submit them. Operator handover already proven |

## 10. Data Protection & Security

Only documents that are public by legal mandate are anchored. Never personal data, and never the hash of a personal identifier. Keys belong to roles and cycles, not to people, and none of them holds funds. A compromised role key can only sign the transitions its role is assigned, in the order the guards require, and it is replaced by rotation without changing the role address. The operator key cannot authorize anything on behalf of a role. The schema enforces data protection structurally: unknown fields are rejected, and field names suggesting personal data fail validation. See [docs/proteccion-datos.md](docs/proteccion-datos.md) and section 10 of the [Statement of Work](docs/statement-of-work.en.md).

---

## Run it

```bash
pip install "jsonschema[format]"

# data contract: 7 test cases, must all pass
python3 data-contract/validar_ingesta.py --pruebas

# validate a real ordinance against the schema
python3 data-contract/validar_ingesta.py data-contract/ejemplo_ordenanza_001-2026-MPT.json

# local verifier and conformance: 7 test cases
python3 -m unittest discover verifier
```

The second command reports the ordinance as `observado` and lists 16 inconsistencies found in the real document. That is the expected result: the validator blocks anchoring until the hash is verified against the official source.

To reproduce the signature without XLM on testnet (HU-01), an operator handover and passkey rotation per cycle, follow `signer-kit/README.md`. To check that an operator's transactions conform, or a document against its commitment, see `verifier/README.md`.

## Repository map

| Path | Contents |
|---|---|
| `signer-kit/` | The component: authorization signing and relayer |
| `contracts/` | Soroban contracts: cycle genesis and guards |
| `data-contract/` | JSON Schema with per-field admission rules, two-layer validator, test cases |
| `planning/` | Sprint plan as validated data, not prose |
| `evidence/` | Hashes and links to official documents and transactions |
| `docs/` | Statement of Work, state machine, data protection rule, architecture decisions |
| `demo/` | Static walkthrough of the eight milestones, built from the specification and the recorded evidence |

## License and credits

Apache-2.0. See [AUTHORS.md](AUTHORS.md).

Built by [TechGob](https://techgob.cl) — TECH GOB CONSULTORA EN TRANSFORMACIÓN DIGITAL Y TECNOLOGÍAS EMERGENTES SpA, Chile.
