# homestead-apps: repo instructions

the apps that run on homestead's cluster. each top-level app folder is a flux tenant: [homestead-infrastructure](https://github.com/mjamesduggan/homestead-infrastructure) gives it a namespace and deploys the folder into it, as a service account that can only touch that namespace. flux itself, storage and networking all live there, not here.

## how we work

- **this repo is public.** nothing secret in plain text, nothing specific to the box (addresses, ranges, csi region, volume handles). box-specific values come from the `flux-runtime-info` configmap in each app's namespace, picked up with `${placeholder}`s.
- **apps stay inside their namespace.** no `namespace` fields (flux sets it) and nothing cluster-wide: no namespaces, pvs, storage classes or crds. those go in homestead-infrastructure's `tenants/`.
- **sops secrets don't work here yet.** the age key only exists in `flux-system`, which apps can't reach.
- **tests never touch the real cluster.** they're static: `kustomize build` every path and validate the output with kubeconform. a new app gets its checks in the same pr.
- **run tools in containers.** never install flux, sops, age, kustomize or kubeconform on the host. the host just needs a docker engine. `scripts/validate.sh` runs kustomize and kubeconform from upstream's pinned images, here and in ci.
- **one owner per thing.** flux owns everything in this repo. homestead-infrastructure owns each app's namespace, access and volumes. never apply anything from here by hand with kubectl: change it in git and let flux reconcile.
- **data outlives the cluster.** apps keep their data on static pvs that homestead-infrastructure defines, and claim them by name with `volumeName`. never make anything that deletes storage.
- **industry-standard, boilerplate approaches only.** no workarounds or hacks. if something needs a workaround, stop and say so instead.
- **keep changes minimal** and easy to build on. don't add tools or layers nobody asked for.
- **pin every version.** flux by exact version, helm charts by exact version, images by tag + digest, github actions by commit sha. prefer the newest release that's at least two weeks old. bump a version and its digest together, using the one the project publishes.
- **check against upstream docs** (flux and flux operator docs, each chart's docs and values) before changing how something's deployed.
- **yaml files end in `.yml`**, so the whole repo matches. only use `.yaml` where a tool insists on that exact name (like `.sops.yaml`).
- **don't commit** unless asked.
- **never open a pull request** without explicit permission.
- **audit the docs before every pr.** three passes, in this order:
  - **stale info, across the whole repo:** readme, `docs/`, this file and comments. anything the pr made wrong (versions, file names, commands, what's done or broken) gets fixed, not just what the pr touched.
  - **conversation leaks, in the pr's own changes:** docs and comments describe the code, not how it got written. cut anything that leaked in from the work session: specific incidents, debugging stories, "we tried x", one-off values from a particular run, names. a comment only earns its place where the code is confusing or a workaround, and then it explains just that.
  - **wordiness, in the pr's own changes:** reread every line the pr adds to docs and comments, and simplify anything verbose or dense, per the writing style below. this goes last, so nothing about to be cut gets polished first.
- **changes reach `main` through squash-merged pull requests.**
- **version lives in `VERSION`**: plain [semver](https://semver.org/), no `v` prefix (tags will add it). every pr bumps it once, by semver's rules: major for incompatible changes, minor for backward-compatible functionality, patch for backward-compatible fixes. a pr that adds no functionality (tests, ci, docs) is a patch. a stack of prs that merges together bumps it once, in its bottom pr. while it's `0.x`, breaking changes bump minor instead (semver says anything goes before `1.0.0`). no release pipeline or tags yet.

## writing style (docs and comments)

this style is only for this repo's docs and comments. never use it anywhere else: commit messages, pull requests, issues and chat replies stay professional.

- **write for a human skimming, not a machine parsing.** say it once, say it plainly, then stop. if a section needs a second read, it's too long.
- **the readme is the front door.** what this is and the shortest path to using it, nothing more. anything detailed (adding an app, reference, troubleshooting, how to bump things) goes in `docs/*.md`, linked from the readme.
- **let the manifests do the talking.** clear names and simple structure beat explanatory comments. only comment the *why* the code can't show: a non-obvious requirement, an upstream quirk, a trap someone would fall into.
- super casual, like homestead's tagline: "enterprise grade infrastructure for the cozy side of life". lowercase, plain words, short sentences.
- commands, flags, paths, env vars and identifiers keep their real casing (`KUBECONFIG`, `--for=condition=Ready`).
- **no hard wraps.** one line per paragraph, bullet or comment. let the editor wrap.
- inline comments in code blocks go on their own line, not padded out after the command.
- leave text copied from upstream as-is (e.g. values lifted from a chart's own examples).

## gotchas

- **git bash on windows:** prefix docker commands with `MSYS_NO_PATHCONV=1` and use `$(pwd -W)` for volume paths.
