---
path: '/blog/2026/12/15/tetragon-tracing-policy'
date: '2026-12-15T13:00:00.000Z'
title: 'What Is a Tetragon Tracing Policy?'
ogImage: ogimage.png
isFeatured: false
ogSummary: 'How Tetragon Tracing Policies express runtime security intent in YAML, and how Tetragon turns them into eBPF programs in the kernel.'
categories:
  - Technology
tags:
  - Tetragon
  - eBPF
  - Security
---

import authors from 'utils/author-data';

![](ogimage.png)

With the recent attention from the announcement of [Shirudo from Cisco and OpenAI](https://isovalent.com/blog/post/cisco-openai-shirudo/?utm_medium=referral&utm_campaign=cilium-blog), we thought it would be helpful to refresh everyone on the original parent project, Tetragon, which Shirudo draws inspiration from.

Tetragon Tracing Policies extend Tetragon's base monitoring capabilities by allowing users to define custom rules for runtime visibility and enforcement.

A Tracing Policy is a declarative YAML configuration that specifies which kernel or userspace events to observe, how to filter them, and what actions to take when specific conditions are met. Tracing Policies let you express **security intent** without writing eBPF programs. This security intent can cover a wide range of runtime security use cases, including process monitoring, network activity, file access, system integrity, detection of privilege escalation, and enforcement of restrictions on unauthorized operations.

In this post, we'll explain the components of a Tracing Policy, walk through an example, and explore how Tetragon translates a policy into running eBPF programs in the kernel.

## Expressing Security Intent with Tracing Policies

At a high level, a Tracing Policy is how we express security intent with Tetragon. This intent can be focused on visibility, enforcement, or both. For example, the security intent might be to monitor access to a sensitive file such as `/etc/shadow`, detect when a process changes its credentials, or prevent containers from performing certain operations. Tracing Policies translate these intents into the required kernel-level instrumentation and filtering rules needed to achieve the objective.

One key capability of Tracing Policies is in-kernel filtering. Using eBPF, Tetragon can evaluate events against user-defined conditions directly in the kernel, filtering out irrelevant events before they reach userspace. For enforcement use cases, Tetragon can take supported actions directly in the kernel. This allows users to define what security-relevant behavior matters to their environment and how Tetragon should respond, without writing or maintaining eBPF programs.

## Anatomy of a Tracing Policy

Regardless of the deployment environment (Kubernetes, containers, or Linux hosts), Tetragon Tracing Policies are defined in YAML using the Kubernetes Custom Resource format.

Consider the following policy, which monitors file open operations involving `/etc/shadow`, a sensitive Linux file containing password hashes.

![A Tracing Policy annotated with its parts: the fields common to every Kubernetes CRD, the hook point, the selectors, and the action](tracing-policy-anatomy.png)

Like other Kubernetes resources, a Tracing Policy contains the familiar `apiVersion`, `kind`, and `metadata` fields. These identify the API version, resource type, and policy name.

The `spec` field contains the policy's configuration, which consists of three main components:

### Hook points

Hook points specify where Tetragon should observe an operation. In this example, the `lsmhooks` section attaches to the `file_open` Linux Security Module (LSM) hook, which is invoked when a process opens a file. The `args` section specifies which arguments Tetragon should extract. Here, the policy extracts the `struct file` argument, which contains information about the file being opened. Beyond LSM hooks, Tetragon supports other [hook types](https://tetragon.io/docs/concepts/tracing-policy/hooks/), including kprobes, tracepoints, uprobes, and USDT probes.

### Selectors

Selectors determine which events captured by a hook are relevant to the policy. In this example, the `matchArgs` selector checks whether the file path associated with the first argument matches `/etc/shadow`. This ensures that the policy targets `file_open` operations involving that specific path.

Tetragon also supports [selectors](https://tetragon.io/docs/concepts/tracing-policy/selectors/) such as `matchBinaries`, `matchPIDs`, `matchNamespaces`, and `matchCapabilities`. You can combine these to define more specific conditions, such as restricting a policy to a particular process or workload.

### Actions

Actions determine how Tetragon responds when an operation matches the configured selectors. In the example, the `matchActions` section specifies the `Sigkill` action, which sends `SIGKILL` to the matching process, terminating it when it attempts to open `/etc/shadow`. Tetragon also supports other actions, including `Post`, which explicitly emits a matching event, and `Override`, which can cause supported operations to return an error.

## How Tracing Policies Work

When you submit a Tracing Policy to Tetragon, it translates its YAML configuration into eBPF programs and supporting data structures that implement the specified monitoring or enforcement behavior.

This process involves several steps.

### 1. Loading the policy

Tracing Policies can be loaded into Tetragon in different ways, depending on the deployment environment.

In Kubernetes, policies are applied as custom resources using `kubectl`:

```shell
kubectl apply -f my-policy.yaml
```

On standalone Linux hosts, policies can also be loaded using the Tetragon CLI:

```shell
tetra tracingpolicy add policy.yaml
```

Alternatively, Tetragon can load policies at startup using the `--tracing-policy` or `--tracing-policy-dir` configuration options.

### 2. Processing the configuration

Once Tetragon receives a policy, it parses and validates the configuration to determine which hook points, arguments, selectors, and actions are required. Tetragon then creates the corresponding sensors, which manage the eBPF programs and maps needed to implement the policy. Selector conditions are translated into configurations stored in BPF maps, enabling eBPF programs to evaluate them directly in the kernel.

> **Note:** A sensor is an internal Tetragon abstraction that groups the eBPF programs and maps needed for a particular tracing configuration.

### 3. Loading and attaching eBPF programs

Tetragon loads the required eBPF programs into the kernel and attaches them to the hook points defined in the policy. For example, the policy in the previous section attaches to the `file_open` LSM hook. When a process opens a file, the attached eBPF program evaluates the operation against the configured selectors. If the file path matches `/etc/shadow`, Tetragon executes the `Sigkill` action, terminating the matching process. Events can also be exported to userspace for further processing and analysis.

### 4. Managing the policy lifecycle

Once loaded, a Tracing Policy remains active until it is disabled, removed, or the relevant programs are unloaded.

You can inspect loaded policies using `kubectl`:

```shell
kubectl get tracingpolicy
```

Alternatively, using the Tetragon CLI:

```shell
tetra tracingpolicy list
```

Tetragon tracks policy states such as `Loading`, `Enabled`, `PartiallyEnabled`, `LoadError`, `Disabled`, and `Unloading`, which help users understand whether a policy has been successfully loaded and is active.

![How a Tracing Policy flows from kubectl, the tetra CLI, or --tracing-policy into the Tetragon agent, which parses it, builds sensors, and prepares selectors, then loads eBPF programs and BPF maps into the kernel, where events at the hook point are dropped, reported, or enforced](tracing-policy-lifecycle.png)

The key takeaway is that users define their security intent declaratively in YAML, while Tetragon handles the underlying eBPF instrumentation, filtering, and enforcement.

## Explore the Tetragon Tracing Policy Library

Writing Tracing Policies from scratch isn't always necessary. The Tetragon community provides a collection of ready-to-use policies covering common runtime security use cases, which can serve as starting points for creating your own policies. The library includes policies organized into several use case categories:

- **Process monitoring**: covers use cases related to monitoring process lifecycle events and runtime behavior, including process execution, system calls, signals, shared library loading, user-space and kernel function invocations, and other process activities.
- **Network monitoring**: covers use cases related to monitoring network activity, including socket operations, packet transmission, network interfaces, and protocol-specific events.
- **File monitoring**: covers use cases related to monitoring filesystem activity, including file and directory access, file creation and modification, symbolic and hard links, and other filesystem operations.
- **System integrity**: covers use cases related to monitoring privileged system operations and security-sensitive changes that affect the operating system, including filesystem mounts, namespace operations, system time changes, and other critical system resources.
- **Process credentials**: covers use cases related to monitoring changes to process identity and privileges, including user and group IDs, Linux capabilities, and credential modifications.
- **CVEs**: covers use cases related to detecting or mitigating known Common Vulnerabilities and Exposures (CVEs). They show how Tetragon can observe, detect, or enforce protections against specific publicly disclosed security vulnerabilities and exploitation techniques.
- **Others**: policies that do not fit into any of the other defined categories.

Each policy includes a YAML configuration that you can inspect, adapt, and deploy using the methods described earlier. You can explore the examples in the [Tetragon Tracing Policy Library](https://tetragon.io/docs/policy-library/) and refer to the [Tracing Policy documentation](https://tetragon.io/docs/concepts/tracing-policy/) for details on supported hooks, selectors, and actions.

## Conclusion

Tetragon Tracing Policies provide a declarative way to express runtime security intent using Tetragon's monitoring and enforcement capabilities. By combining hook points, selectors, and actions, users can specify which operations to observe, the conditions that matter, and how Tetragon should respond.

## Explore More Tetragon Resources

- Explore the [Tracing Policy Library](https://tetragon.io/docs/policy-library/) to discover and adapt existing policies.
- Read the [Tracing Policy documentation](https://tetragon.io/docs/concepts/tracing-policy/) to learn more about supported hooks, selectors, and actions.
- Join the Tetragon community in the `#tetragon` channel on the [Cilium Slack](https://slack.cilium.io/) to contribute policies, share feedback, and get involved in the project.

<BlogAuthor {...authors.PaulArah} />
