---
description: "Mach-O image layout, the custom executable section, and virtualized initializer entries."
icon: folder-tree
---

# File format

## Mach-O layout

The protected ARM64 Mach-O layout includes a custom executable section, `__objd`, containing the VM, virtualized initializer wrappers, the shared dispatcher and repeated runtime helpers. The initializer table, `__init_offsets`, references both virtualized wrappers and native initialization routines.

| Item                       | Observed structure         |
| -------------------------- | -------------------------- |
| Architecture               | AArch64                    |
| Protected image            | Mach-O image               |
| Custom executable section  | `__objd`                   |
| Initialization table       | `__init_offsets`           |
| Virtualized wrapper size   | 12 bytes                   |
| Virtualized wrapper count  | 512 in the examined layout |
| Ordinary initializer count | Varies with the image      |

## Virtualized initialization entries

Each wrapper passes its initializer index to the shared dispatcher. The dispatcher preserves the argument and frame state required by the virtualized routine before transferring control to the VM. In the observed layout, wrapper indices are contiguous and ordinary native initializers follow the virtualized entries.

The virtualized entries contain both protection initialization and original initialization logic. The examined builds use the same wrapper count and repeated helper templates, at different locations in the Mach-O image.

## Format coverage

Current format coverage is limited to AArch64 IL2CPP builds.
