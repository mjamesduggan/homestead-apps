# setting up plex

## before the first deploy

plex's config lives on a proxmox disk that outlives the cluster. homestead makes it once, empty, before flux starts:

- **name:** `vm-9999-plex-config`
- **storage:** `local-lvm`
- **size:** 20 GiB, same as in [its volume](https://github.com/mjamesduggan/homestead-infrastructure/blob/main/tenants/plex/storage.yml)

## claiming the server

only needed once. the claim is saved on the config disk, so it survives rebuilds.

1. plex only lets you claim it from localhost, so forward the port:

   ```bash
   kubectl -n plex port-forward svc/plex 32400:32400
   ```

2. open <http://localhost:32400/web> and sign in.
3. add your libraries. media is under `/data`.
4. find plex's address:

   ```bash
   kubectl -n plex get svc plex
   ```

5. in settings > network > custom server access urls, add `http://<that address>:32400`. without it, plex apps on your lan can't find the server directly.
