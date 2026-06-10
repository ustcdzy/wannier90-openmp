# Wannier90 OpenMP Fork

This repository is a development fork of the official Wannier90 project.

## Development Branch

The OpenMP work is developed on:

```text
openmp-support
```

This branch starts from:

```text
wannier-developers/wannier90 tag v3.1.0
```

The first patch on top of `v3.1.0` is the official Wannier90 PR #373 backport:

```text
Allocate arrays on non-root nodes to avoid SIGSEG
```

That patch fixes the MPI `Scatterv`/`Gatherv` issue caused by passing
unallocated non-root arrays through the Wannier90 Fortran communication wrappers.

## Project Goal

The goal is to develop MPI+OpenMP support for memory-bound Wannier90 workloads.

The practical motivation is to reduce memory pressure by using fewer MPI ranks
and more shared-memory threads per rank, while preserving the existing MPI code
path and numerical behavior.

## Development Policy

- Keep the upstream base explicit: `v3.1.0 + PR #373`.
- Keep OpenMP work on `openmp-support`.
- Preserve the current MPI behavior unless a change is explicitly documented.
- Add OpenMP incrementally, one routine or loop family at a time.
- Avoid OpenMP regions around MPI collectives and file I/O.
- Prefer thread-private work arrays and explicit reductions.
- Control nested BLAS threading during OpenMP development.

## Upstream Relationship

This is a GitHub fork of:

```text
https://github.com/wannier-developers/wannier90
```

GitHub forks contain the full upstream repository history. The OpenMP project,
however, is intentionally based on the `v3.1.0` tag rather than the current
upstream `develop` branch.

Important upstream fixes may be cherry-picked onto `openmp-support` when needed.
