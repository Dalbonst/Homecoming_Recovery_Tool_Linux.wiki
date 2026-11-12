# ⚙️ Homecoming Recovery Tool

### Restore the machine. Return to the world.

**Homecoming Recovery Tool (HRT)** is an independent open-source project focused on diagnosing, repairing, and restoring *City of Heroes: Homecoming* installations on Linux.

The project aims to make recovering a broken installation easier, safer, and less dependent on manual troubleshooting.

Whether the problem lies in the launcher, bootstrap updater, game files, Wine environment, or PortProton configuration, HRT is being developed to help identify the issue and guide or perform the recovery process.

> Even a machine spirit can be restored.

---

## ⚔️ Project status

<escape>🚧</escape> **Early development — not ready for general use.**

This repository is currently being developed. Features described below represent project goals and may not yet be implemented.

There are no stable releases at this time.

## 🎯 Project goals

HRT is being designed around several core components:

| Component | Purpose |
|---|---|
| Installation Detection | Locate Homecoming installations and their environments |
| Launcher Recovery | Diagnose and restore launcher components |
| Manifest Manager | Retrieve and interpret official game manifests |
| Game Data Recovery | Detect and restore missing or corrupted game files |
| Integrity Verification | Verify file sizes and checksums |
| Wine Diagnostics | Identify common Wine-related issues |
| PortProton Integration | Diagnose PortProton launch environments |
| Backup Manager | Preserve configuration before applying repairs |

Only features that have actually been implemented and tested will be advertised as supported.

## 🖥️ Platform support

The initial development target is:

- Arch Linux
- Arch-based Linux distributions
- PortProton
- Python 3

Additional Wine frontends and Linux distributions may be considered later.

| Platform / Environment | Status |
|---|---|
| Arch Linux | Primary development target |
| Arch-based distributions | Planned testing |
| PortProton | Primary integration target |
| Standalone Wine | Under consideration |
| Lutris | Future possibility |
| Bottles | Future possibility |

## 🛠️ Planned recovery workflow

The intended recovery process:

1. **Detection** — locate the game installation, launcher, and Wine prefix.
2. **Audit** — inspect files, versions, manifests, and the runtime environment.
3. **Diagnosis** — identify missing files, corrupted components, and launch problems.
4. **Recovery** — retrieve and restore verified components from official sources.
5. **Verification** — check the integrity of the installation after recovery.

The exact workflow will depend on the recovery scenario and the capabilities implemented in each release.

## 🔐 Safety principles

HRT is intended to be a recovery utility, not another source of installation problems.

The project follows these design principles:

- No root privileges by default.
- No silent deletion of user data.
- No unverified executable downloads.
- No replacement of files before integrity checks.
- Backups before configuration changes.
- Explicit confirmation for potentially destructive operations.
- Official Homecoming sources wherever technically possible.
- Clear logs describing every recovery operation.

## 🚀 Getting started

The project is under development. Installation and usage instructions will be published when a testable version becomes available.

Clone the repository:

```bash
git clone https://github.com/Dalbonst/Homecoming_Recovery_Tool_Linux.git
cd Homecoming_Recovery_Tool_Linux
```

There is currently no stable executable release.

## 🧪 Development

Contributions, testing, and technical feedback are welcome as the project matures.

Potential areas for contribution:

- Linux compatibility testing
- Wine and PortProton troubleshooting
- Manifest format research
- Recovery and verification algorithms
- Documentation and translations

Please do not submit private Wine prefixes, authentication tokens, or unredacted personal logs in public issues.

## ⚠️ Disclaimer

Homecoming Recovery Tool is an independent community project.

It is not affiliated with, endorsed by, or officially supported by the City of Heroes: Homecoming team.

City of Heroes and Homecoming names and related trademarks belong to their respective owners.

This project does not distribute the game itself. Users must obtain the game through the appropriate official channels.

## 📜 License

License information will be added when the project license is finalized.

---

### Restore the machine. Return to the world.

**Repository:** [Dalbonst/Homecoming_Recovery_Tool_Linux](https://github.com/Dalbonst/Homecoming_Recovery_Tool_Linux)