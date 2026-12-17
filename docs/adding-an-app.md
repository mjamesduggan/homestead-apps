# adding an app

each app is a flux tenant, so it takes two prs: one in homestead-infrastructure to give it a place, then one here for the app itself. [plex/](../plex/) is the example to copy.

1. **in homestead-infrastructure:** add the app as a tenant, plus any volumes it needs. see its [tenants doc](https://github.com/mjamesduggan/homestead-infrastructure/blob/main/docs/tenants.md). merge that first.
2. **here:** make `<name>/`, named the same as the tenant, with:
   - `release.yml`: where the chart comes from, and a `HelmRelease` with its exact version. pin any image you set by tag + digest.
   - `storage.yml`, if it keeps data: a claim for each of its volumes, with `volumeName` set.
   - `kustomization.yml`, listing the files above
3. run `bash scripts/validate.sh`.
4. open a pr. flux deploys it once it's merged.

leave out `namespace` fields: flux puts everything in the app's namespace. need something cluster-wide? it goes in homestead-infrastructure.

to reach it from the lan, give its service `type: LoadBalancer`. metallb picks the address.
