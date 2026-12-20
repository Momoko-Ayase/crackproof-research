---
description: "Mach-O protection structures, virtualized initialization, IL2CPP metadata and runtime termination."
icon: apple-whole
---

# CrackProof for iOS internals

CrackProof for iOS embeds protection code in ARM64 Mach-O images. The format combines virtualized initialization code in a custom executable section, encrypted IL2CPP metadata with method-token scrambling, and runtime checks that can trigger process termination.

The Mach-O initialization table retains entries for both virtualized and ordinary native initializers. The runtime restores metadata in memory before IL2CPP reads it.

## Sections

<table data-view="cards"><thead><tr><th width="48"></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><i class="fa-folder-tree"></i></td><td><strong>File format</strong></td><td>Mach-O image layout, the custom executable section, and virtualized initializer entries.</td><td><a href="file-format/file-format.md">File format</a></td></tr><tr><td><i class="fa-play"></i></td><td><strong>Runtime</strong></td><td>Virtualized initialization, protection worker threads and process termination paths.</td><td><a href="runtime/runtime.md">Runtime</a></td></tr><tr><td><i class="fa-database"></i></td><td><strong>Metadata</strong></td><td>External encrypted IL2CPP metadata and method-token scrambling.</td><td><a href="metadata/metadata.md">Metadata</a></td></tr><tr><td><i class="fa-compass"></i></td><td><strong>Analysis</strong></td><td>Structural validation, observation criteria and unresolved protection behavior.</td><td><a href="analysis/analysis.md">Analysis</a></td></tr></tbody></table>

## Relationship to Android SO

Both CrackProof variants execute protection code at load time and protect IL2CPP metadata. Android uses nested loader streams in ELF64 libraries; iOS embeds virtualized initializers in Mach-O images. See the [Android SO metadata overview](https://app.gitbook.com/s/fcBZibCo72OSh5jVcKoo/metadata/metadata) for the corresponding Android metadata mechanisms.
