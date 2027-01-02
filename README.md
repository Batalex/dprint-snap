# dprint snap

[![dprint](https://snapcraft.io/dprint/badge.svg)](https://snapcraft.io/dprint)

This is an unofficial snap package for dprint (https://dprint.dev).

## Install

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/dprint)

```shell
sudo snap install dprint
```

([Don't have snapd installed?](https://snapcraft.io/docs/core/install))

## Confinement

This snap is **strictly** [confined](https://snapcraft.io/docs/explanation/security/snap-confinement/#explanation-security-snap-confinement).
As such, it runs in a sandbox and differs a bit from the upstream binary:

- The majority of the [plugins](https://dprint.dev/plugins/) work in the sandbox as expected, but process plugins do not.
- The global configuration and plugin cache are located in the snap user data directory (`~/snap/dprint/current/`).
- The files to be formatted should be under the user's home directory in non-hidden locations.

Some of those limitations can be avoided by calling the bin from the host with `/snap/dprint/current/dprint`, or by piping the file with the `stdin` flag as follows: `cat ~/.config/helix/languages.toml | dprint fmt --stdin toml`
Should there be a regular need for using those workarounds, we could proceed with some changes on the snap (such as adding the `removable-media` plug to grant access to `/mnt`, for instance).
You are welcome to open an issue to discuss this.

## How to contribute

### Reporting issues

Please [open an issue](https://github.com/batalex/dprint-snap/issues/new) if you find a bug, have a feature request, or if the snap is out of date.

### Updating the snap

Snap versions are automatically kept in sync with upstream releases within a week.
If you want to manually update the snap, you can [open a pull request](https://github.com/batalex/dprint-snap/compare) against the `main` branch.

When your pull request is merged, the snap will be automatically built and published to the [edge channel](https://snapcraft.io/dprint) in the Snap Store.
After a period of testing, a maintainer will promote the snap to the stable channel.

### Testing

If you want to help test new releases of the snap, you can subscribe to the [edge channel](https://snapcraft.io/dprint) and [leave a comment](https://github.com/batalex/dprint-snap/issues) with your testing results.

```shell
sudo snap install dprint --channel latest/edge
```

## License

The scripts and documentation in this project are released under the [MIT License](LICENSE).
dprint is licensed under the MIT License, included in the artifact.
