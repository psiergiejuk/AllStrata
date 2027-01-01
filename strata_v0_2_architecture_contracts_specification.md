# STRATA — Full Architecture & Contracts Specification (v0.2)

**Status:** Architectural Baseline v0.2 + Execution & Resource Contracts v0.1  
**Scope:** Fundamental architecture of STRATA OS, layer boundaries, security model, compiler/toolchain integration, and normative contracts for resources, memory, and execution.

## 0. Normative Conventions & Core Invariant

In the contract specification sections of this document, the key words **MUST**, **MUST NOT**, **SHOULD**, and **MAY** are to be interpreted as normative requirements (as in RFC 2119) defining mandatory behavior for STRATA implementations.

### Core Invariant

> **STRATA MUST NEVER confuse resource availability, execution authority, and data ownership.**

*Resource Availability*, *Execution Authority*, and *Data Ownership* are three distinct concepts. They **MUST NOT** be represented by a single state, a single counter, or a single capability.

## 1. Vision & Design Principles

STRATA is designed as a hardware-first computing system built around a layered architecture. Its goal is not to reproduce the structure of conventional operating systems, but to establish a coherent model in which hardware, resources, execution, data, and communication form a unified foundation for local, accelerated (GPU/NPU), and distributed workloads.

### Ten Design Principles

 1. **Hardware-First** — physical hardware capabilities and limitations are first-class design inputs, not details hidden behind leaky abstractions.
 2. **Layer Independence** — lower layers **MUST NOT** depend on higher-layer implementations or policies.
 3. **Explicit Contracts** — every cross-layer interaction is governed by an explicit contract defining operations, ownership, authority, costs, and failure semantics.
 4. **Security by Construction** — security enforcement is built into the foundation and runtime, not attached as an optional subsystem.
 5. **Resource Awareness** — scheduling and data placement account for physical topology, transfer costs, and hardware constraints.
 6. **Native Execution** — native execution without unnecessary abstraction overhead is a first-class system capability.
 7. **Distributed by Design** — local and remote resources belong to one conceptual model while preserving explicit differences in latency, cost, and failure semantics.
 8. **Minimal Complexity** — every layer and abstraction must justify its existence; the Trusted Computing Base (TCB) is kept minimal.
 9. **Predictability** — resource usage, authority lifetimes, and failure handling have defined, deterministic semantics.
10. **Extensibility** — new hardware architectures, accelerators, and higher-level services can be introduced without destabilizing the foundation.

## 2. Layered Architecture (v0.2)

Layers represent **logical responsibility boundaries**, not a mandate to separate every component into an isolated process with costly IPC.

### 2.1 Layer Structure

| Layer | Name | Responsibility |
| ----- | ----- | ----- |
| **4** | **Application & Experience** | Native applications, user environments, interfaces, declarative constraints, and placement hints |
| **3** | **System Services** | Identity, authentication & authorization, networking, routing, discovery, encryption, data & database services, optional multi-domain transactions, high-level device services (display, audio, input) |
| **2** | **System Runtime** | Execution coordination, guarantee-aware scheduling, `MemoryRegion` management, capability enforcement, `Lease` management, single-domain write atomicity |
| **1C** | **Execution Primitives** | **CPU-only contexts:** context creation and switching, address spaces, privilege modes, exception handling |
| **1B** | **Machine Primitives** | Four primitive domains: **Data & Memory**, **Resource**, **Device I/O**, **Communication Primitives** |
| **1A** | **Machine Core** | Machine initialization and boot, interrupts, monotonic clocks, MMU, hardware memory protection, fundamental synchronization barriers |
| **0** | **Physical Hardware** | Physical CPUs, accelerators (GPU/NPU), RAM/VRAM, persistent storage, controllers, and devices |

### 2.2 Dependency Direction & Inversion of Control (IoC)

* **Primary Rule:** Dependencies flow strictly downward (`Higher → Lower`). Within Layer 1, dependencies form a directed acyclic graph (`1C → 1B → 1A`).
* **No Upward Dependencies:** `L1` and `L2` **MUST NOT** invoke `L3` services by name, nor possess knowledge of network protocols, certificates, or identity policies.
* **Resource Registration (IoC):** Higher layers (`L3`) register remote execution targets (`ResourceDescriptor`) and local transport channels (`1B Communication Primitives`) downward into `L2`. `L2` defines the contract; `L3` supplies the implementation and discovery data.

### 2.3 Detailed Foundation Scope (Layer 1)

* **1A · Machine Core:** Boot and initialization, CPU privilege levels, interrupt controllers, monotonic clocks, MMU and hardware page protection, low-level synchronization primitives.
* **1B · Data & Memory Primitives:** Physical and virtual addressing, page mapping and unmapping (including TLB shootdown), fundamental access across memory types (RAM, VRAM, storage).
* **1B · Resource Primitives:** Discovery and reporting of physical resources, topology (NUMA, PCIe), and `HardwareGuaranteeProfile` capabilities without making allocation policy decisions.
* **1B · Device I/O:** Universal device access primitives: MMIO registers, device interrupt routing, DMA control, and IOMMU isolation. *Contains no display, graphics, audio, or UI drivers.*
* **1B · Communication Primitives:** Local lock-free queues and buffers, atomic queue operations, interrupt-backed event signals from `1A`, and handle passing. *Has no knowledge of tasks, processes, schedulers, or networking.*
* **1C · Execution Primitives:** Strictly CPU execution contexts (creation, switching, address spaces, exception handling). GPU/NPU command submission and driver logic operate in higher layers (`L2/L3`) via `1B Device I/O`.

### 2.4 Cross-Layer Mechanisms & Strata Compiler / Toolchain Integration

* **Observability:** Each layer exposes structured state, metrics, and failure diagnostics without imposing a single centralized monitoring model.
* **Recovery:** There is no single universal recovery mechanism; each layer defines which states can be restored, retried, or safely discarded.
* **Strata Compiler & Toolchain Ecosystem:** Unlike conventional operating systems constrained by legacy C/POSIX ABIs, STRATA OS is co-designed with the **Strata compiler and toolchain** (layered nanopass lowering pipeline `Core 8 → Core 0`, unified arena and Perceus-style slab RC memory model, explicit `AoS/SoA` data layouts, zero internal FFI, and `xray` lowering observability). This enables direct, static-to-runtime contract alignment:
  * **Static Effect & Capability Verification:** Because the compiler has no unverified internal FFI, dedicated nanopass stages **SHOULD** statically verify function compliance with the declared `Effect Model` (e.g., rejecting unauthorized I/O or shared-write operations in `Pure` artifacts) and derive required `capabilities` and `atomic_ops`.
  * **Ownership Alignment:** Compiler-level distinction between unique ownership (`rc == 1`, in-place reuse) and shared ownership (`rc > 1`) maps directly onto runtime `ExclusiveWrite` (`PrivateRW`) and immutable `SharedRO` (`Snapshot`) semantics.
  * **Layout-Aware Zero-Copy Transfers:** Explicit `AoS/SoA` memory layouts and arena boundaries map cleanly onto `MemoryRegion` descriptors, preserving alignment required by `SharedAtomic` and enabling zero-copy transfers across CPU, GPU, and remote nodes.
  * **Accelerator Code Generation:** Rather than embedding vendor GPU drivers in `L1`, the lowering pipeline **MAY** target portable accelerator IRs (e.g., SPIR-V, PTX) dispatched by `L2/L3` through `1B Device I/O`.
  * **End-to-End Observability (`xray`):** Compiler lowering diagnostics (`xray`) extend naturally into runtime observability by exposing the exact `ExecutionRequest`, `MemoryRegion`, and `HardwareGuaranteeProfile` contracts emitted for `L2`.

## 3. Security Architecture & Guarantee Profiles

STRATA strictly separates **security enforcement mechanisms** (`L1`, `L2`) from **identity and authorization policies** (`L3`).

### 3.1 Separation of Security Concerns

1. **L1 (Machine Foundation):** Provides hardware-backed isolation primitives (MMU, privilege separation, IOMMU/DMA protection). **MUST NOT** depend on application policies or certificates.
2. **L2 (System Runtime):** Enforces context isolation, `MemoryRegion` mappings, granted `capabilities`, `Lease` lifetimes, and `FencingToken` barriers.
3. **L3 (System Services):** Manages user, application, device, service, and node identities, authentication, authorization policies, capability issuance, and network cryptography.

### 3.2 Six Security Principles

* **Isolation:** Components **MUST NOT** gain unauthorized access to other components, their data, or their resources.
* **Least Authority:** Every context receives only the minimal set of `capabilities` required to perform its work.
* **Integrity:** Protected code, data, and system state **MUST NOT** be modified without authorization.
* **Identity:** Security-sensitive operations **MUST** have a verifiable initiating identity (verified in `L3`).
* **Non-Escalation:** Moving execution to another device or remote node **MUST NOT** increase its permissions.
* **Enforcement:** Higher-layer policies **MUST NOT** disable or bypass fundamental protection mechanisms in `L1/L2`.

### 3.3 Hardware Guarantee Profiles

Every local resource (`1B Resource`) and remote target (`ResourceDescriptor`) **MUST** declare its hardware guarantee profile:

```text
HardwareGuaranteeProfile {
    memory_protection:   None | MPU | MMU
    dma_isolation:       None | IOMMU_Page | IOMMU_PASID
    execution_isolation: None | PrivilegeRings | HardwareEnclave
    crypto_support:      None | Accelerated | HardwareRootOfTrust
    atomic_capabilities: AtomicCapabilityProfile
}

AtomicCapabilityProfile {
    atomic_widths:  Set<u16>        // e.g. {32, 64, 128} (aligned addresses required)
    atomic_ops:     Set<AtomicOp>   // Load, Store, CAS, FetchAdd, Bitwise, MinMax
    atomic_scope:   CPUOnly | CPU_PCIe_CXL | GPULocal | RemoteRDMA
    memory_order:   Relaxed | AcquireRelease | SeqCst
}
```

**Scheduler Rule (`L2`):** Before evaluating performance or placement hints, the scheduler **MUST** filter out all targets whose `HardwareGuaranteeProfile` fails to satisfy the minimum requirements in `ExecutionRequest.guarantee_profile`.

## 4. Normative Specification: Execution & Resource Contracts (v0.1)

### 4.1 Resource Descriptor & Resource Binding

To decouple remote discovery from runtime scheduling, `L2` distinguishes two objects:

* **`ResourceDescriptor`:** A declarative description of a resource or remote target (identifier, type, `HardwareGuaranteeProfile`, estimated communication cost, data locality, and a `1B Communication` transport channel handle). Created by `L3` and registered downward into `L2`.
* **`ResourceBinding`:** An active binding of a descriptor to the `L2` execution mechanism, subject to continuous health and trust state tracking.

#### Invalidation & Local Enforcement of Revocation

| Event | Initiator | Normative Requirement |
| ----- | ----- | ----- |
| **`Stale / Degraded`** | `L2` (transport failure, missed heartbeat) | `L2` **MUST** remove the `ResourceBinding` from the scheduler (no new dispatches), allow existing `Lease`s to expire, and emit a status event to `L3`. |
| **`Revoked`** | `L3 → L2` (trust loss, revoked certificate) | `L2` on the detecting node **MUST** immediately block the `ResourceBinding` and invalidate local transfer capabilities. `L3` initiates revocation propagation. |

> **Local Revocation Rule:** *Revocation MUST be enforced locally, even when remote revocation notification cannot be delivered.*
>
> Remote nodes **MUST** rely on local `Lease` expiration, local trust rules, and `FencingToken` barriers. Upon reconnecting after a network partition, a remote node **MUST** re-verify its authority before resuming operations.

### 4.2 Write-Authority Domain, Domain Epoch Store & WriteAuthorityGrant

Write authority belongs to a logical **Write-Authority Domain**, not unconditionally to an entire physical `MemoryRegion`. A single domain may govern a sub-range of a `MemoryRegion`, a full `MemoryRegion`, or multiple local regions sharing one serialization point.

#### FencingToken & Domain Epoch Store

```text
FencingToken = (authority_epoch: u64, generation: u64)
```

Tokens are compared lexicographically: `(e1, g1) < (e2, g2)` if and only if `e1 < e2`, or (`e1 == e2` and `g1 < g2`).

* Every `Write-Authority Domain` **MUST** have exactly one authoritative **Domain Epoch Store** bound to its commit point:
  * For volatile local domains (local RAM/VRAM): a protected structure in local `L2`.
  * For persistent or distributed domains: a durable storage controller register or an `L3` consensus/quorum store assigned to that domain.
* **Controller Failover & Migration:** A new `Authority Controller` **MUST NOT** issue any `WriteAuthorityGrant` in a new epoch until it has atomically incremented and persisted `min_accepted_epoch` in the domain's `Domain Epoch Store`.

#### Write Authorization Modes & `WriteAuthorityGrant`

```text
WriteAuthorityGrant {
    domain_id:     DomainId
    mode:          ExclusiveWrite | SharedAtomic
    fencing_token: FencingToken
    grant_id:      GrantId
    holder_id:     HolderId
    lease:         Lease
    capabilities:  CapabilitySet
}
```

1. **`ExclusiveWrite`:**
   * At most one active `WriteAuthorityGrant` **MUST** exist at any time.
   * `Lease` expiration, `Abort`, or `Revoked` **MUST** transition the domain through `Fencing` (raising the commit-point barrier) before a new generation may be issued.
2. **`SharedAtomic`:**
   * Multiple concurrent `WriteAuthorityGrant`s **MAY** coexist within the same generation (`fencing_token`), each with a distinct `grant_id` and independent `Lease`.
   * **Hardware-Native Constraint:** `SharedAtomic` **MUST** permit only hardware-native atomic operations on single, aligned values supported by the target's `AtomicCapabilityProfile`. `L2` **MUST NOT** silently emulate multi-word data structure atomicity using hidden locks.
   * **Single-Holder Revocation:** On direct paths (CPU/IOMMU), `L2` **MUST** unmap the revoked holder (`unmap` + TLB shootdown, or IOMMU unmap + `Draining`) without disrupting remaining holders. On mediated/remote paths, the enforcement point **MUST** either maintain a revoked `grant_id` list until lease expiration or enforce a `Fencing` barrier for the entire generation.

#### `Write-Authority Domain` State Machine

```text
[Uninitialized] ──(init)──► [Idle] ◄───────────────────────────────────┐
                              │                                        │
        ┌─────────────────────┴─────────────────────┐                  │
        │ issue(ExclusiveWrite)                     │ issue(SharedAtomic)
        ▼                                           ▼                  │
   [ExclusiveGranted]                      [SharedAtomicActive]        │
        │ (1 grant, 1 lease)                │ (N grants, N leases,     │
        │                                   │  shared fencing_token)   │
        ├──(stage)──► [Staged]              │                          │
        │                │                  ├──(all grants released)───┤
        ├──(commit ok)───┴──────────────────┤                          │
        │                                   │                          │
        ├──(abort / lease exp / revoked)    ├──(generation fence /     │
        ▼                                   │   unisolatable revoke)   │
    [Fencing] ◄─────────────────────────────┘                          │
        │ (commit point raises min_accepted_token)                     │
        └──────────────────────────────────────────────────────────────┘

(controller crash / migration from any active state)
   ──► [Recovering] ──(Domain Epoch Store persists epoch+=1)──► [Idle]
             │
             └──(unrecoverable domain state)──► [Quarantined] ──► [Retired]
```

### 4.3 Multi-Dimensional `MemoryRegion` Model

`MemoryRegion` **MUST NOT** be modeled as a single flat state machine. Its state is defined by four orthogonal dimensions:

| Dimension | Valid States | Meaning |
| ----- | ----- | ----- |
| **Lifecycle** | `Allocated`, `Active`, `Releasing`, `Released` | Allocation lifecycle and `region_id` identity |
| **Access Mode** | `PrivateRW`, `SharedRO`, `SharedAtomic` | Data access semantics |
| **Device Binding** | `Unbound`, `Bound`, `Draining` | Hardware IOMMU / DMA mapping state |
| **Integrity** | `Valid`, `Poisoned` | Data integrity state |

#### Cross-Dimensional Normative Invariants

1. **Irreversibility of `Released`:** Transitioning `Releasing → Released` **MUST** require `Device Binding == Unbound`, removal of all CPU mappings (including TLB shootdown), and zero active `Snapshot` references. Once `Released`, a `region_id` **MUST NOT** be reused.
2. **Containment of `Poisoned`:** If a hardware fault (ECC), interrupted DMA transfer, or unbuffered write failure compromises integrity, `Integrity` **MUST** transition to `Poisoned`. `Poisoned` **MUST** immediately block all new reads, writes, and device bindings. A region **MUST NOT** silently return to `Valid`; recovery requires `Device Binding == Unbound` and an explicit `scrub / recover` operation from `L2/L3`, or transition to `Releasing → Released`.
3. **DMA/IOMMU Safety:** Changing `Access Mode` while `Device Binding == Bound` **MUST NOT** occur without first completing `Draining → Unbound` or performing an atomic IOMMU permission reconfiguration.
4. **Snapshot Immutability:** A `SharedRO` region pinned to a `Snapshot(v)` **MUST NOT** transition to `PrivateRW` or `SharedAtomic` while any snapshot reference remains active.
5. **Write-Domain Coupling:** `PrivateRW` **MUST** be backed by an active `ExclusiveWrite` grant; `SharedAtomic` **MUST** be backed by at least one active `SharedAtomic` grant in the domain's current generation.

### 4.4 Lease, Fencing & Commit Point Rule

* **Monotonic Clock:** `Lease` expiration **MUST** be tracked exclusively using local monotonic clocks (never wall-clock time). Expiration instructs the executor to abort and release local resources, but **MUST NOT** be treated as proof that remote side effects have ceased.
* **Atomic Commit Point Rule:** For every `Commit(token, request_id, payload)` request, the commit point **MUST** atomically execute:
  1. If `request_id` is present in the committed-request window → return `AlreadyCommitted` without re-applying the write.
  2. If `token < min_accepted_token` or `token.epoch < min_accepted_epoch` → reject with `StaleToken` (hard failure, never `Uncertain`).
  3. Otherwise, advance `min_accepted_token` (as required by the domain mode), atomically apply the change within the domain, record `request_id`, and return `Committed`.

### 4.5 Effect Model, Input Consistency & Failure Semantics

STRATA separates **what side effects an operation can produce** from **what input guarantees it requires for safe retry**.

#### Effect Model

| Mode | Enforcement (`L2` / `L3` / Strata Toolchain) | `L2` Behavior on `Uncertain` |
| ----- | ----- | ----- |
| **`Pure`** | Statically verified by Strata compiler nanopass + enforced by capability absence (`ReadOnly` inputs, private output buffer, zero `Device I/O` or shared-write capabilities). | Safe to auto-retry **only if** `Input Consistency` guarantees deterministic input (e.g., `Snapshot(v)`) or policy explicitly permits non-deterministic retry. |
| **`Idempotent`** | Enforced at the write boundary via `fencing_token` overwrite or `(request_id, operation_hash)` deduplication. | May auto-retry with a new `attempt_id` and updated `fencing_token` (or same `request_id`). |
| **`Transactional`** | Writes go to an isolated `Staging` buffer; atomic commit within a **single `Write-Authority Domain`** requires a valid `fencing_token`. | Must fence/invalidate the previous generation before launching a retry. |
| **`NonRepeatable`** | Default mode whenever raw `Device I/O`, unmediated external channels, or irreversible side effects are permitted. | **MUST NOT** auto-retry. `L2` escalates `Uncertain` to `L3/L4`. |

#### Input Consistency

* **`Snapshot(version)`:** Inputs are pinned to an immutable version; retries observe identical input data.
* **`Linearizable`:** Reads must reflect the latest committed state in real-time order.
* **`BestEffort`:** No freshness or cross-retry stability guarantee.

#### Explicit Execution Outcomes

Every execution attempt **MUST** terminate in one of four explicit outcomes:

1. **`Done`** — execution completed and its output/commit is confirmed.
2. **`Failed`** — execution deterministically failed without committing conflicting side effects (e.g., `StaleToken`, validation error).
3. **`Unavailable`** — execution could not be dispatched or accepted by the target (no side effects occurred).
4. **`Uncertain`** — execution was dispatched, but the outcome cannot be confirmed (e.g., network partition, target crash).

### 4.6 `ExecutionRequest` Contract

Logical structure of an execution request (wire representations may vary by layer; artifacts emitted by the Strata toolchain **SHOULD** pre-populate `effect_model`, `data_regions` layout constraints, and required `atomic_ops`):

```text
ExecutionRequest {
    request_id:        RequestId            // Stable across retries (deduplication & correlation)
    attempt_id:        AttemptId            // Unique per execution attempt (staging & diagnostics)
    operation:         OperationRef         // Code artifact / entry point to execute
    data_regions:      List<DataRegionAccess>
    constraints:       ResourceConstraints  // Hardware, memory, and latency requirements
    guarantee_profile: HardwareGuaranteeProfile
    effect_model:      Pure | Idempotent | Transactional | NonRepeatable
    input_consistency: Snapshot(v) | Linearizable | BestEffort
    lease:             LeaseSpec            // Requested execution lifetime
    placement_hints:   PlacementHints       // Locality and transfer preferences
    capabilities:      CapabilitySet        // Granted execution and resource authorities
}

DataRegionAccess {
    region_id:               RegionId
    access_mode:             ReadOnly | ReadWrite | Atomic
    consistency_requirement: Snapshot(v) | Linearizable | BestEffort
    write_authority:         Option<WriteAuthorityGrant>  // Required for ReadWrite / Atomic
}
```

### 4.7 Atomicity Boundary & Multi-Domain Transactions

* **STRATA Core Guarantee (`L1–L2`):** Atomicity is strictly scoped to a **single `Write-Authority Domain`**. `L2` provides three foundational primitives:
  1. `Fenced Commit` (single-domain atomic commit with `FencingToken` and `request_id` deduplication),
  2. `Stage / Commit` (isolated staging buffers held in `Prepared` state within a `Lease`),
  3. `Snapshot` (immutable `SharedRO` input pinning).
* **Multi-Domain Transactions (`L3`):** Protocols such as **2PC**, **Saga**, **MVCC**, or **CRDT** are **optional, interchangeable `L3` System Services**, never mandatory components of STRATA Core. Each `L3` transaction service **MUST** explicitly declare its own failure and isolation semantics.

## 5. Reference Scenario Verification (`CPU → GPU → Remote`)

The v0.2 architecture has been verified against an end-to-end heterogeneous workload without introducing cyclic dependencies:

1. **Authority Issuance (`L4 → L3 → L2`):** `L3` authenticates the application and issues scoped `capabilities` and `WriteAuthorityGrant`s downward into `L2`. `L1` never sees identities or policies.
2. **Placement & Scheduling (`L2 → 1B`):** `L3` registers remote nodes downward into `L2` as `ResourceDescriptor`s. `L2` filters all candidates by `HardwareGuaranteeProfile` first, then selects CPU, local GPU, or a remote node based on load and data transfer cost.
3. **Data Movement:** Local GPU transfers use `1B Device I/O` with IOMMU pinned exclusively to the target `MemoryRegion`. Remote transfers pass a zero-copy `MemoryRegion` handle and scoped capability via a `1B Communication` channel to an `L3` transport service, which handles encryption and networking.
4. **Remote Enforcement & Partition Recovery:** On a remote node, `L3` verifies delegation and `Non-Escalation`, then submits local capabilities downward to `L2`. If the remote node becomes unreachable, `L3` reports `Unavailable` or `Uncertain` to `L2`; `Lease` expiration aborts the remote context, and `FencingToken` at the commit point guarantees that stale/zombie writes are rejected as `StaleToken`.