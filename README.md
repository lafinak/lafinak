<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f2d3d,100:3b82f6&height=170&section=header&text=J%C3%A1n%20Lafko&fontSize=52&fontColor=ffffff&animation=fadeIn&desc=Agentic%20Engineering%20%C2%B7%20Ko%C5%A1ice&descSize=18&descAlignY=72" alt="Ján Lafko – Agentic Engineering" width="100%"/>

<a href="https://github.com/lafinak"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=3B82F6&center=true&vCenter=true&width=620&lines=AI+agent+orchestration;Verification+gates+for+agentic+stacks;Fixing+open+source+from+%2Fproc+up;DevOps+%C2%B7+Docker+%C2%B7+Linux" alt="Typing SVG"/></a>

<br/>

<img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white"/>
<img src="https://img.shields.io/badge/MCP-111827?style=for-the-badge&logo=modelcontextprotocol&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white"/>
<img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<br/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Medusa-7C3AED?style=for-the-badge&logo=medusa&logoColor=white"/>
<img src="https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white"/>
<img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white"/>

<br/><br/>

[**Open source**](#-open-source) · [**Projects**](#-projects) · [**How I work**](#-how-i-work) · [**Stack**](#-stack) · [**Read the claims correctly**](#-read-the-claims-correctly) · [**Contact**](#-contact)

</div>

---

> **2026 in one line:** from my first agentic container to my own verification tooling, fixes in open source and deployed projects.
> I focus on **AI agent orchestration, automation and DevOps** – and on proving that an agentic stack actually works, not just that it looks like it does.

## 🚩 Open source

| Project | What I did | Proof |
| --- | --- | --- |
| **[Turbo Flow](https://github.com/marcuspat/turbo-flow)** · agentic dev environment | Built **tf-verify** while working on a client e-shop; it became part of Turbo Flow v4. **200+ checks in 56 gates** that verify the whole agentic container (tools, MCP servers, hooks, memory) and the deployed state of the project after every day. | [`tf-verify.sh`](https://github.com/marcuspat/turbo-flow/blob/fix/v4-scripts-verify/devpods/tf-verify.sh) · [case study](https://www.adventureonthewave.com/case-studies/jan-lafko) |
| **[RuvNet Brain](https://github.com/stuinfla/ruvnet-brain)** · knowledge base for Claude Code | Got it running in an isolated Linux container and fixed model-loading bugs: from **hanging forever without network to 710 ms**, and a self-heal for a truncated ONNX model on which onnxruntime's WASM fallback deadlocked the process (27 of 28 threads parked in `futex_wait_queue`, traced via `/proc`). Wrote the regression test. | [CONTRIBUTORS.md](https://github.com/stuinfla/ruvnet-brain/blob/main/CONTRIBUTORS.md) · [#27](https://github.com/stuinfla/ruvnet-brain/issues/27) · [#29](https://github.com/stuinfla/ruvnet-brain/issues/29) · [regression test](https://github.com/stuinfla/ruvnet-brain/blob/main/tests/regression/reader-deadlock-pr0p.mjs) |

> [!TIP]
> The short version of the RuvNet Brain story: a half-downloaded `.onnx` file made onnxruntime fall back to WASM, which froze the event loop on the second query. An in-process `setTimeout` can never catch that – only an OS-level timeout can. So the fix heals the cache instead of waiting for a timeout that never fires.

## 🧪 Projects

| Project | What it is | Built with |
| --- | --- | --- |
| **GEMOR e-shop** · *private, client work* | Workwear (GORE-TEX) e-shop: Medusa backend in a container on Railway, storefront on Vercel, Payload CMS and a Helios ERP sync module (products, stock, orders). Built in a **12-day sprint with AI agents** – tasks in Beads, a git tag at the end of every day, gates via tf-verify. · [storefront preview](https://v0-amber-one-20.vercel.app/sk) | Medusa · Redis · Payload CMS · Docker-in-Docker · Railway · Vercel |
| **[doors](https://github.com/lafinak/doors)** | IBM DOORS → Git-native requirements with Doorstop: ReqIF importer, ISO 26262 schemas, GPG reviewer sign-off, CI with a [live traceability report](https://lafinak.github.io/doors/). | Python · Doorstop · GitHub Actions · GPG |
| **[amresort-audit](https://github.com/lafinak/amresort-audit)** | Performance and accessibility audit of a live site. Found a 43 MB autoplaying background video behind 20–70 s mobile load times. | Lighthouse · axe-core |
| **[eFaktura](https://github.com/lafinak/eFaktura)** | Peppol / EN 16931 e-invoicing readiness checks for local companies ahead of the 2027 mandate, with printable reports and contract generation. | Python · Peppol |
| **Solar panel company website** | Static HTML site with an admin where a headless Claude Code agent keeps optimizing content for SEO and AI search (GEO/AEO). In preview. | HTML · Claude Code (headless) |
| **Attendance platform** · *forestry company* | Attendance, fleet and reports, designed with the SPARC methodology. | SPARC · Turbo Flow |

## 🧭 How I work

```mermaid
flowchart LR
    A[Plan] --> B[Research] --> C[PRD] --> D[ADRs] --> E[Swarm the rest]
    E --> F{tf-verify gates}
    F -- fail --> E
    F -- pass --> G[git tag day-N-end] --> H[Deploy]
```

- **Reviewer ≠ builder.** The model that writes the code is never the one that reviews it (Claude ↔ GLM / Z.ai).
- **Gates, not vibes.** If a gate trips, I fix the setup – I don't add an exception.
- **Every day ends with a tag**, so any day can be rolled back.
- **Tasks live in git** with [Beads](https://github.com/gastownhall/beads), so agents and humans read the same backlog.

## 🛠 Stack

| Area | Tools |
| --- | --- |
| AI | Claude Code (incl. headless `claude -p`), MCP servers, multi-model workflow (Claude, GLM / Z.ai) |
| Languages | TypeScript · Bash / Shell · Rust · Python · HTML/CSS |
| Dev & data | Node.js · Medusa · Redis · Payload CMS · databases |
| DevOps | Docker · dev containers · Linux · tmux · Railway · Vercel · git worktrees · npm/npx · cargo |
| Collaboration | Git/GitHub · Beads (git-based issue tracking) · open source |

## 🔎 Read the claims correctly

| Claim | What it means | What it does not mean |
| --- | --- | --- |
| "Built tf-verify" | I wrote the acceptance-gate script during my own project and it was taken into Turbo Flow | I am not the maintainer of Turbo Flow |
| "Fixed model-loading bugs in RuvNet Brain" | Two bugs found and fixed in #29, network hang reported in #27, regression test in the suite | I did not patch onnxruntime itself – the fix handles its WASM fallback failure |
| "Helios ERP sync" | A sync module with unit tests for products, stock and orders | Not yet cut over to the client's live ERP |
| "Solar website" | Finished and running in preview | Not yet on a production domain |

## 🏐 Off the keyboard

Handball – HK Košice youth, HK Tatran Prešov, ŠK Zemplín Trebišov – plus handball and basketball during an exchange year in Alberta, Canada.

## 📫 Contact

<a href="mailto:lafkojan@gmail.com"><img src="https://img.shields.io/badge/Email-lafkojan%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/jan-lafko-b7a7b8351"><img src="https://img.shields.io/badge/LinkedIn-Ján_Lafko-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://github.com/lafinak/zivotopis"><img src="https://img.shields.io/badge/CV-PDF_(SK)-1f2d3d?style=for-the-badge&logo=readdotcv&logoColor=white"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3b82f6,100:1f2d3d&height=100&section=footer" width="100%"/>
