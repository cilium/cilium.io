---
path: '/blog/2026/12/15/tetragon-101'
date: '2026-12-15T12:00:00.000Z'
title: 'Tetragon 101'
ogImage: ogimage.png
isPopular: false
isFeatured: true
ogSummary: 'What Tetragon is, where it came from, and how it observes and enforces runtime behavior from inside the Linux kernel with eBPF.'
categories:
  - Technology
tags:
  - Tetragon
  - eBPF
  - Security
---

import authors from 'utils/author-data';

> _Series: Tetragon from the Ground Up, Part 1 of 3_

A CVE drops on a Friday afternoon. The fix needs a coordinated restart across every cluster, so for the next few hours the vulnerable code keeps serving traffic, one request away from anyone who read the same advisory you did. The real question is not when you will patch, but whether, while that window is open, you can even see if something is exploiting it.

In most clusters, the honest answer is "sort of, eventually." Tetragon exists to change that: to see what each workload does as the kernel sees it, with full Kubernetes context attached, and, when you ask it to, to stop it before it completes.

## The Short Answer

Tetragon is an open-source runtime security and observability tool built on eBPF. It runs as a DaemonSet on every node and hooks directly into the Linux kernel to watch what workloads do: process execution, file access, network activity, and privilege changes. It sees this right down to individual system calls, the requests a program makes to the kernel whenever it wants to open a file, start a process, or make a network connection, and it does so without sidecars and without kernel modules.

Because it sits that close to the action, Tetragon can do more than watch. It can enforce, terminating a process or blocking an operation the moment a policy matches.

## Where Tetragon Came From

Tetragon did not start life as an open-source project. For years it ran quietly inside the Isovalent Enterprise Platform, Isovalent's commercial product, observing and enforcing in real production clusters, before any of it went public. The company open-sourced it at KubeCon EU in May 2022, so the community's first look already met a tool hardened against production workloads, not a prototype still searching for a problem to solve. Today it lives in the open as part of the Cilium project, a CNCF Graduated project.

A lot of that work traces back to John Fastabend, Principal Engineer and Tetragon maintainer at Isovalent, who has spent years down in the Linux kernel's networking and eBPF internals, together with Natália Réka Ivánkó and the wider team. That heritage shows in the design. The people building Tetragon were kernel engineers first, so when they asked "how do we watch and control what workloads actually do," their answer was to go straight into the kernel with eBPF rather than bolt an agent on the side.

It has since spread well beyond Isovalent. OpenAI uses Tetragon to help secure the infrastructure behind its AI agents, and teams such as Reddit run it to catch security risks and policy violations across their clusters. The thread connecting a frontier AI lab and a social platform at scale is the same one from the top of this post: when workloads are dynamic and the stakes are real, you want to see what is happening in the kernel, and you want the option to stop it.

## Why Tetragon Exists: The Problem It Solves

Traditional security tooling grew up around long-lived servers with stable IP addresses: watch a host, pin a rule to an address, and trust that both are still there tomorrow. Kubernetes broke every one of those assumptions. Pods come and go in seconds, their IP addresses churn, and a single node runs dozens of containers sharing one kernel. The questions a security team actually needs to answer, namely _which workload ran this process? what did it touch? should it have?_, are about identity and intent, yet the traditional tools still answer with hosts and IPs.

The common ways of filling that gap each come with a tax:

- **Sidecars** inject a container into every pod. They add resource cost, complicate the pod lifecycle, and only see what passes through them.
- **Userspace agents** intercept at the container runtime layer. They observe events after the kernel has already acted on them, so they can report but struggle to prevent.
- **Kernel modules** can see everything, but a bug in a module can crash the host, and shipping one across a fleet of kernel versions is its own operational project.

Tetragon takes a different route into the kernel. It uses eBPF, which lets it run sandboxed, verified programs inside the kernel without patching it or risking a crash. That is the design decision everything else follows from.

## What Gaps Does Tetragon Fill

There are three gaps that Tetragon currently fills:

**Context.** On its own, a kernel event is a process ID and a path, and the process has gone before you can even ask who owned it. Tetragon attaches the Kubernetes identity, the pod, namespace, container image, workload, and labels, before the event leaves the node, so you reason about the workload rather than a recycled IP.

**Timing.** It sees activity as it happens rather than piecing it together from logs afterwards. The reverse shell shows up the instant it launches, not once the session has closed.

**The ability to act.** This is what separates Tetragon from pure observability tools. Watching from inside the kernel, it can step in rather than only report: when a policy matches, it can take the whole process down, say a container caught reaching for the host's SSH key, or block just the offending operation while the process keeps running. That is prevention, not an alert after the fact.

In practice this covers two broad jobs: network observability, from low-level TCP and UDP up to HTTP, DNS, and TLS, and runtime security, from spotting a privilege escalation or a reverse shell to stopping a container reading the host's SSH keys. Because that visibility reaches into the application itself, the CVE question we opened with becomes answerable: Tetragon can watch a workload load a specific shared library, so "is anything running the vulnerable version?" turns from a guess into a query.

## What Powers Tetragon: A Short Detour Into eBPF

If you are new to eBPF, here is the one-paragraph version. eBPF lets you load small programs into the running Linux kernel and attach them to specific points in it, such as the entry of a kernel function (a kprobe), a static tracepoint, or a Linux Security Module (LSM) hook, so your logic runs at the exact moment an event occurs. Before any program runs, the kernel's verifier checks that it cannot loop forever or access memory it should not, so the kernel rejects a buggy program rather than crashing the host. Approved programs are JIT-compiled to native machine code and run at kernel speed. No kernel module, no reboot, no patch.

Think of it as a safe way to teach the kernel new tricks. For Tetragon, those tricks are to notice when a process executes, when a file opens, and when a socket connects, and, where the policy says so, to refuse to let it proceed.

> 📘 **Go deeper: the kernel side.** This section skims kprobes, tracepoints, and LSM hooks on purpose. If you want the proper grounding before Part 2, the companion post [Kernel Basics for Tetragon](https://cilium.io/blog/2025/09/16/kernel-basics-for-tetragon/) walks through exactly these kernel concepts.

Living in the kernel buys two things that matter for the rest of this post. Tetragon sees events even when a workload does not cooperate, because there is nothing to inject into the pod and nothing for an attacker to quietly unhook. And because the decision logic runs down there too, it can act on an event in the same place it happens, which is the whole difference between blocking something and merely noticing it.

## How Tetragon Works

The architecture is deliberately small. Four moving parts:

```text
       TracingPolicy  (Kubernetes CRD, or gRPC API)
                │  defines what to watch / what to enforce
                ▼
  ┌─────────────────────────────────────┐
  │           tetragon agent            │   one per node (DaemonSet)
  │  loads & attaches eBPF, reads events│
  └─────────────────────────────────────┘
                │  attach / read
                ▼
  ┌─────────────────────────────────────┐
  │     eBPF programs + maps (kernel)   │   observe + enforce in-kernel
  └─────────────────────────────────────┘
                │  enriched events
                ▼
    JSON logs  ·  gRPC event stream  ·  Prometheus metrics
```

A quick point that trips people up: despite the shared name and the `cilium.io` API group, Tetragon runs independently of your network plugin. You do not need Cilium as your CNI to use it; it runs as its own agent on any Kubernetes cluster, on Linux nodes with a reasonably recent kernel (5.4 or newer is a safe bet). And if you already know the Cilium family, Tetragon is the runtime-security piece, watching process, file, and syscall activity, where Hubble covers network observability.

Install it and two things show up: a DaemonSet and a small operator. List the pods:

```shell
kubectl get pods -n kube-system | grep tetragon
```

```text
tetragon-4jckd                        2/2     Running   0   6m
tetragon-9xq2m                        2/2     Running   0   6m
tetragon-operator-5f7c9b8d4c-pdq7g    1/1     Running   0   6m
```

Those `tetragon-*` pods are the whole story. One per node, because they are a DaemonSet, and each one does the actual work: loading BPF programs into its node's kernel, reading the events back out, and shipping them on. The `2/2` is the agent plus an `export-stdout` sidecar that writes the event log, nothing exotic. The lone `tetragon-operator` is pure control plane: it registers the `TracingPolicy` CRDs and keeps the install honest, and it never touches a live event. If it fell over tomorrow, enforcement on your nodes would carry on without it.

One thing the diagram does not show: you get value before writing a single policy. Deployed on its own, Tetragon already streams process execution and exit events for every workload on the node, which is often enough to answer "what is actually running in here?" A `TracingPolicy` is how you go further, reaching specific files, network activity, or other kernel hooks, and how you switch from watching to enforcing. The walkthrough below follows a policy from the moment you write it to the events it produces.

### 1. You declare intent with a TracingPolicy

A `TracingPolicy` is the Tetragon custom resource that says what to observe and what to enforce. The clearest way to read one is as three parts:

- **The workload** it applies to: which pods, containers, or binaries are in scope, expressed with selectors such as `PodSelector`, `MatchNamespaces`, or `MatchBinaries`. Leave this out and the policy applies to everything on the node; narrow it and the policy only fires for the workloads you name.
- **The operation** to watch: the kernel hook plus the conditions on it, for example "a process opens a file whose path is the SSH private key".
- **The action** to take when that operation matches: record it (`Post`), stay silent (`NoPost`), signal the process (`Signal` or `Sigkill`), or override the call (`OverrideReturn`).

Our example leaves the workload open, so it watches every process on the node, and spends its detail on the operation and the action:

```yaml
apiVersion: cilium.io/v1alpha1
kind: TracingPolicy
metadata:
  name: block-ssh-key-reads
spec:
  kprobes:
    - call: 'security_file_open'
      syscall: false
      args:
        - index: 0
          type: 'file'
      selectors:
        - matchArgs:
            - index: 0
              operator: 'Equal'
              values:
                - '/root/.ssh/id_rsa'
          matchActions:
            - action: Sigkill
```

Mapped onto the three parts: there is no workload selector, so it watches every process; the operation is `security_file_open`, a Linux Security Module hook the kernel calls to vet a file open before allowing it, matched here to the SSH private key's path; the action is `Sigkill`, which stops the process that tried. Hooking at that LSM point, rather than after the fact, is what makes the block meaningful. The full catalogue of selectors and actions is Part 2's subject, so this example stays deliberately simple.

> 📄 **Reference.** The complete `TracingPolicy` spec, every selector and every action, lives in the [Tetragon documentation](https://tetragon.io/docs/concepts/tracing-policy/).

### 2. The agent loads it into the kernel

The `tetragon` agent on each node does the heavy lifting. It attaches a BPF program to the hook your policy named, then loads your match conditions, the file path, the binary to watch, into BPF maps the program reads as it runs.

Here is the bit that surprises people: it does not compile a bespoke program for your policy. The programs are generic and ship ready-made; your policy just fills in the maps that steer them. That is also how the same build runs across wildly different kernels: thanks to CO-RE (compile once, run everywhere), one pre-built program adapts to the memory layout of whatever kernel it lands on, so you are not recompiling per node or per distro.

Policies reach the agent two ways. In a cluster they arrive as Kubernetes CRDs; outside Kubernetes you push them straight to the agent's API.

The important detail is _where the matching happens_. The conditions live in the kernel, where the BPF program evaluates them the instant the hook fires, with no round trip to userspace. That is what lets Tetragon enforce rather than only observe, and it can do so in two distinct ways. It can send a signal such as `SIGKILL` to kill the offending process, stopping it along with everything it would have gone on to do. Or, on the hooks that support it, it can override the return value of the call itself, so the operation fails with an error such as "permission denied" and never takes effect.

The override is the stronger guarantee: the kernel refuses the forbidden action before it runs, rather than punishing it after. And because BPF programs can attach throughout the kernel, not only at the system-call boundary, this enforcement is not limited to syscalls.

Here is that path end to end, from the moment a workload reaches for the SSH key the policy named:

```text
 pod: open("/root/.ssh/id_rsa")
           │   the call enters the kernel
           ▼
 ┌────────────────────────────┐
 │  security_file_open hook   │
 └────────────────────────────┘
           │   the hook runs the BPF program the agent attached
           ▼
 ┌────────────────────────────┐        ┌──────────────────────┐
 │  BPF program (in-kernel)   │ ◄────► │  BPF map (selectors) │
 │  path == /root/.ssh/id_rsa?│        │  from your policy    │
 └────────────────────────────┘        └──────────────────────┘
           │
    no match ──► let the call through, no event
           │
     match ──► act, then report
                ├─ Sigkill     ► signal the process, it is killed
                ├─ Override    ► open() returns -EPERM, access denied
                └─ emit event  ► agent ► JSON / gRPC / Prometheus
```

Notice what the policy actually amounts to here: not a daemon watching from the sidelines, but a set of match conditions sitting in that BPF map, read by a program already running inside the hook. The decision and the action both happen right there, in the kernel, which is why the kernel can refuse a forbidden operation before it completes rather than merely flag it afterwards.

### 3. The kernel produces enriched events

As matching programs fire, they emit events, and Tetragon attaches Kubernetes identity to each one before it leaves the node. Recall what the kernel on its own sees:

```text
execve("/usr/bin/find", ["find", "/", "-name", "id_rsa"]) by pid 14231
```

A process ID and a path. Here is the same execution once Tetragon has enriched it (trimmed for readability):

```json
{
  "process_exec": {
    "process": {
      "binary": "/usr/bin/find",
      "arguments": "/ -name id_rsa",
      "pod": {
        "namespace": "default",
        "name": "test",
        "workload": "test",
        "workload_kind": "Pod",
        "container": {
          "name": "test",
          "image": { "name": "debian:latest" }
        }
      }
    }
  },
  "node_name": "kind-control-plane",
  "time": "2024-10-02T10:42:19Z"
}
```

Two rules make these events easy to work with: every event has a `process` section, and every event from a pod has a `pod` section. You never have to work backwards from a bare IP to guess which workload was responsible. The answer is in the event.

A note on volume: pushing every network packet or syscall up to userspace would be expensive and would drop events under load. Tetragon does the filtering and aggregation inside the kernel instead, using data structures built for speed, and lets the userspace agent pull a summarised view on demand. That keeps the signal you care about flowing without flooding userspace with noise, which is why the overhead stays low even on busy nodes.

### 4. Events flow out to where you already work

Tetragon does not want to be your SIEM. It produces the signal and hands it to the systems you already run. Events are available as JSON log files, as a gRPC event stream, and as Prometheus metrics, ready to feed into dashboards, log pipelines, and alerting you already operate.

You do not have to wait for a pipeline to see them, though. Tetragon ships a command-line tool, `tetra`, that connects straight to the agent and streams events as they happen. The raw JSON is thorough but noisy, so `tetra` has a compact mode that renders each event as a single readable line:

```shell
kubectl exec -it -n kube-system ds/tetragon -c tetragon -- tetra getevents -o compact
```

```text
🚀 process default/test /usr/bin/find / -name id_rsa
💥 exit    default/test /usr/bin/find / -name id_rsa 0
```

That is the same `process_exec` event from above, minus the ceremony. The icons flag the kind of event, and the familiar namespace, pod, binary, and arguments sit right there in the line. That makes it the quickest way to watch what a workload is actually doing, and to make sense of an event before you decide whether it belongs in a policy.

## Wrap Up

It all comes back to one design choice: the work happens in the kernel. That is why Tetragon sees process, file, and network events as they happen, gives them Kubernetes identity, and can step in to kill a process or fail a single operation rather than reporting it too late, which turns an open CVE window from a blind spot into something you can watch and, if you choose, guard. What you have not seen yet is how far a `TracingPolicy` can go: the selectors, match operators, and actions that turn "watch this" into "allow this, block that." That is Part 2.

### Keep Learning

- **Docs:** The Tetragon documentation at [tetragon.io](https://tetragon.io/) is the canonical reference for installation, concepts, and the full `TracingPolicy` API.
- **Source:** Tetragon is open source at [github.com/cilium/tetragon](https://github.com/cilium/tetragon/).
- **Community:** Ask questions and share what you build in the `#tetragon` channel on the [Cilium Slack](https://slack.cilium.io/).

<BlogAuthor {...authors.DoniaChaiehloudj} />

<BlogAuthor {...authors.DanFinneran} />
