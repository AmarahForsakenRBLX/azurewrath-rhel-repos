# Azurewrath RHEL Repositories

An independent, **ELRepo-inspired** collection of packages and repository metadata for Enterprise Linux (EL) systems. Packages are built and maintained using a private Koji build system (Azurewrath Build System). The project aims to make useful additional software available to EL users, including packages ported or adapted from Gentoo and packages distributed through a binary package host (binhost), along with other community-maintained software.

> **Project status:** This repository is in its early stages. Package availability, supported EL versions, architectures, and repository endpoints may change. Check the repository contents and release notes before using it; no particular package or platform compatibility is implied unless explicitly documented.

## Important notices

- **Unofficial / Independent:** Azurewrath RHEL Repositories is an independent personal project by Azurewrath. It is not affiliated with, endorsed by, or supported by Red Hat, ELRepo, Gentoo, Forsaken Dev Team, Roblox Corporation, or the maintainers of any upstream projects unless stated otherwise.
- **Build system:** Packages are built on the project's own Koji instance (Azurewrath Build System). The build system is used for compiling, signing (when available), and generating repository metadata. It is not a public service and is not related to any official Koji or CentOS CBS infrastructure.
- **Maintainer note:** This project is maintained by an independent individual. It is not an official organization, team, company, or movement, and it does not represent or speak for Forsaken Dev Team, Roblox, or any other community or company.
- **Use at your own risk:** Third-party packages can replace system files, introduce dependency conflicts, or affect system stability. Review package sources and repository configuration, keep backups, and test on a non-production system first.
- **Package origins:** Gentoo-derived packages may have been ported or adapted for Enterprise Linux; they are not necessarily identical to Gentoo packages and are not endorsed by Gentoo. A binhost is a way to distribute prebuilt packages, not a guarantee of compatibility or security.
- **Trademarks:** All trademarks, brand names, and game titles mentioned here belong to their respective owners. Mention of a name does not imply affiliation or endorsement.

## Adding the repository with DNF

Repository endpoints and signing-key details have not yet been published here. **Do not copy the example below as-is.** Once the project publishes its actual BaseURL and signing key, replace the placeholders with those values before enabling the repository.

Create a repository configuration file:

```bash
sudo tee /etc/yum.repos.d/azurewrath.repo > /dev/null <<'EOF'
[azurewrath]
name=Azurewrath EL Packages
baseurl=https://amarahforsakenrblx.github.io/azurewrath-rhel-repos/x86_64
enabled=1
gpgcheck=0
EOF
