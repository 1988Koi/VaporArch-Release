# VaporArch-Repo

Custom pacman repository for [VaporArch](https://github.com/1988Koi/VaporArch) — hosts packages not available in the official Arch Linux repositories, built and published automatically via GitHub Actions.

Hosted on GitHub Pages: `https://1988koi.github.io/VaporArch-Repo`

## Packages

| Package | Description |
|---|---|
| `terraform-bin` | HashiCorp Terraform, packaged from the official binary release |
| `k9s-bin` | Terminal UI for managing Kubernetes clusters, packaged from the official binary release |
| `calamares` | Distribution-independent installer framework |

## Using this repo

Add the following to `/etc/pacman.conf`:

```ini
[vaporarch]
SigLevel = Optional TrustAll
Server = https://1988koi.github.io/VaporArch-Repo
```

Then:

```bash
sudo pacman -Sy
sudo pacman -S terraform-bin k9s-bin calamares
```

## How it works

- `pkgbuilds/` contains the PKGBUILD source for each package
- A GitHub Actions workflow (`.github/workflows/build-repo.yml`) runs on every push that touches `pkgbuilds/`:
  1. Builds each package inside a clean Arch Linux container
  2. Collects the resulting packages
  3. Regenerates the repo database with `repo-add`
  4. Commits the updated packages and database back to this repo, which GitHub Pages serves automatically

No manual build or publish step is required — updating a PKGBUILD and pushing is enough to ship a new package version.

## Adding a new package

1. Create `pkgbuilds/<name>/PKGBUILD`
2. Add a build step for it in `.github/workflows/build-repo.yml`
3. Push — CI handles the rest


Thank you very much for reading, obrigado, merci beaucoup, спасиба!