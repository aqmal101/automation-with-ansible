# Ansible Release Cycle

## Ansible community package release cycle
The Ansible community team typically releases two major versions of the community package per year, on a flexible release cycle that trails the release of ansible-core. This cycle can be extended to allow for larger changes to be properly implemented and tested before a new release is made available. Between major versions, they are release a new minor version of the Ansible community package every three weeks. Minor releases include new backwards-compatible features, modules and plugins, as well as bug fixes.

Starting with version 2.10, the Ansible community team guarantees maintenance for only one major community package release at a time. For example, when Ansible 4.0.0 gets released, they will stop making new 3.x releases. Community members may maintain older versions if desired.

Each major release of the Ansible community package accepts the latest released version of each included Collection and the latest released version of ansible-core. Major releases of the Ansible community package can contain breaking changes in the modules and other plugins within the included Collections and in core features.

### Ansible community changelogs
This table contains the changelogs for each major Ansible release.

| **Ansible Community Package Release** | **Status** | **Core Version Dependency** |
|---|---|---|
| 16.0.0 | In development (unreleased) | 2.23 |
| [15.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/15/CHANGELOG-v15.md) | Current - Latest | 2.22 |
| [14.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/14/CHANGELOG-v14.md) | EOL in Dec 2026 | 2.21 |
| [13.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/13/CHANGELOG-v13.md) | Unmaintained (end of life) | 2.20 |
| [12.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/12/CHANGELOG-v12.md) | Unmaintained (end of life) | 2.19 |
| [11.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/11/CHANGELOG-v11.md) | Unmaintained (end of life) | 2.18 |
| [10.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/10/CHANGELOG-v10.md) | Unmaintained (end of life) | 2.17 |
| [9.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/9/CHANGELOG-v9.rst) | Unmaintained (end of life) | 2.16 |
| [8.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/8/CHANGELOG-v8.rst) | Unmaintained (end of life) | 2.15 |
| [7.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/7/CHANGELOG-v7.rst) | Unmaintained (end of life) | 2.14 |
| [6.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/6/CHANGELOG-v6.rst) | Unmaintained (end of life) | 2.13 |
| [5.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/5/CHANGELOG-v5.rst) | Unmaintained (end of life) | 2.12 |
| [4.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/4/CHANGELOG-v4.rst) | Unmaintained (end of life) | 2.11 |
| [3.x Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/3/CHANGELOG-v3.rst) | Unmaintained (end of life) | 2.10 |
| [2.10 Changelogs](https://github.com/ansible-community/ansible-build-data/blob/main/2.10/CHANGELOG-v2.10.rst) | Unmaintained (end of life) | 2.10 |

## ansible-core release cycle
ansible-core is developed and released on a flexible release cycle. The Ansible community teams can extend this cycle to implement and test larger changes before a new release is available.

ansible-core has a graduated maintenance structure that extends to three major releases.

### ansible-core changelogs
This table contains the changelogs for each major ansible-core release.

| **Version** | **General Availability (GA)** | **Critical Bugfix** | **Security Fixes** | **End of Life (EOL)** | **Control Node Python** | **Target Python (Linux/Unix)** | **Target Python (Windows)** | **PowerShell** |
|---|---|---|---|---|---|---|---|---|
| [2.22](https://github.com/ansible/ansible/blob/stable-2.22/changelogs/CHANGELOG-v2.22.rst) | Nov 2026 | May 2027 | Nov 2027 | May 2028 | Python 3.13 - 3.15 | Python 3.9 - 3.15 | - | 5.1 - 7 |
| [2.21](https://github.com/ansible/ansible/blob/stable-2.21/changelogs/CHANGELOG-v2.21.rst) | May 2026 | Nov 2026 | May 2027 | Nov 2027 | Python 3.12 - 3.14 | Python 3.9 - 3.14 | - | 5.1 - 7 |
| [2.20](https://github.com/ansible/ansible/blob/stable-2.20/changelogs/CHANGELOG-v2.20.rst) | 03 Nov 2025 | 18 May 2026 | 02 Nov 2026 | May 2027 | Python 3.12 - 3.14 | Python 3.9 - 3.14 | - | 5.1 |
| [2.19](https://github.com/ansible/ansible/blob/stable-2.19/changelogs/CHANGELOG-v2.19.rst) | 21 July 2025 | 03 Nov 2025 | 18 May 2026 | Nov 2026 | Python 3.11 - 3.13 | Python 3.8 - 3.13 | - | 5.1 |
| [2.18](https://github.com/ansible/ansible/blob/stable-2.18/changelogs/CHANGELOG-v2.18.rst) | 04 Nov 2024 | 19 May 2025 | 03 Nov 2025 | May 2026 | Python 3.11 - 3.13 | Python 3.8 - 3.13 | - | 5.1 |
| [2.17](https://github.com/ansible/ansible/blob/stable-2.17/changelogs/CHANGELOG-v2.17.rst) | 20 May 2024 | 04 Nov 2024 | 19 May 2025 | Nov 2025 | Python 3.10 - 3.12 | Python 3.7 - 3.12 | Python 2.7 | 5.1 |
| [2.16](https://github.com/ansible/ansible/blob/stable-2.16/changelogs/CHANGELOG-v2.16.rst) | 06 Nov 2023 | 20 May 2024 | Nov 2024 | July 2025 | Python 3.10 - 3.12 | Python 3.6 - 3.12 | Python 2.7 | 5.1 |
| [2.15](https://github.com/ansible/ansible/blob/stable-2.15/changelogs/CHANGELOG-v2.15.rst) | 22 May 2023 | 06 Nov 2023 | 20 May 2024 | Nov 2024 | Python 3.9 - 3.11 | Python 3.5 - 3.11 | Python 2.7 | 3 - 5.1 |
| [2.14](https://github.com/ansible/ansible/blob/stable-2.14/changelogs/CHANGELOG-v2.14.rst) | 07 Nov 2022 | 22 May 2023 | 06 Nov 2023 | 20 May 2024 | Python 3.9 - 3.11 | Python 3.5 - 3.11 | Python 2.7 | 3 - 5.1 |
| [2.13](https://github.com/ansible/ansible/blob/stable-2.13/changelogs/CHANGELOG-v2.13.rst) | 23 May 2022 | 07 Nov 2022 | 22 May 2023 | 06 Nov 2023 | Python 3.8 - 3.10 | Python 3.5 - 3.10 | Python 2.7 | 3 - 5.1 |
| [2.12](https://github.com/ansible/ansible/blob/stable-2.12/changelogs/CHANGELOG-v2.12.rst) | 08 Nov 2021 | 23 May 2022 | 07 Nov 2022 | 22 May 2023 | Python 3.8 - 3.10 | Python 3.5 - 3.10 | Python 2.6 - 2.7 | 3 - 5.1 |
| [2.11](https://github.com/ansible/ansible/blob/stable-2.11/changelogs/CHANGELOG-v2.11.rst) | 26 Apr 2021 | 08 Nov 2021 | 23 May 2022 | 07 Nov 2022 | Python 2.7 | Python 3.5 - 3.9 | Python 2.6 - 2.7 | 3 - 5.1 |
| [2.10](https://github.com/ansible/ansible/blob/stable-2.10/changelogs/CHANGELOG-v2.10.rst) | 13 Aug 2020 | 26 Apr 2021 | 08 Nov 2021 | 23 May 2022 | Python 2.7 | Python 3.5 - 3.9 | Python 2.6 - 2.7 | 3 - 5.1 |
| [2.9](https://github.com/ansible/ansible/blob/stable-2.9/changelogs/CHANGELOG-v2.9.rst) | 31 Oct 2019 | 13 Aug 2020 | 26 Apr 2021 | 23 May 2022 | Python 2.7 | Python 3.5 - 3.8 | Python 2.6 - 2.7 | 3 - 5.1 |

### Source
[Ansible Releases and Maintenance, Ansible Community Documentation, 2026](https://cyberpanel.net/blog/ansible-vs-ansible-core)
