# catalog

Teams and apps of the `homelab-selfuryon` org, declared once. The catalog holds only the facts every
repository must agree on:

- which teams and apps exist, and who owns what;
- how critical an app is (`tier`) and where it is in its life (`lifecycle`);
- which environments an app has and where it runs.

From these facts the other repositories build what a team or an app gets by default: the GitHub
team, repositories and environments, OpenBao roles, namespaces and quotas, Argo CD objects,
`CODEOWNERS` lines. Whatever one team or app needs beyond that (a bigger quota, another GitHub
permission) is set in that system's repository; settings of one system never live here.

Decision and contract: `meta/decisions.md` (2026-11-26), `meta/delivery.md` ("Catalog"), card
`meta/catalog.md`.

## Layout

```
schema/schema.cue        #Team, #App, defaults
teams/<team>.cue         one file per team: the team (description; tenant: false for a team
                         without namespaces) and its apps (description, tier, lifecycle, environments)
catalog.cue              builds the catalog from teams/
views.cue                what each repository receives: only the fields it reads
ext_tool.cue             cue cmd generate -> out/catalog.json, out/<repository>.json (views)
scripts/                 check-layout.sh, test-schema.sh
```

## A new team

1. `teams/<team>.cue`:

   ```cue
   package teams

   <team>: team: description: "What the team does"
   ```

2. A `/teams/<team>.cue` line in `.github/CODEOWNERS` (`check-layout.sh` checks it): from then on the
   team owns its file. The team gets `push` here with the GitHub team (platform-terraform), so it
   opens its own PRs.

## A new app

An entry under `apps` in the team's file; everything but the description has a default:

```cue
package teams

<team>: {
	team: description: "What the team does"

	apps: "<app>": {
		description: "What the app does"
		tier:        "tier-3"                // tier-1 | tier-2 | tier-3
		envs: ["preview", "staging", "prod"] // previews only with "preview"
	}
}
```

Its quotas, GitHub permission and the like are not set here: a team that needs more than the default
gets it in the repository of that system (`platform-components` `teams/<team>.cue`,
`platform-terraform` `github/locals.tf`).

## Commands

```sh
devenv shell -- cue cmd generate     # out/catalog.json + out/<repository>.json (git-ignored)
devenv shell -- cue export -e 'views.gitops'   # one view
devenv test                          # treefmt, cue vet, generate, layout, schema tests, shellcheck
```

## After merge

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homelab-selfuryon/meta/main/diagrams/onboarding-dark.png">
  <img alt="A PR to catalog adds the app; catalog sync opens a PR in each consumer; they merge in order: platform-terraform (tofu apply: repository, environments, OpenBao roles), platform-components (namespaces, quotas), gitops (version files, CODEOWNERS); then the team's first PR renames the template and the first tag starts the normal release flow." src="https://raw.githubusercontent.com/homelab-selfuryon/meta/main/diagrams/onboarding-light.png">
</picture>

CI on `main` (`.github/workflows/ci.yaml`, job `sync`) sends each repository that reads the catalog
its view:

- a view (`views.cue`) holds only the fields that repository reads, at the same paths as in
  `out/catalog.json`;
- one PR per repository, from the branch `catalog/sync`; CI does not wait for any of them;
- a change outside a repository's view opens no PR there: a new app's tier goes to
  `platform-terraform` only.

Merge them in this order:

| Repository            | File                 | Merge                                                                |
| --------------------- | -------------------- | -------------------------------------------------------------------- |
| `platform-terraform`  | `catalog.json`       | first, then `tofu apply` in `github/` and `openbao/`                 |
| `platform-components` | `teams/catalog.json` | after the apply                                                      |
| `gitops`              | `catalog.json`       | after the apply; also `{}` version files and CODEOWNERS (its `sync`) |
| `.github`             | `catalog.json`       | any time; also `tiers.json`, the platform-kit release waves by tier  |

The token comes from octo-sts (identity `catalog-sync`, policy in each repository's
`.github/chainguard/`). A newer catalog updates the open PR; a manual run of the workflow on `main`
resends the file.
