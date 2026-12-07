---
layout: default
title: What's in one
parent: Execution environments
nav_order: 1
---

# What's in an execution environment
{: .no_toc }

The three published images, your own, and the contract a runner speaks
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The EE images

An execution environment is the image a job runs in: python, ansible-core, and the collections and libraries the playbooks use. Three are published in layers, each built on the one before, with the same tags as the controller (see [Image tags](../installation/#image-tags)):

| Image | What is in it | Use it |
|---|---|---|
| `ghcr.io/ansibleforms/ansibleforms-rte-base` | Node.js and the controller (the [Node runner](run.html)), git, ssh and sshpass. No python and no ansible, so it runs no playbook by itself | To build an image with your own python and ansible versions |
| `ghcr.io/ansibleforms/ansibleforms-rte-core` | The base, plus python 3.14, ansible-core and a few common libraries (`jmespath`, `netaddr`, `requests`, `paramiko`). No collections | To build a smaller image with only the collections and libraries your playbooks use |
| `ghcr.io/ansibleforms/ansibleforms-rte-full` | The core, plus the `ansible` package on the same ansible-core, and what the AnsibleForms 6.5 image had: the NetApp, AWS and community collections, `pandas`, `pyvmomi`, `boto3`, the mariadb client, ytt and a few os tools | Run it as it is: playbooks from 6.5 find what they used |

The [Runner](runner/) runs each job in a container of one of them, `rte-core` unless set otherwise, and the Node runner runs in one of them itself. Every layer runs as the user `node` (uid 1000), and the playbooks run as that user too.

From 7.6.0 every layer is published for `linux/amd64` and `linux/arm64` under the same tag. An image you build on one is built for the architecture of the machine that builds it: for arm64 hosts, build it on one, or with `docker buildx build --platform linux/arm64`.

---

## Build your own RTE

Build on `ansibleforms-rte-core` and add the collections and python libraries your playbooks use, as this NetApp one does:

```dockerfile
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
RUN ansible-galaxy collection install netapp.ontap -p /usr/share/ansible/collections \
 && pip install --no-cache-dir netapp-lib netapp-ontap
```

The python environment and the collections folder belong to `node`, so these installs need no root. A layer that installs os packages switches to `USER root` for them and back to `USER node` at the end. To bring your own python and ansible, build on `ansibleforms-rte-base` instead, which has neither.

Keep the image on the controller's release: `:7` follows the controller's `:7`. Collections and roles can also be mounted instead of baked in, at `/etc/ansible/collections` and `/etc/ansible/roles`. Then no rebuild is needed per change, but what runs depends on that volume; python libraries always go into the image. Baking everything in is reproducible and starts fast, which makes it the way for production.

The Designer can also define such an image and build it for you: see [In the Designer](designer.html).

---

## The contract

What the controller and an AnsibleForms runner must share is their contract, a number both report. A runner of an older release keeps working with a newer controller as long as both speak the same contract; when a release changes it, its release notes say that the runners must be updated. Each mode has its own:

| Mode | Contract | On a mismatch |
|---|---|---|
| Outbound, Inbound | 3, new in 7.3.0 | The controller closes the runner's socket with the code `4409` and logs *Runner '&lt;name&gt;' speaks contract &lt;n&gt;, this app (&lt;release&gt;) contract 3: refused*. An outbound runner logs *the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds*. A job sent with another contract is refused |
| Database (deprecated) | 2, since 7.0.0 | The runner refuses the controller's jobs |

**Test connection** on the runner says which contract it speaks and which one the controller needs (see [Test connection](../runners/runner-page.html#test-connection)), and the **Runners** row of the **Status** page runs the same check.
