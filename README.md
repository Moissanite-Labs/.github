# Moissanite Labs website

The organization website lives at **https://moissanite-labs.github.io/.github/**.
The GitHub organization profile remains in `profile/README.md`.

The ecosystem index is `docs/ml/index.html` at [/.github/ml/](https://moissanite-labs.github.io/.github/ml/).
The [Siliconcordat proposal](https://siliconcordat.org/) and its [lab index](https://siliconcordat.org/ml/)
use the independent [Cut sources](https://github.com/Moissanite-Labs/weft-loom/tree/main/siliconcordat-cut).
Cut pins its Weft mirror separately. It links to this site’s Pages URLs and does not copy these files.

## Develop

The site is static HTML, CSS, and image assets in `docs/`. No package install or build is required.

```sh
python3 scripts/check_site.py
python3 -m http.server 8000 --directory docs --bind 127.0.0.1
```

Open `http://127.0.0.1:8000`. Keep local asset paths relative so the site also works at GitHub Pages' `/.github/` project path. Core content and navigation are available without JavaScript.

## Publish

The `Website` workflow checks pull requests and publishes only `docs/` from `main` through GitHub Pages. Repository Pages settings use **GitHub Actions**. Deployment credentials come from the workflow's scoped GitHub token; the website contains no keys or access gate.

To roll back, revert the website change through a reviewed pull request. The next successful workflow deploys the reverted tree.

## Content and design

The site follows Exo's warm black, champagne gold (`--gold-flat`), and steel-blue palette, with an original Moissanite Labs crystal motif. Its diagrams illustrate the collaboration metaphor; they are not scientific crystal models.

Siliconcordat mission text and the six principles are carried on the public page in `docs/index.html` from the [public working proposal](https://github.com/Moissanite-Labs/siliconcordat) with the public-site banner wording. Preserve the six principles and distinguish the proposal from the separate Siliconcordat organization. Check repository visibility before linking.

The protected Exo site and pitch deck are references, not assets to republish. Do not add access tokens or confidential material to this repository.

### November 2026 ecosystem refresh

The site and organization profile distinguish early implementation (Exo), protocol work
(Ethos), design proposals (Exofab), a working local reference (Synbios), an
experimental reference (Synmerit), and the live Weft public site. The map and journey
express intended relationships, not a shipped integrated platform. Keep these
limitations next to capability claims.

ASKA Digital, Foundation-0, and Proven Commons appear as connected efforts, not M Labs
products. Use [Weft’s canonical site](https://siliconcordat.org/weft/) for the program and link to public records for specific findings.

A merge to `main` publishes the site automatically. Keep the refresh in a PR until
production publication is explicitly authorized.

### December 2026 Stack catalog

`docs/stack/index.html` catalogues the new open-LLM research track published at
`Moissanite-Labs/stack`: eight layers, thirteen public repositories, flagship
model releases, the pinned manifest and reproduction CLI, and a short statement
of verification boundaries. It is linked from the main site navigation, the
ecosystem map rail, the main and `/ml/` ecosystem pages, and the research pages,
and summarised in `profile/README.md`.

Preserve each project's limits. CI checks CPU behavior and recorded results.
GPU measurements come from individual laptop or rented GPU runs. Laptop
throughput carries `UNCONTROLLED_LAPTOP_NOT_CLAIMED`. Power and energy-efficiency
figures remain withheld. Keep the scope of each proof and missed targets near
the result.

### 26 December 2026 refresh

- Follow current repository and Hugging Face destinations. The manifest still
  uses earlier names and pins the archived Tok and Qwen repositories. Their
  current source lives in Stack and Vertical, respectively.
- Distinguish published model weights from the review status of the associated
  studies. Use model cards for release details and check the linked pull requests
  before refreshing the snapshot.
- The research hub links to the Razi cells records in Weft Loom and reports
  the scope and limitations of Interp, Diffusion, Hone and Weft experiments.
- `w3ft.org` redirects to `siliconcordat.com/weft/`, which declares
  `https://siliconcordat.org/weft/` as canonical. Neither host is a replacement
  for the lab’s Pages base path.
