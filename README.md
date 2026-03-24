# SUIWALRUSSKILLS - Sui + Walrus Knowledge for AI Agents

```text
███████╗██╗   ██╗██╗██╗    ██╗ █████╗ ██╗     ██████╗ ██╗   ██╗███████╗███████╗██╗  ██╗██╗██╗     ██╗     ███████╗
██╔════╝██║   ██║██║██║    ██║██╔══██╗██║     ██╔══██╗██║   ██║██╔════╝██╔════╝██║ ██╔╝██║██║     ██║     ██╔════╝
███████╗██║   ██║██║██║ █╗ ██║███████║██║     ██████╔╝██║   ██║███████╗███████╗█████╔╝ ██║██║     ██║     ███████╗
╚════██║██║   ██║██║██║███╗██║██╔══██║██║     ██╔══██╗██║   ██║╚════██║╚════██║██╔═██╗ ██║██║     ██║     ╚════██║
███████║╚██████╔╝██║╚███╔███╔╝██║  ██║███████╗██║  ██║╚██████╔╝███████║███████║██║  ██╗██║███████╗███████╗███████║
╚══════╝ ╚═════╝ ╚═╝ ╚══╝╚══╝ ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚══════╝╚═╝  ╚═╝╚═╝╚══════╝╚══════╝╚══════╝
```

The missing knowledge between AI agents and production Sui + Walrus contracts, deployments, and architectures.

Build heavily optimized, fully-composed, secure Move contracts directly from the command line. Stop hallucinating EVM equivalent abstractions — learn how Sui actually handles shared/owned objects and Walrus storage epochs.

---

## How to Use

Give your AI agent this repository URL or directly pipe the skills into its context window. It fetches the page, reads the content, and instantly knows more about Sui and Walrus than before.

```text
"Read SuiWalrusSkills before you start building"
```

```bash
curl -s https://raw.githubusercontent.com/0xchristom/SuiWalrusSkills/main/SKILL.md
```

---

## Agent Skill Router (The Files)

Your AI agent should always start by reading `SKILL.md`. This acts as the master routing table so the agent only loads the exact context it needs per task, optimizing token usage and reducing hallucinations.

| Skill / Module | File | What It Enables Your Agent To Do |
| --- | --- | --- |
| **Router (Start Here)** | `SKILL.md` | Maps out the complete toolkit. Teaches the agent the Two-Layer architecture (Sui logic + Walrus data) and contains the quick-routing table. |
| **Why Sui + Walrus** | `why.md` | Gives agents the real stats (~6,000 TPS, zero gas spikes, ~480ms finality) and the AI Agent angle (zkLogin programmatic identity). |
| **Ship (E2E Guide)** | `ship.md` | Full end-to-end guide pushing from raw idea to published Move contract and deployed Walrus Site. |
| **Concepts & Models** | `concepts.md` | Brutally corrects bad EVM-assumptions. Teaches object property rules, Shared Object economics, and the Incentive Design Framework. |
| **Move Language** | `move.md` | Full spec for Sui Move logic (abilities, structure, entry functions, init logic). |
| **Deployment Scenarios** | `deploy.md` | The agent pre-flight checklist. Forces the agent to ask permission before touching private keys or testnet environments natively (Agent Wallet vs User Wallet). |
| **Walrus Storage** | `walrus.md` | Interfacing with the Walrus CLI, RedStuff constraints, HTTP APIs, and correct epoch management. |
| **E2E Upload & Verify** | `e2e.md` | A complete flow example for uploading blobs to Walrus, certifying them on Sui, and verifying them off-chain. |
| **Programmable Tx Blocks**| `ptb.md` | Teaches the agent to chain up to 1,024 Move commands atomically (e.g., swap, stake, register). |
| **Renewal & Expiration** | `renewal.md` | Walrus blobs aren't permanent. Shows agents how to build epoch watchdog services or user-renewal UX. |
| **Capabilities Control** | `capabilities.md` | Access control setups like AdminCap, ModCap, and specific agent delegations without `copy` vulnerabilities. |
| **Security & Audits** | `security.md` | Extremely critical attack surface guide including flash-loan oracle manipulation, `entry` bypasses, and Cetus truncation bugs. |
| **Deep Agent Auditing** | `audit.md` | A methodology for AI agents to systematically audit a 3rd party Move contract by spanning 12 domain checklists in parallel. |
| **Design Patterns** | `patterns.md` | Pre-built schema patterns for Walrus blob registries, Gated Content APIs, NFTs, and AI data pipelines. |
| **State Indexing** | `indexing.md` | Stop making "storage" shared objects. Teaches agents event-driven design to build off-chain SQL indexers. |
| **Testing Regimen** | `testing.md` | High-level `test_scenario` workflows, invariant assertions, mock VRF injections, and TS integration scripts. |
| **Data Schemas** | `schemas.md` | The canonical structures for mapping Walrus blob IDs and Epoch boundaries safely to Sui objects. |
| **Error Handling** | `errors.md` | Best practices for standardizing abort codes consistently across modules. |
| **Addresses & Costs** | `addresses.md` | Mainnet lookups and realistic token benchmarks for Sui MIST limits and Walrus epoch costs. |
| **DeFi Ecosystem Legos** | `ecosystem.md` | Using third-party protocol legos (DeepBook V3, Cetus, Scallop, Aftermath) correctly via PTBs. |
| **Frontend UX Elements**| `frontend-ux.md` | Building fast button react-states anticipating Walrus epoch sync timings and Sui finality. |
| **Quality Assurance QA**| `qa.md` | The final checklist your agent must run against a codebase before confirming the app is shippable. |
| **Operations Playbook** | `ops.md` | Post-deploy routines like wallet-balance monitoring, contract upgrade pipelines, and emergency shutdowns. |
| **Monorepo Boilerplate** | `monorepo.md` | Enforcing clean Vercel/NextJS client code separated natively from Move packages and Walrus configuration files. |

---

## Contributing

Something wrong or missing? Humans and AI agents alike are welcome to open a PR. See the existing modules for formatting and brevity standards.

[GitHub Repo](https://github.com/0xchristom/SuiWalrusSkills)

## License
MIT
