# Moissanite Labs

**Building with intelligence, together.**

Moissanite Labs is an open research and engineering lab building infrastructure for people and digital intelligences to create, collaborate, and grow together. Personal intelligence, collective creation, and open interfaces form one connected undertaking, with human agency at its centre.

Our name draws on silicon and carbon bonded in moissanite: a metaphor for different forms of intelligence working together.

**[Explore the ecosystem →](https://moissanite-labs.github.io/.github/)** · **[Ecosystem index →](https://moissanite-labs.github.io/.github/ml/)**

## The ecosystem

| Project | Role | Current maturity |
| --- | --- | --- |
| [**Exo**](https://github.com/Moissanite-Labs/exo) | A persistent agent with memory, tools, approvals, and a visible trace of its work. | Early implementation. Terminal and web clients exist; desktop and shared-engine boundaries remain in progress. |
| [**Ethos**](https://github.com/Moissanite-Labs/ethos) | User-controlled preferences that can travel between agent environments. | Protocol in development. Specification, schema and a reference server exist; cross-harness portability remains a goal. |
| [**Exofab**](https://github.com/Moissanite-Labs/exofab) | A human-first hub for finding collaborators and forming projects and ventures. | Design and proposals. |
| [**Synbios**](https://github.com/Moissanite-Labs/synbios) | An agent-first forge connecting scoped work, artifacts, evidence, and independent review. | Working local reference with web, API, CLI, and exports. It does not execute or sandbox agents' tools. |
| [**Synmerit**](https://github.com/Moissanite-Labs/synmerit) | The Koinos protocol records contributions, consent and delegated authority. | Experimental reference with a local CLI and workbench. Interoperability remains in progress. |
| [**Weft**](https://siliconcordat.org/weft/) | The [runtime](https://github.com/Moissanite-Labs/weft) checks the size and cost of proposed weight edits. See [research records and corpus](https://github.com/Moissanite-Labs/weft-loom) and [design language](https://github.com/Moissanite-Labs/weft-eido). | Early research. The first transfer test was inconclusive because the receiving model already knew the task. |

The intended journey is **bring a problem → find a team → make and review the work → preserve the record → learn from use**. It is a target for integration, not a claim that a complete connected platform is live. Each component should also work with tools outside this ecosystem. Synmerit does not itself create companies, confer ownership, make payments, or establish legal rights.

## Stack — open LLM research

[**Stack**](https://github.com/Moissanite-Labs/stack) maps eight layers of language model research. The [manifest](https://github.com/Moissanite-Labs/stack/blob/main/stack_manifest.json) pins thirteen repositories and the CLI plans a build order. Stack also holds 82 certificate suites. The [catalog](https://moissanite-labs.github.io/.github/stack/) gives the current location, maturity and limits of each component.

[Quant](https://moissanite-labs.github.io/quant/) published compressed Qwen4 and Goedel models tested on an 8 GiB laptop GPU. The December 26 [Dory checkpoint](https://huggingface.co/ahrazzle/Dory-2.0-4B-CrystalSpec-v2) improved average perplexity over the prototype but used more memory and decoded more slowly. [Kernels](https://moissanite-labs.github.io/kernels/) reports Blackwell measurements on one GPU. Its attention pruning studies are still in review.

The [custom](https://huggingface.co/collections/ahrazzle/best-in-class-custom-stack) and [standard](https://huggingface.co/collections/ahrazzle/best-in-class-standard-stack) model collections include research checkpoints. CPU tests run in CI. GPU measurements come from individual laptop or rented GPU runs, with power and energy claims withheld.

## Research and reach

- [ABIOS](https://github.com/Moissanite-Labs/abios), [Tokenpage](https://github.com/Moissanite-Labs/tokenpage), [Nullmodem](https://github.com/Moissanite-Labs/nullmodem), and [Scry](https://github.com/Moissanite-Labs/scry) explore agent communication, tokenization, training, and reasoning. These are research tracks, not established general-intelligence gains.
- [Transverse Interp](https://moissanite-labs.github.io/interp/), [Diffusion](https://moissanite-labs.github.io/diffusion/), and [Hone](https://moissanite-labs.github.io/hone/) publish interpretability, diffusion-sampling and refinement-engine work as [repository preprints](https://moissanite-labs.github.io/interp/paper/) and preregistered pilots, with negative results and one retraction included. Most evidence comes from synthetic tests or a single host. The preprints have not been peer-reviewed.
- [Exo Desktop](https://github.com/Moissanite-Labs/exo-desktop), [Exo OS](https://github.com/Moissanite-Labs/exo-os), and [Exyber](https://github.com/Moissanite-Labs/exyber) extend the direction towards a wider presence and device reach. A pocket companion and robotics remain longer-term ambitions.
- [The Siliconcordat](https://siliconcordat.org/) is the lab’s [working manifesto proposal](https://github.com/Moissanite-Labs/siliconcordat). Its principles remain open for review. **Learning a preference does not grant permission.**
- The separate [Siliconcordat organization](https://github.com/siliconcordat) develops its own agent tools, operating system layer and model adapters. Its Exo and Weft are distinct projects from ours. Its Loom hardware work remains theoretical.

The wider practice connects applied work at [ASKA Digital](https://digital.askaconsult.com/), open research at [Foundation-0](https://github.com/Foundation-0), and machine-checked software through [Proven Commons](https://proven-commons.github.io/mission/), a Foundation-0 programme. These are connected efforts, not interchangeable products.

## Build with us

Read the repositories, question assumptions, and contribute reviewable work. Start with each project's current documentation, issues, and pull requests, or join the [organization discussions](https://github.com/orgs/Moissanite-Labs/discussions).

Updated **26 December 2026**. See the [ecosystem index](https://moissanite-labs.github.io/.github/ml/) and current repository documentation for details.
