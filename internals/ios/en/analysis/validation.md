---
description: "Structural invariants for Mach-O, IL2CPP metadata and runtime observations."
icon: list-check
---

# Validation checklist

## Mach-O structure

* Validate the Mach-O header, segment and section ranges, and the bounds of `__init_offsets`.
* Record the observed `__objd` wrapper layout and the relationship between wrapper entries and ordinary native initializers.
* Record recurring protector-generated structures separately from image-specific addresses and counts.

## IL2CPP metadata

* Validate the restored metadata's table bounds and record layout.
* Check method ownership by image and continuity of the method-token ranges.
* Record the metadata version, layout and corresponding parameters.

## Runtime evidence

* Distinguish process-exit events from faults with a cleared instruction pointer and frame state.
* Correlate observations with initialization or subsequent protection-worker activity.
* Classify protection-related events separately from operating-system loader failures and application behavior.

## Unresolved questions

* Triggers for delayed termination.
* Integrity-check coverage.
* Roles of individual virtualized initializers.
* Supported metadata versions.
* Long-session runtime behavior.
