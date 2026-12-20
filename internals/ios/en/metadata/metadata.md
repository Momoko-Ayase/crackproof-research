---
description: "External encrypted IL2CPP metadata and method-token scrambling."
icon: database
---

# Metadata

## Storage layout

In the examined iOS layout, the protected Mach-O image is paired with an encrypted external `global-metadata.dat`. The runtime restores the metadata in memory before IL2CPP reads it.

## Method tokens

CrackProof scrambles method tokens using build-specific parameters. In the restored plaintext metadata, each IL2CPP image's method tokens form a contiguous valid range, consistent with IL2CPP's per-image method indexing.

## Relationship to Android

Android SO uses version-dependent method-token or `methodIndex` permutations and external or embedded metadata storage. See the [Android SO metadata overview](https://app.gitbook.com/s/fcBZibCo72OSh5jVcKoo/metadata/metadata).

The iOS layout resembles Android's external metadata variant. Open questions include whether the token permutations are identical, which metadata versions are supported on iOS, and whether embedded storage variants exist.
