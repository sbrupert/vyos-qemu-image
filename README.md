# VyOS QEMU Image

This repository builds reproducible VyOS ISO images for Proxmox and other
QEMU-based homelab environments.

The image is built from a pinned commit of the upstream
[`vyos/vyos-build`](https://github.com/vyos/vyos-build) project and applies a
small QEMU-focused build flavor overlay. The resulting ISO includes:

- `qemu-guest-agent` for better guest integration in Proxmox, QEMU, and KVM.
- `cloud-init` for automated installation, first-boot configuration, and
  Proxmox template support.

The goal is to make it easier for homelabbers to deploy VyOS routers in a
Proxmox environment with cloud-init support, while still keeping builds tied to
specific, auditable upstream VyOS build commits.

## Who This Is For

This project is intended for homelab users who want to run VyOS in Proxmox or a
similar QEMU/KVM environment and need cloud-init support for:

- Automated VyOS installation.
- First-boot configuration.
- Creating reusable Proxmox VM templates.
- Building consistent router/firewall images from known upstream VyOS commits.

## Repository Layout

```text
.
├── VYOS_BUILD_COMMIT
├── overlays/
│   └── data/
│       └── build-flavors/
│           └── qemu.toml
└── .github/
    └── workflows/
        └── build.yaml
```

## How It Works

The build workflow:

1. Reads the pinned upstream VyOS build commit from `VYOS_BUILD_COMMIT`.
2. Clones `vyos/vyos-build`.
3. Checks out the pinned commit.
4. Copies this repository's `overlays/` content into the VyOS build tree.
5. Builds the VyOS builder Docker image.
6. Runs the VyOS ISO build using the `qemu` build flavor.
7. Locates the final `vyos-999.*-qemu-amd64.iso` artifact.
8. Publishes the ISO, checksums, and build metadata as a GitHub Release.

The release tag is generated from the build flavor and upstream commit, for
example:

```text
vyos-qemu-a27ac2a7bbfa
```

The release tag identifies the pinned upstream commit used for the build. The
ISO file itself keeps the final filename produced by `vyos-build`, such as:

```text
vyos-999.<build-version>-qemu-amd64.iso
```

## Upstream Package Repository Limitations

This project pins the upstream `vyos-build` source commit, but it does not pin
the state of the public VyOS rolling package repository.

That means older commits may stop building if the upstream package repository no
longer contains the exact binary packages expected by that commit. This is most
noticeable with VyOS kernel packages. For example, a pinned `vyos-build` commit
may expect a package such as:

```text
linux-image-6.18.33-vyos
```

If the rolling repository has since moved on to a newer kernel package, such as
`linux-image-6.18.34-vyos`, and the older package has been removed or
superseded, the ISO build will fail during package installation.

In practice, this repository can only reliably build images from upstream
`vyos-build` commits that match packages currently available in the VyOS rolling
repository. If a previously pinned commit fails because a package can no longer
be found, update `VYOS_BUILD_COMMIT` to a newer known-good upstream commit and
rebuild.

The commit pin still helps keep the build source and overlay behavior explicit,
but it should not be treated as a complete, long-term reproducibility guarantee
unless the matching package repository is also mirrored or snapshotted.

## Build Flavor

The custom build flavor is defined in
`overlays/data/build-flavors/qemu.toml`.

```toml
image_format = "iso"

packages = [
  "qemu-guest-agent",
  "cloud-init",
  "cloud-guest-utils",
]
```

This keeps the image close to upstream VyOS while adding only the packages
needed for Proxmox/QEMU guest integration and cloud-init based provisioning.

## Building With GitHub Actions

The included workflow can be started manually from the GitHub Actions UI.

Inputs:

- `upstream_commit`: Optional. Overrides the commit in `VYOS_BUILD_COMMIT`.
- `release_suffix`: Optional. Adds a suffix to the generated release tag, such
  as `r2`.

If no inputs are provided, the workflow builds from the pinned commit in
`VYOS_BUILD_COMMIT`.

Published release artifacts include:

- The final custom VyOS QEMU ISO matching `vyos-999.*-qemu-amd64.iso`.
- `SHA256SUMS`.
- `BUILD_INFO.txt` with upstream commit, build flavor, architecture, and
  workflow metadata.

The workflow also verifies that the release directory contains exactly one
matching QEMU ISO before publishing the release.

## Updating The VyOS Build Commit

To build from a different upstream VyOS commit, update `VYOS_BUILD_COMMIT` with
the desired 40-character commit SHA from `vyos/vyos-build`.

```text
a27ac2a7bbfa7a683a4de0695a8e765bd1178c41
```

Using an explicit commit instead of a branch name keeps builds repeatable and
helps ensure the same source produces the same homelab image over time.

## Building Your Own Newer Image

If you want a newer VyOS image than this repository has published, you can build
one in your own GitHub account:

1. Fork this repository.
2. Find the upstream commit you want from
   [`vyos/vyos-build`](https://github.com/vyos/vyos-build).
3. Update `VYOS_BUILD_COMMIT` in your fork with that 40-character commit SHA.
4. Run the existing `Build VyOS ISO` workflow from GitHub Actions.
5. Download the generated ISO from the release created in your fork.

You can also use the workflow's `upstream_commit` input to test a newer commit
without changing `VYOS_BUILD_COMMIT` first. Once you know a commit builds
successfully, updating `VYOS_BUILD_COMMIT` makes that version the default for
future builds in your fork.

## Using The ISO

Download the ISO from the GitHub Releases page and use it anywhere a VyOS ISO is
accepted.

For Proxmox or similar QEMU/KVM environments, the included packages make the ISO
better suited for:

- Installing VyOS as a QEMU virtual machine.
- Creating reusable VM templates with Packer.
- Using cloud-init for automated installation and first-boot configuration.
- Reporting guest state through QEMU Guest Agent.

## Notes

This project does not maintain a fork of VyOS itself. It provides a reproducible
wrapper around upstream `vyos-build` plus a small build flavor overlay for QEMU
cloud environments.
