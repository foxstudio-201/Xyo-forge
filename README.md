# Forge bundles for Minecraft 1.7.2

This branch contains the verified offline Forge bundle for Minecraft 1.7.2.
The launcher selects the exact Forge build and verifies the archive, profile,
installer and client receipts before launch. Failed experimental archives were
removed from this branch; the immutable verified archive is:

| Forge build | Archive | SHA-256 |
| --- | --- | --- |
| 1.7.2-10.12.2.1161-mc172 | `bundles/1.7.2/forge-1.7.2-10.12.2.1161-mc172-legacy-v6.zip` | `ca057abc8afeeb3d38297cf289b11c7ad5f02d38339aa871644ca2d9727ef5e4` |

The archive includes the official Forge LegacyJavaFixer 1.0 compatibility
helper for the Java 8 FML sorter issue. It is copied into the isolated instance
mods directory only for this Forge profile.
