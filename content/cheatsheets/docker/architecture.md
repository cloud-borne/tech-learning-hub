---
title: Big Picture
linktitle: 📸 Big Picture
type: book
date: "2019-05-05T00:00:00+01:00"
tags:
  - Docker
# Prev/next pager order (if `docs_section_pager` enabled in `params.toml`)
weight: 10
---

Understand Docker from the client command down to the operating-system kernel.

<!--more-->

## 🔎 Overview

Docker is a platform for creating, deploying, and managing containers. A container is a lightweight, portable, isolated environment that helps an application behave consistently across development, test, and production systems.

```text
Docker client
      │  docker run
      ▼
Docker daemon / engine
      │  create and manage containers
      ▼
Containers
```

![Docker architecture: client, engine, and containers](/images/uploads/docker-internals-1.png)

{{% callout note %}}
**The main flow**

1. The **Docker client** receives a command such as `docker container run`.
2. The **Docker engine/daemon** processes the command and exposes Docker's REST API.
3. The engine creates and manages containers through containerd and an OCI runtime.
4. Containers share the host kernel but use kernel isolation and resource controls.
{{% /callout %}}

## 🧱 How containers work

Modern containers combine three operating-system capabilities:

{{< accordion "Namespaces: isolation" open >}}

Namespaces carve one operating system into separate virtual views. Linux provides namespaces and Windows provides equivalent behavior.

Each container can receive its own:

- Virtual root file system
- Process tree
- Network interface
- Root user

Containers share the same host kernel, but the operating-system resources assigned to one container are isolated from the others.

{{< /accordion >}}

{{< accordion "Control groups: resource limits" >}}

Control groups, or **cgroups** on Linux, group processes and impose resource limits. Windows commonly calls the equivalent mechanism **job objects** or control groups.

They prevent a resource-heavy container from monopolizing:

- CPU
- Memory
- Disk I/O

This makes multi-tenant and production container workloads more predictable.

{{< /accordion >}}

{{< accordion "Union file system: layered storage" >}}

A union file system combines multiple read-only file systems or block devices into one view, then adds a writable top layer for container changes.

Together, namespaces provide isolation, control groups impose limits, and a union file system provides a layered container filesystem.

{{< /accordion >}}

![Containers sharing a host kernel while remaining isolated](/images/uploads/docker-internals-2.png)

{{% callout tip %}}
The practical mental model is:

**One shared kernel + isolated namespaces + enforced resource limits + layered storage**
{{% /callout %}}

## ⚙️ Docker Engine internals

Docker Engine is a modular stack:

```text
Docker client
  └── REST API
      └── Docker daemon
          └── containerd
              └── OCI runtime (such as runc)
                  └── Host kernel
```

{{< tabs name="Docker engine platforms" >}}
{{% tab name="Linux" %}}

On Linux, Docker Engine has used this general architecture since Docker 1.11, released in April 2016:

- The **Docker daemon** exposes the REST API and implements higher-level Docker behavior.
- **containerd** supervises container lifecycle operations such as start, stop, pause, and unpause.
- **containerd** communicates over a local Unix socket using gRPC.
- **runc** is the default OCI runtime and interfaces with namespaces and other kernel features.
- An alternative OCI-compliant runtime can replace runc.

containerd and runc are modular, reusable, and potentially swappable components. containerd is also a CNCF project, and gRPC is used by the ecosystem for communication.

{{% /tab %}}

{{% tab name="Windows" %}}

Windows containers historically used a **compute services layer** instead of containerd and runc as the low-level implementation. Docker's public API and user experience remain the same:

- Docker client
- Docker daemon
- Windows compute services
- Windows kernel/container infrastructure

The architecture differed because Docker and Microsoft reached container shipping milestones on separate timelines. Docker was modularizing around containerd and OCI, while Windows Server 2016 was approaching release. Docker could not wait for the Linux-oriented OCI work to mature before shipping Windows support.

{{% /tab %}}
{{< /tabs >}}

![Docker Engine internals](/images/uploads/docker-engine-internals.png)

## 🔁 Creating a container on Linux

```text
docker container run
        │
        ▼
Docker client
        │ POST /containers/create
        ▼
Docker daemon
        │ gRPC over local Unix socket
        ▼
containerd
        │ create and supervise container
        ▼
shim
        │
        ▼
runc creates container and exits
```

1. The Docker client sends `docker container run` with the requested image and options.
2. The client posts an API request to the daemon's `containers/create` endpoint.
3. The daemon calls containerd over gRPC.
4. containerd cannot itself implement every kernel-specific container operation, so it starts a shim and invokes runc or another OCI runtime.
5. runc creates the container and exits.
6. The **shim** remains for the lifetime of the container. It keeps container state and reconnects the container to containerd.

{{% callout note %}}
**Container-to-process relationships**

- **1 runc process per container creation:** runc creates the container and then exits.
- **1 shim process per container:** the shim maintains the runtime-side connection.
- **1 long-lived containerd process per host:** containerd supervises multiple shims.
- **Many containers per containerd:** containerd manages lifecycle and host resources across containers.
{{% /callout %}}

The separation lets containerd and the Docker daemon restart without stopping already-running containers. When they come back, they rediscover running containers and reconnect to their shims. This avoids downtime and makes engine upgrades much safer.

![Linux container creation flow](/images/uploads/docker-linux-container-create.png)

{{% callout tip %}}
**Why this modularity matters**

The Docker daemon is evolving toward higher-level features such as orchestration, overlay networking, builds, and stacks. Core container plumbing remains in containerd and the OCI runtime layer.
{{% /callout %}}

## 🪟 Windows container isolation

Windows offers two container isolation modes:

{{< tabs name="Windows container isolation" >}}
{{% tab name="Process isolation" %}}

Native Windows containers:

- Run directly on the Windows host
- Share the host kernel
- Use namespaces for isolation
- Have lower isolation and kernel separation
- Provide the same application deployment model as process-isolated Linux containers

{{% /tab %}}

{{% tab name="Hyper-V isolation" %}}

Hyper-V containers:

- Start a lightweight Hyper-V virtual machine
- Run the container inside a fully isolated guest kernel
- Can use Windows or Linux inside the VM
- Provide stronger isolation than namespace-only native containers
- Use one container per lightweight VM
- Have more overhead than native process-isolated containers

Hyper-V isolation is useful when namespace isolation is insufficient, or the application requires a different kernel version or patch level.

{{% /tab %}}
{{< /tabs >}}

Both modes use the same container build and the same Docker workflow. Isolation is selected at deployment time:

```bash
# Process-isolated Windows container
docker run <image>

# Hyper-V-isolated Windows container
docker run --isolation=hyperv <image>
```

![Native and Hyper-V Windows containers](/images/uploads/windows-native-hyperv-containers.png)

## ✅ Architecture recap

- Docker's user-facing API and commands are consistent across platforms.
- Containers share the host kernel and provide OS-level isolation.
- **Namespaces** isolate system views.
- **Control groups** set CPU, memory, and I/O limits.
- **Union file systems** combine read-only layers with a writable container layer.
- The Linux stack uses Docker client → daemon → containerd → OCI runtime.
- **runc** creates the container and exits; the **shim** remains as the container supervision connection.
- containerd supervises one or many containers and is a long-lived daemon.
- Windows native containers share the host kernel, while Hyper-V containers run in a lightweight isolated VM.
