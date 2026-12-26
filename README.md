# Launchpad state

The list of services that [Launchpad](https://github.com/tonyadhikary/launchpad) should be running. Argo CD reads the
`services` folder and makes the cluster match it: adding a file starts a service, and removing one stops it.

Each file names a service and its repository:

```yaml
name: demo-shop
repo: https://github.com/tonyadhikary/demo-shop.git
```
