---
description: "Structural validation, observation criteria and unresolved protection behavior."
icon: compass
---

# Analysis

The Mach-O sections and initialization table identify the virtualized layout. Metadata structure checks verify restored method-token ranges; runtime traces distinguish ordinary process exit from crashes caused by execution-state corruption.

## Analysis areas

<table data-view="cards"><thead><tr><th width="48"></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-list-check"></i></td><td><strong>Validation checklist</strong></td><td>Structural invariants for Mach-O, IL2CPP metadata and runtime observations.</td><td><a href="validation.md">Validation checklist</a></td></tr></tbody></table>

Runtime observations currently cover initialization and a short period afterward.
