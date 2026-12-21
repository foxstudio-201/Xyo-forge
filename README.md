# Xyo Forge bundle branches

## Minecraft 1.7.2

Verified Forge builds in this branch:

| Forge build | Bundle | SHA-256 |
| --- | --- | --- |
| 1.7.2-10.12.2.1161-mc172 | `bundles/1.7.2/forge-1.7.2-10.12.2.1161-mc172-legacy-v1.zip` | existing immutable bundle |
| 1.7.2-10.12.2.1161-mc172 | `bundles/1.7.2/forge-1.7.2-10.12.2.1161-mc172-legacy-v2.zip` | `9ee27b957ab1011def2e848526300c7d600c59a515533cec52e87e3dce0c2f4b` |
| 1.7.2-10.12.2.1161-mc172 | `bundles/1.7.2/forge-1.7.2-10.12.2.1161-mc172-legacy-v3.zip` | `05105f7b0019ba2b88ad606d2e3151d74c1b541c08b5cd19927f916c5adf8e19` |
| 1.7.2-10.12.2.1161-mc172 | `bundles/1.7.2/forge-1.7.2-10.12.2.1161-mc172-legacy-v4.zip` | `6ffef9faad13412ec338494d20428bfcd3c04b59a39f871cc450a0b8383d3ff6` |
| 1.7.2-10.12.2.1161-mc172 | `bundles/1.7.2/forge-1.7.2-10.12.2.1161-mc172-legacy-v5.zip` | `f7487a0a63b6af26dce9fecbc1f3bded5a697c5c21b5625eefbccbe9ea7eee08` |
| 1.7.2-10.12.2.1161-mc172 | `bundles/1.7.2/forge-1.7.2-10.12.2.1161-mc172-legacy-v6.zip` | `ca057abc8afeeb3d38297cf289b11c7ad5f02d38339aa871644ca2d9727ef5e4` |

The v2 bundle adds the official Forge LegacyJavaFixer 1.0 tweak required by
this historical build on Java 8u20 and newer. All archives remain immutable;
the v3 archive additionally normalizes its JSON files to UTF-8 without a BOM.

The `main` branch contains only the branch index. Runtime bundles are split by Minecraft version so the launcher can fetch the exact Forge build from its dedicated branch.

| Minecraft | Branch | Bundles |
| --- | --- | ---: |
| 1.14.4 | `forge-1.14.4` | 1 |
| 1.15 | `forge-1.15` | 1 |
| 1.15.1 | `forge-1.15.1` | 1 |
| 1.15.2 | `forge-1.15.2` | 1 |
| 1.16.1 | `forge-1.16.1` | 1 |
| 1.16.2 | `forge-1.16.2` | 1 |
| 1.16.3 | `forge-1.16.3` | 1 |
| 1.16.4 | `forge-1.16.4` | 1 |
| 1.16.5 | `forge-1.16.5` | 2 |
| 1.17.1 | `forge-1.17.1` | 1 |
| 1.18 | `forge-1.18` | 1 |
| 1.18.1 | `forge-1.18.1` | 1 |
| 1.18.2 | `forge-1.18.2` | 1 |
| 1.19 | `forge-1.19` | 1 |
| 1.19.1 | `forge-1.19.1` | 1 |
| 1.19.2 | `forge-1.19.2` | 2 |
| 1.19.3 | `forge-1.19.3` | 1 |
| 1.19.4 | `forge-1.19.4` | 1 |
| 1.20 | `forge-1.20` | 1 |
| 1.20.1 | `forge-1.20.1` | 2 |
| 1.20.2 | `forge-1.20.2` | 1 |
| 1.20.3 | `forge-1.20.3` | 1 |
| 1.20.4 | `forge-1.20.4` | 1 |
| 1.20.6 | `forge-1.20.6` | 1 |
| 1.21 | `forge-1.21` | 1 |
| 1.21.1 | `forge-1.21.1` | 1 |
| 1.21.10 | `forge-1.21.10` | 1 |
| 1.21.11 | `forge-1.21.11` | 1 |
| 1.21.3 | `forge-1.21.3` | 1 |
| 1.21.4 | `forge-1.21.4` | 1 |
| 1.21.5 | `forge-1.21.5` | 1 |
| 1.21.6 | `forge-1.21.6` | 1 |
| 1.21.7 | `forge-1.21.7` | 1 |
| 1.21.8 | `forge-1.21.8` | 1 |
| 1.21.9 | `forge-1.21.9` | 1 |
| 26.1 | `forge-26.1` | 1 |
| 26.1.1 | `forge-26.1.1` | 1 |
| 26.1.2 | `forge-26.1.2` | 1 |
| 26.2 | `forge-26.2` | 1 |
| 26.3 | `forge-26.3` | 1 |
| 26.4 | `forge-26.4` | 1 |
| 26.4.1 | `forge-26.4.1` | 1 |
