# Xyo Forge bundle branch index

The `main` branch intentionally contains no runtime ZIPs. Each Forge archive
lives on the branch matching its Minecraft version, `forge-<minecraft-version>`.
The launcher selects the branch and exact immutable archive from its pinned
catalog, then verifies the archive and receipts before use.

| Minecraft | Branch |
| --- | --- |
| 1.5.2 | `forge-1.5.2` |
| 1.6.1 | `forge-1.6.1` |
| 1.6.2 | `forge-1.6.2` |
| 1.6.4 | `forge-1.6.4` |
| 1.7.2 | `forge-1.7.2` |
| 1.7.10 | `forge-1.7.10` |
| 1.8.8 | `forge-1.8.8` |
| 1.8.9 | `forge-1.8.9` |
| 1.9.4 | `forge-1.9.4` |
| 1.10.2 | `forge-1.10.2` |
| 1.11 | `forge-1.11` |
| 1.11.2 | `forge-1.11.2` |
| 1.12 | `forge-1.12` |
| 1.12.1 | `forge-1.12.1` |

The remaining supported Minecraft versions follow the same one-version,
one-branch layout. See the branch list in GitHub for the complete catalog.
