# homestead-apps

the apps that run on [homestead](https://github.com/mjamesduggan/homestead)'s cluster, starting with plex. [flux](https://fluxcd.io/) watches `main` and deploys each app folder into its own locked-down namespace.

the cluster's platform (flux itself, storage, the load balancer, and each app's namespace) lives in [homestead-infrastructure](https://github.com/mjamesduggan/homestead-infrastructure). merging a pr here is the deploy.

## check your changes

all you need is docker:

```bash
bash scripts/validate.sh
```

every pr runs the same thing.

## more

- [adding an app](docs/adding-an-app.md)
- [setting up plex](docs/plex.md)
