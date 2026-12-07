---
layout: default
title: Builder
parent: Execution environments
nav_order: 3
---

# The RTE builder
{: .no_toc }

Run the builder that builds the Designer's execution environments
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What it is

The RTE builder is a small product of its own, [ansibleforms/builder](https://github.com/ansibleforms/builder), released with every AnsibleForms release at the same version. It is added as a runner is, under **Settings > Connections > Builders**, and dials the controller with its name and token. When someone builds an execution environment, the controller writes its Dockerfile and hands the build to a builder that is online, with the registry login and the signing key sealed for that builder. The builder builds its image with BuildKit, pushes it, signs it when asked, and streams the build's log back as a job on the **Jobs** page.

It pushes to the registry the execution environment names, one of [Connections > Registries](../registries.html), with that registry's address and its credential's login. With the registry's **TLS check** off, it pushes and signs without checking the registry's certificate, for a self-signed one.

A builder needs a controller with execution environments, AnsibleForms 7.9.0 or later. It never reads the controller's database nor its repositories, and runs no playbook.

---

## Installing it

A builder dials the controller and the registries it pushes to; nothing needs to reach it. Install it one of three ways:

| How | Where it is described |
|---|---|
| The installer | [A Builder](../installation/installer.html#a-builder): `--role builder`, on Docker, Podman, Kubernetes or directly on the server, with BuildKit as a root service |
| The Helm chart | [A Builder on Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes): the chart's builder mode, `builder.enabled` |
| By hand | [Docker](#docker), [Docker Compose](#docker-compose) or [Podman](#podman) below |

The installer and the chart give the builder a token of their own and let it ask to join, or join with a join token: see [Joining the controller](#joining-the-controller).

---

## Joining the controller

The controller lets a builder in one of three ways, as it does a [Runner](../runners/list.html#asking-to-join).

| Way | How |
|---|---|
| Added first | Open **Settings > Connections > Builders** and click **New**: give it a name and an RTE token credential (**Add credential** under the list makes one, with a token of at least 16 characters). Start the builder with that name as `RTE_NAME` and the credential's token as `RTE_TOKEN`: it connects at once |
| Approved by an admin | Started with a name and a token of its own, the builder asks to join and waits. An admin approves it in the notice above the list under **Builders**, after checking that the fingerprint shown is the one the installer printed |
| With a join token | A [join token](../runners/list.html#join-tokens), made with `POST /api/v2/runner/jointoken` (`maxUses: 1` for one builder), given as `RTE_JOIN_TOKEN`: it approves the builder the first time. Then it signs in with its own `RTE_TOKEN` |

Once approved, the builder signs in with its own `RTE_TOKEN`, which the controller keeps in its credential: keep that token with the builder.

---

## Docker

The builder runs its own rootless BuildKit, which needs two security options to make its user namespaces.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

For a builder that asks to join, give it a token of its own of at least 16 characters as `RTE_TOKEN`, and `RTE_JOIN_TOKEN` to be approved at once. The builder's [README](https://github.com/ansibleforms/builder#readme) holds the same command.

---

## Docker Compose

The same as a service, its work folder on a volume so BuildKit's cache survives a restart.

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

Podman as root runs the builder with the same command as Docker, `podman run` in place of `docker run`. Rootless Podman needs two more options: `--user 0` and `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

A rootless container already lives in a user namespace, where rootlesskit cannot map the image's subordinate ids again. So the builder runs as the container's root and starts its buildkitd directly. That root is the host user's own unprivileged id, and `--privileged` grants capabilities only inside that user's namespace: the container gets no more on the host than the user who runs it already has. Its buildkitd then uses the `overlayfs` snapshotter on the work volume; `BUILDKIT_SNAPSHOTTER` names another one (`native` works anywhere but is slow, `fuse-overlayfs` needs `--device /dev/fuse`). The [installer](../installation/installer.html#a-builder) writes these options itself under rootless Podman.

---

## amd64 and arm64

An execution environment's `arch` says what it is built for: `all` (the default) makes one image for amd64 and arm64. The builder builds its host's own architecture natively; the other one is emulated with QEMU, which the host needs registered once:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Run it again after the host restarts, or start it with the host. Emulated builds are slower, often several times, when pip compiles a package that has no wheel for that architecture. Without QEMU, a build that needs it stops and says so: set the execution environment's `arch` to the host's own, or register QEMU. On Kubernetes, register it on the nodes the builder runs on. A [native Builder](../installation/installer.html#a-native-builder) needs none of it: its BuildKit brings its own QEMU emulators.

---

## Kubernetes

The Helm chart's builder mode runs one builder per release: see [A Builder on Kubernetes](../installation/kubernetes.html#a-builder-on-kubernetes). Its pod needs a namespace at the **privileged** Pod Security level, for its user namespaces. Where that is not allowed, run BuildKit as its own service (the BuildKit project's Helm chart or manifests) and point the builder at it with `BUILDKIT_HOST=tcp://buildkitd:1234` (`builder.buildkitHost`): the builder then needs no special option, and its pod runs as the **restricted** level asks.

---

## Settings

Each setting is an environment variable of the builder's container; only the first three are required.

| Variable | What it sets |
|---|---|
| `CONTROLLER_URL` | The controller's address, as people open it |
| `RTE_NAME` | Its name under **Builders** (default `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | The token of its credential, at least 16 characters |
| `RTE_JOIN_TOKEN` | Only for a builder not added in **New**: a join token that approves it the first time |
| `CONTROLLER_TLS_VERIFY` | `0` accepts the controller's self-signed certificate, in one trusted network only |
| `BUILDKIT_HOST` | Another BuildKit to build with; empty, its own rootless one |
| `BUILDKIT_SNAPSHOTTER` | Under rootless Podman only: its buildkitd's snapshotter (`overlayfs`), `native` or `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Its spool, its builds' files and BuildKit's cache (`/home/node/work`) |
| `HTTPS_PROXY`, `NO_PROXY` | The proxy it dials the controller through |
| `PORT` | Its `/live` and `/ready` (8000) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (default), `warning` or `error` |

---

## Troubleshooting

The builder's log says why it cannot start or join; a build's own errors are in its job's log.

| What you see | What to check |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Run it with the two security options, or set `BUILDKIT_HOST`. Under rootless Podman, add `--user 0 --privileged` |
| `violates PodSecurity`, no pod starts | Its namespace is not at the **privileged** level: label it, or set `builder.buildkitHost` |
| A dial refused with 401 | Its `RTE_NAME` or `RTE_TOKEN` is not the builder's name and its credential's token, or the join token is used up, expired or revoked |
| A dial refused with 409 | A runner, not a builder, has its name: set another `RTE_NAME` |
| `waiting for an admin to approve it` | Approve it in **Settings > Connections > Builders** |
| A push says `unauthorized` | The user, password or token of the registry's credential: **Test connection** on the registry checks them |
| A push says `x509: certificate signed by unknown authority` | The registry has a self-signed certificate: turn its **TLS check** off |
| `server gave HTTP response to HTTPS client` | The registry answers plain http: a registry is reached over https only |
| **Build** says `The registry '<name>' is disabled` | The registry is turned off: turn it on under **Connections > Registries** |
| Signing fails with `decrypt` | The signing key credential's password is not the key's; the image is pushed, unsigned |
