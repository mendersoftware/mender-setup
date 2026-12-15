---
## 1.0.5 - 2026-12-15


### Dependency updates

- *(deps)* Update module github.com/urfave/cli/v2 to v3 ([b07de96](https://github.com/mendersoftware/mender-setup/commit/b07de969fbebc516f1c2214ecfa72da0b352146a)) by @danielskinstad
- *(deps)* Update golang-dependencies ([0e441ad](https://github.com/mendersoftware/mender-setup/commit/0e441ad1507fb21b8012311e834b3968934c74a0)) by @renovate-ring-mendersoftware[bot]

  - github.com/sirupsen/logrus v1.9.4 -> v1.10.2
  - github.com/urfave/cli/v3 v3.13.0 -> v3.14.0
  - golang.org/x/term v0.45.0 -> v0.46.0

- *(deps)* Update module golang.org/x/term to v0.47.0 ([cf0ef0b](https://github.com/mendersoftware/mender-setup/commit/cf0ef0b791b24b47d5102b176d960abc91722845)) by @renovate-ring-mendersoftware[bot]

  - golang.org/x/term v0.46.0 -> v0.47.0

- *(deps)* Update module golang.org/x/term to v0.48.0 ([224d358](https://github.com/mendersoftware/mender-setup/commit/224d3585bbf3fc7d39d77f19c89cfb6a0f728703)) by @renovate-ring-mendersoftware[bot]

  - golang.org/x/term v0.47.0 -> v0.48.0

- *(deps)* Update module golang.org/x/term to v0.49.0 ([66701a1](https://github.com/mendersoftware/mender-setup/commit/66701a10b4a59dc4bec19fe3f122f1564bc3960b)) by @renovate-ring-mendersoftware[bot]

  - golang.org/x/term v0.48.0 -> v0.49.0


## 1.0.4 - 2026-09-01


### Bug fixes

- *(deps)* Update module golang.org/x/term to v0.45.0 ([1d505c5](https://github.com/mendersoftware/mender-setup/commit/1d505c5e6c05b2ec0c666765c7be3b7ad4e54b6f)) by @mender-test-bot
- *(deps)* Update module github.com/urfave/cli/v2 to v3 ([1bec9ee](https://github.com/mendersoftware/mender-setup/commit/1bec9ee6629dacf39be807dfb2c5f2f103183b56)) by @mender-test-bot
- Update the demo server certificate path to the new mender-auth
location, keeping a fallback to the old path for already released
mender-auth versions. ([MEN-9949](https://northerntech.atlassian.net/browse/MEN-9949)) ([eb39151](https://github.com/mendersoftware/mender-setup/commit/eb391515bec5ea461641f95c18dbc0a8ae988893)) by @danielskinstad

---
### All tickets resolved in this release

| Ticket |
|---|
| [MEN-9949](https://northerntech.atlassian.net/browse/MEN-9949) |


## 1.0.3 - 2026-01-08


### Bug fixes


- Allow certain values to start with `-`
([MEN-9203](https://northerntech.atlassian.net/browse/MEN-9203)) ([b1cb5d6](https://github.com/mendersoftware/mender-setup/commit/b1cb5d6bd12b1662358a15497ead59ac3ef7b7d7))  by @danielskinstad





  Fixed an issue where a tenant token or a password starting with
  `-` would fail with a `--<flag> requires a non-empty value` error.






## 1.0.2 - 2025-12-19


### Bug fixes


- Allow empty string for `--server-cert`
([MEN-9178](https://northerntech.atlassian.net/browse/MEN-9178)) ([d98e10d](https://github.com/mendersoftware/mender-setup/commit/d98e10d9b1f37172854265c2f647ced52458c6bf))  by @lluiscampos






  Amends 24a5f0deee8c1f6e2794b6c1436e3a71aab8e74e
  
  This flag is optional. An empty value indicates no custom certificate,
  which is the typical use case for servers that use well known CA for
  certificate signing (like hosted Mender ;)






## 1.0.1 - 2025-12-18


### Bug fixes


- Do not crash when configuration flags miss a value
 ([24a5f0d](https://github.com/mendersoftware/mender-setup/commit/24a5f0deee8c1f6e2794b6c1436e3a71aab8e74e))  by @pasinskim




  Validate configuration flags and return user friendly error message that
  the configuration parameter is missing. Do not print the whole trace but
  simple message instead.





## mender-setup 1.0.0

_Released 01.15.2024_

### Changelogs

#### mender-setup (1.0.0)

* First release of mender-setup
