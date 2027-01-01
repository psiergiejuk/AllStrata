# STRATA — Full Architecture, Security, Storage & Contracts Specification (v0.2)

**Status:** Architectural Baseline v0.2 + Execution & Resource Contracts v0.1 + Storage & Identity Extensions + Agile Vertical Slice Plan

**Scope:** Fundamental architecture of STRATA OS, layer boundaries, rootless security model, AI-resilient hardening, hardware USB authentication & session hotswap, filesystem-less raw storage & native database engine, Strata compiler/PTX toolchain integration, normative resource/execution contracts, monorepo structure, and Agile TDD vertical-slice implementation plan.

## 0. Normative Conventions & Core Invariant

In the contract specification sections of this document, the key words **MUST**, **MUST NOT**, **SHOULD**, and **MAY** are to be interpreted as normative requirements (as in RFC 2119) defining mandatory behavior for STRATA implementations.

### Core Invariant

> **STRATA MUST NEVER confuse resource availability, execution authority, and data ownership.**

*Resource Availability*, *Execution Authority*, and *Data Ownership* are three distinct concepts. They **MUST NOT** be represented by a single state, a single counter, or a single capability.

## 1. Vision & Design Principles

STRATA is designed as a hardware-first computing system built around a layered architecture. Its goal is not to reproduce the structure of conventional operating systems, but to establish a coherent model in which hardware, resources, execution, data, storage, and communication form a unified foundation for local, accelerated (GPU/NPU), and distributed workloads.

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
| **4** | **Application & Experience** | Native applications, user environments, workspace roaming UI, declarative constraints, and placement hints | 
| **3** | **System Services** | Identity & hardware USB auth, authorization, networking, routing, discovery, encryption, Query & Projection Layer (native DB queries, Live Queries, optional `/dir/file` path views), optional multi-domain transactions, high-level device services (display, audio, input) | 
| **2** | **System Runtime** | Execution coordination, guarantee-aware scheduling, `MemoryRegion` management, capability enforcement, `Lease` management, single-domain write atomicity, probing circuit breakers, Raw Storage Engine boundary | 
| **1C** | **Execution Primitives** | **CPU-only contexts:** context creation and switching, address spaces, privilege modes, exception handling, hardware CFI / shadow stack support | 
| **1B** | **Machine Primitives** | Four primitive domains: **Data & Memory**, **Resource**, **Device I/O**, **Communication Primitives** | 
| **1A** | **Machine Core** | Machine initialization and boot, interrupts, monotonic clocks, MMU, hardware memory protection, fundamental synchronization barriers | 
| **0** | **Physical Hardware** | Physical CPUs, accelerators (GPU/NPU), RAM/VRAM, raw NVMe/FDP/ZNS storage, Secure Element USB keys, controllers, and devices | 

### 2.2 Dependency Direction & Inversion of Control (IoC)

* **Primary Rule:** Dependencies flow strictly downward (`Higher → Lower`). Within Layer 1, dependencies form a directed acyclic graph (`1C → 1B → 1A`).

* **No Upward Dependencies:** `L1` and `L2` **MUST NOT** invoke `L3` services by name, nor possess knowledge of network protocols, certificates, or identity policies.

* **Resource Registration (IoC):** Higher layers (`L3`) register remote execution targets (`ResourceDescriptor`) and local transport channels (`1B Communication Primitives`) downward into `L2`. `L2` defines the contract; `L3` supplies the implementation and discovery data.

### 2.3 Detailed Foundation Scope (Layer 1)

* **1A · Machine Core:** Boot and initialization, CPU privilege levels, interrupt controllers, monotonic clocks, MMU and hardware page protection, low-level synchronization primitives.

* **1B · Data & Memory Primitives:** Physical and virtual addressing, page mapping and unmapping (including TLB shootdown), mandatory memory scrubbing, fundamental access across memory types (RAM, VRAM, storage).

* **1B · Resource Primitives:** Discovery and reporting of physical resources, topology (NUMA, PCIe), `HardwareGuaranteeProfile`, and `StorageCapabilityProfile` without making allocation policy decisions.

* **1B · Device I/O:** Universal device access primitives: MMIO registers, device interrupt routing, raw NVMe submission/completion queues, USB transport channels, DMA control, and IOMMU isolation. *Contains no display, graphics, audio, UI, or POSIX VFS drivers.*

* **1B · Communication Primitives:** Local lock-free queues and buffers, atomic queue operations, interrupt-backed event signals from `1A`, append-only telemetry rings, and handle passing. *Has no knowledge of tasks, processes, schedulers, or networking.*

* **1C · Execution Primitives:** Strictly CPU execution contexts (creation, switching, address spaces, exception handling). GPU/NPU command submission and driver logic operate in higher layers (`L2/L3`) via `1B Device I/O`.

### 2.4 Strata Compiler, Toolchain & Multi-Target GPU Integration

Unlike conventional operating systems constrained by legacy C/POSIX ABIs, STRATA OS is co-designed with—and implemented in—the existing **Strata compiler and toolchain** (layered nanopass lowering pipeline `Core 8 → Core 0`, unified arena and Perceus-style slab RC memory model, explicit `AoS/SoA` data layouts, zero internal FFI, `xray` lowering observability, and an **existing PTX code generator**).

* **Multi-Target Artifacts (CPU + GPU):** A single verified Strata artifact can bundle both native CPU code (`Core 0`) and GPU kernels (`PTX`, with future `SPIR-V` support for Vulkan devices) generated from the same IR, allowing the `L2` scheduler to dispatch workloads across CPU, simulated/local GPU, or remote nodes seamlessly.

* **Static Effect & Capability Verification:** Dedicated nanopass stages **SHOULD** statically verify function compliance with the declared `Effect Model` (e.g., rejecting unauthorized I/O or shared-write operations in `Pure` artifacts) and derive required `capabilities` and `atomic_ops`.

* **Ownership Alignment:** Compiler-level distinction between unique ownership (`rc == 1`, in-place reuse) and shared ownership (`rc > 1`) maps directly onto runtime `ExclusiveWrite` (`PrivateRW`) and immutable `SharedRO` (`Snapshot`) semantics.

* **Layout-Aware Zero-Copy Transfers & GPU Memory Model:** Explicit `AoS/SoA` layouts map cleanly onto `MemoryRegion` descriptors for coalesced GPU access (`DeviceBound`) and zero-copy P2P DMA from NVMe to VRAM. GPU memory scopes (e.g., PTX `.gpu`, `.sys`) and orderings (`.relaxed`, `.acq_rel`) map directly onto `AtomicCapabilityProfile`.

* **Three-Stage GPU Execution Path:**

  * *Development Simulator (`SimGPU` in `l1_sim`):* Enables fast, deterministic TDD and fault injection (`DeviceBound → Draining → Unbound`, `SoA` alignment, DMA `Poisoned`) on standard developer hardware without requiring a local NVIDIA GPU.

  * *Hosted Hardware Bindings:* An isolated `L2/L3` binding loads Strata-generated PTX via the **CUDA Driver API** (on NVIDIA hosts/remote nodes) or SPIR-V via **Vulkan Compute** (on Intel/AMD GPUs) without changing `L2` contracts.

  * *Bare-Metal STRATA OS:* Requires a PTX/SPIR-V-to-native-ISA lowering stage and an isolated `L2/L3` driver managing GPU command queues and firmware via `1B Device I/O`.

* **End-to-End Observability (`xray`):** Compiler lowering diagnostics (`xray`) extend into runtime observability by exposing the exact `ExecutionRequest`, `MemoryRegion`, and `HardwareGuaranteeProfile` contracts emitted for `L2`.

## 3. Security Architecture, Rootless Model & AI-Resilient Hardening

STRATA strictly separates **security enforcement mechanisms** (`L1`, `L2`) from **identity and authorization policies** (`L3`).

### 3.1 Separation of Security Concerns

1. **L1 (Machine Foundation):** Provides hardware-backed isolation primitives (MMU, privilege separation, IOMMU/DMA protection, mandatory scrubbing). **MUST NOT** depend on application policies or certificates.

2. **L2 (System Runtime):** Enforces context isolation, `MemoryRegion` mappings, granted `capabilities`, `Lease` lifetimes, `FencingToken` barriers, and probing circuit breakers.

3. **L3 (System Services):** Manages user, application, device, service, and node identities, hardware USB authentication, authorization policies, capability issuance, remote attestation, and network cryptography.

### 3.2 Six Security Principles

* **Isolation:** Components **MUST NOT** gain unauthorized access to other components, their data, or their resources.

* **Least Authority:** Every context receives only the minimal set of `capabilities` required to perform its work.

* **Integrity:** Protected code, data, and system state **MUST NOT** be modified without authorization.

* **Identity:** Security-sensitive operations **MUST** have a verifiable initiating identity (verified in `L3`).

* **Non-Escalation:** Moving execution to another device or remote node **MUST NOT** increase its permissions.

* **Enforcement:** Higher-layer policies **MUST NOT** disable or bypass fundamental protection mechanisms in `L1/L2`.

### 3.3 Rootless Administration & Bootstrapping

STRATA **MUST NOT** implement a global superuser (`root` / `SYSTEM`) with ambient authority over the entire machine.

* **One-Time Bootstrapping (`Init`):** At machine startup, `1A Machine Core` hands initial hardware capabilities to a minimal bootstrap component (`Init`). `Init` partitions these into narrow, disjoint capabilities (e.g., NIC `Device I/O` to the network service, raw NVMe queues exclusively to the Raw Storage Engine, read-only telemetry to diagnostics), launches `L2` and core `L3` services, and then **destroys its root capability and terminates**.

* **Role-Based System Management:** Administrative actions are split into isolated roles (e.g., terminating an `ExecutionRequest` or issuing `Revoked` does not grant read access to its `MemoryRegion`).

* **Foundation Updates:** Modifying `L1/L2` or root trust policies is performed via cryptographically signed A/B images verified at boot (TPM / owner key) or a dedicated recovery mode, never via runtime privilege escalation.

### 3.4 AI-Resilient Security Hardening

To counter automated, AI-assisted vulnerability discovery, exploit synthesis, and rapid probing, STRATA embeds deterministic hardening mechanisms directly into `L1–L3` and the toolchain boundary (without placing non-deterministic ML models inside the TCB):

1. **Proof-Carrying `Core 0` Verifier (Toolchain / `L2`):** A small, independent verifier—implemented outside the Strata compiler codebase to prevent common-cause TCB bugs—checks type safety, `Pure` effect constraints, stack bounds, and signatures at artifact load time.

2. **Capability-Gated High-Resolution Timers (`L1A / L2`):** To mitigate statistical side-channel oracles (cache, `SharedAtomic`, Spectre), execution contexts (especially `Pure`) **MUST NOT** access high-resolution CPU cycle counters (`RDTSC`/`CNTVCT`) without an explicit timing capability; by default they receive coarse or jittered time.

3. **L2 Fault & Probing Circuit Breakers (`L2`):** `L2` tracks deterministic anomaly budgets per context and per `WriteAuthorityGrant` (`StaleToken` rejections, invalid capability attempts, page faults, `Lease` violations). Exceeding a threshold **MUST** automatically trigger `Revoked` and `Fencing`.

4. **Hardware CFI, Shadow Stack & Per-Node Diversification (`1C / Core 0`):** `1C` enforces separate MMU-protected shadow stacks and hardware CFI (PAC/CET where available); the loader diversifies memory layout per node so an exploit synthesized for Node A does not transfer automatically to Node B.

5. **Cryptographic Remote Attestation (`L3 → L2`):** Before registering a remote `ResourceBinding`, `L3` **SHOULD** verify hardware attestation (TPM/TEE, `L1/L2` image hash, IOMMU state). Unattested nodes are downgraded to the lowest trust profile.

6. **Mandatory Scrubbing (`1B Memory`):** Transitions `Releasing → Released` and `DeviceBound → Draining → Unbound` (including CPU registers and VRAM buffers after GPU kernels) **MUST** zero memory before reuse.

7. **Tamper-Evident Observability (`1B / L2`):** Security events (`Revoked`, `StaleToken` spikes, `Poisoned`, circuit-breaker trips) are written to an append-only ring in `1B` that no `L4` application or standard `L3` service can erase.

8. **Ephemeral Execution Contexts (`L2`):** Sensitive workloads **MAY** run in single-request ephemeral contexts that destroy and scrub all temporary `MemoryRegion`s immediately upon completion, denying persistent footholds for reconnaissance.

### 3.5 Hardware USB Authentication (Identity Ratchet) & Session Hotswap

Because STRATA decouples identity (`L3`), data ownership (`Write-Authority Domain`), and physical execution (`L1/L2`), machines act as interchangeable terminals and compute pools rather than isolated silos.

#### Hardware USB Identity Ratchet

Passive read-only USB storage **MUST NOT** be used for authentication (an untrusted host can copy static credentials instantly). Instead, STRATA uses an active cryptographic USB token (Secure Element / FIDO2 / microcontroller + Secure Element) built on standard primitives (Ed25519 + HKDF + monotonic hardware counter):

* **Two-Tier Secret Model:**

  1. **Static `Root Anchor`:** Never leaves the Secure Element; allows any node (even offline) to verify token authenticity.

  2. **Rotating Ratchet (`auth_gen` + `ratchet_secret`):** On every login, the chip irreversibly increments `auth_gen += 1`, derives a one-time session key bound to the host's `challenge` and `HardwareGuaranteeProfile`, and overwrites `ratchet_secret = HKDF(ratchet_secret)` (providing **forward secrecy**).

* **Identity Fencing & Clone Detection:** `L3` verifies that `auth_gen > last_seen_auth_gen` (tolerating skipped counters from interrupted logins or offline use). Detecting a replayed or forked `auth_gen` immediately triggers global `Revoked` for that USB token, requiring fallback to a physical **backup recovery key**.

* **Three-Tier Authority Thresholds (Preventing USB-as-Root):**

  * *Tier 1 (USB Presence):* Unlock `L4` UI, `SharedRO` browsing, and `Pure` tasks.

  * *Tier 2 (USB + PIN):* `ExclusiveWrite` grants for daily domains and remote GPU/cluster dispatch.

  * *Tier 3 (USB + PIN + Physical Button Touch + High `HardwareGuaranteeProfile`):* Critical operations (signing `L1/L2` updates, modifying `Domain Epoch Store` policies, root key operations).

* **Instant Unplug Revocation:** Physical USB removal detected by `1B Device I/O` **MAY** immediately trigger `L3 → L2` local `Revoked`, unmapping sensitive `MemoryRegion`s, scrubbing ephemeral contexts, and halting local `Lease` renewals while allowing already-committed remote `Pure` jobs to finish.

#### Multi-Device Session Hotswap & `L4` Workspace Roaming

* **Session & Domain Hotswap:** Logging into Machine B via `L3` issues fresh `WriteAuthorityGrant`s and increments `authority_epoch` in the `Domain Epoch Store`. If a sleeping Machine A later wakes and attempts to commit stale buffers, the commit point deterministically rejects them as `StaleToken`.

* **`L4` Workspace Roaming (No Live CPU/GPU Migration):** Heavy workloads (e.g., GPU kernels on Machine A) continue running undisturbed while Machine B takes over only control, observation, and output-collection capabilities. STRATA intentionally avoids brittle live CPU/GPU register migration across heterogeneous hardware; for `Pure + Snapshot` workloads, expiring the old `Lease` and re-dispatching is preferred.

* **Honest Physical Boundaries:** Offline uncommitted data on a powered-off machine reports `Unavailable` (alongside the last shared `Snapshot`); machines with a lower `HardwareGuaranteeProfile` automatically receive restricted capabilities per `Non-Escalation`.

### 3.6 Hardware Guarantee Profiles

Every local resource (`1B Resource`) and remote target (`ResourceDescriptor`) **MUST** declare its hardware guarantee profile:

```
HardwareGuaranteeProfile {
    memory_protection:   None | MPU | MMU
    dma_isolation:       None | IOMMU_Page | IOMMU_PASID
    execution_isolation: None | PrivilegeRings | HardwareEnclave
    crypto_support:      None | Accelerated | HardwareRootOfTrust
    attestation_level:   None | Software | HardwareTPM_TEE
    atomic_capabilities: AtomicCapabilityProfile
}

AtomicCapabilityProfile {
    atomic_widths:  Set<u16>        // e.g. {32, 64, 128} (aligned addresses required)
    atomic_ops:     Set<AtomicOp>   // Load, Store, CAS, FetchAdd, Bitwise, MinMax
    atomic_scope:   CPUOnly | CPU_PCIe_CXL | GPULocal | RemoteRDMA
    memory_order:   Relaxed | AcquireRelease | SeqCst
}

StorageCapabilityProfile {
    placement_mode:        BlockNVMe | FDP | ZNS
    min_write_granularity: usize    // e.g., 4 KB or 16 KB NAND page size
    zone_or_reclaim_size:  Option<usize>
    hw_queue_isolation:    bool     // SR-IOV / hardware-isolated NVMe namespaces
    p2p_dma_capable:       bool     // Direct NVMe <-> GPU VRAM transfer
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
| **`Revoked`** | `L3 → L2` (trust loss, USB unplug, revoked certificate) or `L2` (probing circuit breaker) | `L2` on the detecting node **MUST** immediately block the `ResourceBinding` and invalidate local transfer capabilities. `L3` initiates revocation propagation. | 

> **Local Revocation Rule:** *Revocation MUST be enforced locally, even when remote revocation notification cannot be delivered.*
>
> Remote nodes **MUST** rely on local `Lease` expiration, local trust rules, and `FencingToken` barriers. Upon reconnecting after a network partition, a remote node **MUST** re-verify its authority before resuming operations.

### 4.2 Write-Authority Domain, Domain Epoch Store & WriteAuthorityGrant

Write authority belongs to a logical **Write-Authority Domain**, not unconditionally to an entire physical `MemoryRegion`. A single domain may govern a sub-range of a `MemoryRegion`, a full `MemoryRegion`, or multiple local regions sharing one serialization point.

#### FencingToken & Domain Epoch Store

```
FencingToken = (authority_epoch: u64, generation: u64)
```

Tokens are compared lexicographically: `(e1, g1) < (e2, g2)` if and only if `e1 < e2`, or (`e1 == e2` and `g1 < g2`).

* Every `Write-Authority Domain` **MUST** have exactly one authoritative **Domain Epoch Store** bound to its commit point:

  * For volatile local domains (local RAM/VRAM): a protected structure in local `L2`.

  * For persistent or distributed domains: a durable storage controller register / superblock or an `L3` consensus/quorum store assigned to that domain.

* **Controller Failover & Migration:** A new `Authority Controller` **MUST NOT** issue any `WriteAuthorityGrant` in a new epoch until it has atomically incremented and persisted `min_accepted_epoch` in the domain's `Domain Epoch Store`.

#### Write Authorization Modes & `WriteAuthorityGrant`

```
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

```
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

1. **Irreversibility of `Released`:** Transitioning `Releasing → Released` **MUST** require `Device Binding == Unbound`, removal of all CPU mappings (including TLB shootdown), mandatory memory scrubbing, and zero active `Snapshot` references. Once `Released`, a `region_id` **MUST NOT** be reused.

2. **Containment of `Poisoned`:** If a hardware fault (ECC), interrupted DMA transfer, bit-rot (16 KB Merkle mismatch), or unbuffered write failure compromises integrity, `Integrity` **MUST** transition to `Poisoned`. `Poisoned` **MUST** immediately block all new reads, writes, and device bindings for the affected region/slice. A region **MUST NOT** silently return to `Valid`; recovery requires `Device Binding == Unbound` and an explicit `scrub / recover` operation from `L2/L3`, or transition to `Releasing → Released`.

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
| **`Pure`** | Statically verified by Strata compiler nanopass + independent `Core 0` verifier + enforced by capability absence (`ReadOnly` inputs, private output buffer, zero `Device I/O` or shared-write capabilities). | Safe to auto-retry **only if** `Input Consistency` guarantees deterministic input (e.g., `Snapshot(v)`) or policy explicitly permits non-deterministic retry. | 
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

```
ExecutionRequest {
    request_id:        RequestId            // Stable across retries (deduplication & correlation)
    attempt_id:        AttemptId            // Unique per execution attempt (staging & diagnostics)
    operation:         OperationRef         // Multi-target artifact (Core 0 CPU / PTX / SPIR-V)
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

## 5. Hardware-Aligned Raw Storage & Native Database Architecture

STRATA **eliminates the legacy POSIX Virtual File System (VFS)** from `L1` and `L2`. Instead of stacking a database on top of a traditional filesystem (causing double-buffering, `page cache` contention, and *log-on-log* write amplification), STRATA operates a **filesystem-less, dual-track Raw Storage Engine** directly over raw NVMe/FDP/ZNS queues.

### 5.1 Direct Hardware Alignment (NVMe, FDP, ZNS) & Control/Data Separation

* **Hardware Adaptation:** Using `StorageCapabilityProfile` reported by `1B Resource`:

  * **ZNS (Zoned Namespaces):** Maps `Staging → Fenced Commit` and immutable `Snapshot`s 1:1 onto append-only erase zones, eliminating FTL *log-on-log* overhead.

  * **FDP (Flexible Data Placement):** Tags writes per `Write-Authority Domain` / lifetime so the drive groups co-aged data physically without exposing raw NAND ECC/wear-leveling to the OS.

  * **Standard `BlockNVMe`:** Issues aligned sequential writes directly from `MemoryRegion`s (zero-copy DMA) with explicit `Deallocate`, bypassing VFS and `page cache`.

* **Control Plane vs. Data Plane:** Applications (`L4`) and query services (`L3`) **MUST NOT** receive raw NVMe queue access (which would bypass `Write-Authority Domain` isolation). The small, isolated **Raw Storage Engine** validates `WriteAuthorityGrant` and `FencingToken` on the control plane, then programs **zero-copy DMA** (or **P2P DMA** directly between NVMe and GPU VRAM via `DeviceBound` + IOMMU) on the data plane. Where hardware supports SR-IOV / isolated NVMe namespaces, `L2` **MAY** bind dedicated queue pairs directly to isolated domains.

### 5.2 Bootstrapping & Dual-Track Raw Disk Layout

To prevent chicken-and-egg boot failures, TCB bloat, and LSM *compaction kill* on large datasets, raw storage is strictly partitioned:

1. **Signed Raw A/B Boot Partition (LBA 0):** Holds the immutable, cryptographically signed `L1 + L2 + Raw Storage Engine` image. Booting and recovery **MUST NOT** depend on `L3` query engines or secondary indexes.

2. **Small-TCB Raw Storage Engine (`L2/L3` Boundary):** The sole holder of raw NVMe capabilities. Enforces `domain_id`, `FencingToken`, `Domain Epoch Store` persistence, and 16 KB Merkle verification. Contains zero SQL/query parsers and executes zero user code.

3. **Dual-Track Data Placement:**

   * **Track 1 — Hot Metadata & OLTP Zones (KV / LSM):** Dedicated append-only zones for small records, OLTP delta logs, typed attributes, and index entries within `ExclusiveWrite` domains.

   * **Track 2 — Raw Aligned Extents (Blobs & `SoA`):** Large objects and columnar `SoA` tables bypass LSM compaction completely, landing directly as contiguous, page-aligned extents referenced by lightweight pointers (`ExtentRef`) in Track 1.

### 5.3 Object Representation (16 KB Out-of-Band Merkle & `Zone Commit Footer`)

Inline headers **MUST NOT** be embedded inside 16 KB data payloads, as doing so breaks page alignment, zero-copy MMU mapping, and P2P DMA to GPU VRAM. Instead, STRATA stores pure aligned payloads with **out-of-band** verification metadata and adaptive granularity:

* **Adaptive Granularity:**

  * *Small objects (`< 4 KB`):* Inlined directly into the manifest or packed into sequential slabs.

  * *Standard objects (`4 KB – few MB`):* Page-aligned **16 KB – 64 KB** content-addressed chunks for deduplication, Copy-on-Write, and incremental backup.

  * *Large datasets & `SoA` arrays (`> few MB`):* Physically contiguous extents (e.g., 4–16 MB on ZNS/FDP) for maximum P2P DMA throughput, **hashed in an out-of-band Merkle tree every 16 KB – 64 KB**.

```
ObjectSnapshot {
    object_id:     UUID
    domain_id:     WriteAuthorityDomainId
    fencing_token: (authority_epoch, generation)   // Deterministic crash ordering
    parent_hash:   Option<Hash>                    // Immutable version history
    total_size:    u64
    layout_hint:   RawBytes | SoA(schema_hash)     // Compiler-known CPU/GPU layout
    root_hash:     Hash                            // Out-of-band 16 KB Merkle root
    extents:       [ExtentRef { offset, len, placement_id, merkle_subtree }]
}
```

* **`Zone Commit Footer` (fsck-Free Recovery):** Every committed batch or ZNS zone terminates with a self-describing `Zone Commit Footer` (`domain_id`, `object_id`, `fencing_token`, 16 KB hashes). Uncommitted writes interrupted by power loss lack a valid footer and are ignored; even total loss of Track 1 indexes can be deterministically rebuilt by linearly scanning zone footers.

* **Incremental Backup & Precise `Poisoned` Containment:** Comparing `root_hash` trees across nodes transfers only changed 16 KB slices during backup or Session Hotswap. If NAND bit-rot corrupts a single 16 KB page, only that slice transitions to `Integrity = Poisoned` and can be healed individually from a replica without discarding the whole object.

### 5.4 `L3` Query & Projection Layer (Gradual Schema & Optional Paths)

Operating strictly above the Raw Storage Engine with scoped `capabilities` (never raw disk access), `L3` provides unified database and file-like projections over the same `ObjectSnapshot` foundation:

* **Gradual Schema (Avoiding Rigid Schema Lock-In):**

  * *Level 0 (Universal):* System metadata (`object_id`, `domain_id`, `fencing_token`, `root_hash`, `layout_hint`).

  * *Level 1 (BeFS-Style Typed Attributes & Live Queries):* Lightweight, transactionally indexed key-value attributes updated atomically in the same `Fenced Commit` as the object payload. Dynamic "folders" are saved **Live Queries** over attributes (while heavy full-text or AI vector indexing runs asynchronously in `L3` to avoid slowing down commits).

  * *Level 2 (Full `SoA` Schema):* Columnar tables known to the Strata compiler, enabling zero-serialization, compiled **`Pure` (CPU / GPU)** queries dispatched directly to the storage node.

* **Optional Path View (`/dir/file`):** Traditional hierarchical directories for developer tools and compatibility are implemented purely as an `L3/L4` projection table (`parent_id → name → object_id`), never as a kernel VFS primitive.

## 6. Reference Scenario Verification (`CPU → GPU → Remote`)

The v0.2 architecture has been verified against an end-to-end heterogeneous workload without introducing cyclic dependencies:

1. **Authority Issuance (`L4 → L3 → L2`):** `L3` authenticates the user/application (e.g., via Hardware USB Identity Ratchet) and issues scoped `capabilities` and `WriteAuthorityGrant`s downward into `L2`. `L1` never sees identities or policies.

2. **Placement & Scheduling (`L2 → 1B`):** `L3` registers attested remote nodes downward into `L2` as `ResourceDescriptor`s. `L2` filters all candidates by `HardwareGuaranteeProfile` first, then selects CPU (`Core 0`), local/simulated GPU, or a remote node based on load and data transfer cost.

3. **Data Movement:** Local GPU transfers use `1B Device I/O` with IOMMU pinned exclusively to the target `MemoryRegion` (or zero-copy P2P DMA from NVMe `SoA` extents directly into VRAM). Remote transfers pass a zero-copy `MemoryRegion` handle and scoped capability via a `1B Communication` channel to an `L3` transport service, which handles encryption and networking.

4. **Remote Enforcement & Partition Recovery:** On a remote node, `L3` verifies delegation and `Non-Escalation`, then submits local capabilities downward to `L2`. If the remote node becomes unreachable, `L3` reports `Unavailable` or `Uncertain` to `L2`; `Lease` expiration aborts the remote context, and `FencingToken` at the commit point guarantees that stale/zombie writes are rejected as `StaleToken`.

## 7. Implementation Strategy, Monorepo & Agile Vertical-Slice Plan

### 7.1 Implementation Decisions

* **Self-Hosted in `Strata`:** All OS components (`contracts`, `l1_sim`, `l2_runtime`, `storage`, `l3_services`, `workloads`) are written in **Strata** itself, serving as a continuous real-world completeness and quality test for the compiler, arenas, `SoA` layouts, and slab RC.
* **External TCB Verifier Exception:** The minimal load-time **`Core 0` Verifier** (`verifier/`, ~300–500 LOC) is implemented in a small external language (e.g., C or Python) so a bug in the Strata compiler cannot simultaneously mask a bug in the verifier.
* **Simulator-First Development:** Daily development and TDD run on a **deterministic simulator (`l1_sim`)** emulating `SimGPU`, `SimZNS` (file-backed zones), `SimUSB`, and `SimNet` on standard multi-core developer laptops (e.g., 4C/8T CPU with integrated Vulkan GPU, no local NVIDIA GPU required). Real hardware bindings (Vulkan/SPIR-V, remote CUDA/PTX, VirtIO/NVMe) plug into the exact same `L2` contracts later.

### 7.2 Monorepo Layout

```text
Strata/
├── AGENTS.md                 # Anti-loop rules, Review/Fix separation, and TDD workflow
├── specs/
│   └── strata_v0.2_architecture.md
├── compiler/                 # Existing nanopass toolchain (Core 8 → Core 0, PTX, xray)
├── verifier/                 # Independent external Core 0 verifier (outside compiler TCB)
├── os/
│   ├── contracts/            # Shared types: MemoryRegion, FencingToken, ExecutionRequest
│   ├── l1_sim/               # Deterministic simulator: clock, SimNet, SimZNS, SimGPU, SimUSB
│   ├── l2_runtime/           # Scheduler, Write-Authority Domain, Scrubbing, Circuit Breaker
│   ├── storage/              # Dual-Track Raw Storage Engine (KV/LSM + 16 KB extents + Zone Footer)
│   └── l3_services/          # Identity (USB Ratchet), Domain Epoch Store, L3 Data/Catalog
├── workloads/                # Golden Workloads (SoA + Pure) exercising the full vertical stack
└── examples/                 # Existing language examples
```

### 7.3 Agile TDD Definition of Done (Per Vertical Slice)

Every vertical slice delivers **one end-to-end feature across the full stack** and must pass five mandatory quality gates:

1. **Red (Contract as Test):** Write failing inline tests and state-machine invariants first (e.g., reading a `Poisoned` region must fail; `Pure` functions cannot hold I/O capabilities).
2. **Green (Minimal Vertical Implementation):** Implement the smallest end-to-end slice across compiler, runtime, and workload (fixing any language/compiler gaps uncovered in the process).
3. **IR Invariants & `xray`:** Verify `Core 8 → Core 0` lowering via internal pass checkers and the external `verifier/`, and inspect `SoA` layout / slab RC reuse paths in `xray`.
4. **Targeted TCB Mutation Testing:** Run mutation tests on security-critical paths introduced in the slice (`FencingToken` checks, `rc == 1` reuse, `Integrity == Poisoned`, capability checks). Surviving mutants require new tests.
5. **Deterministic Seed Replay:** For slices touching `l1_sim`, run multi-threaded randomized fault-injection runs (e.g., 1,000 seeds) and pin any discovered failure seed as a permanent regression test.

### 7.4 Vertical-Slice Roadmap (Sprint 0 + Slices 1–5 + Bare-Metal)

| Slice | Vertical Goal (End-to-End Feature) | Layers Touched | TDD Acceptance Criteria |
| ----- | ----- | ----- | ----- |
| **Sprint 0: Hygiene & Quality Gate** | Audit commit `28fb15c` (`40_stmt_fn.core`), verify/fix `E2002` truncation (`31_diag.core:488`), add anti-loop `AGENTS.md` + harness circuit breaker, set up monorepo and single-command test/mutation runner. | `compiler/`, `AGENTS.md`, CI | Negative `E2002` test green; zero agent loops; single command runs inline tests, IR invariants, and TCB mutations. |
| **Slice 1: `Pure` on Local CPU** | First *Golden Workload* (`SoA` filter/aggregation) compiles with `ExecutionRequest` metadata, passes external `Core 0` verifier, and runs in `l2_runtime` on `MemoryRegion` (`Allocated → Active → Releasing → Released` + scrubbing). | `compiler` → `verifier` → `l2_runtime` → `workloads` | Output buffer zeroed after `Released`; returns `Done`; unauthorized I/O in `Pure` rejected by `verifier/`. |
| **Slice 2: `ExclusiveWrite` + `FencingToken`** | Two contexts contend for write authority in one domain while `Domain Epoch Store` bumps `authority_epoch` and `l1_sim` injects latency/delays. | `contracts` → `l1_sim` → `l2_runtime` → `l3_services` | Stale commit deterministically returns `StaleToken`; failure scenario 100% reproducible from a single seed. |
| **Slice 3: Simulated GPU (`DeviceBound`) + `Poisoned`** | Same `SoA` *Golden Workload* dispatched by `L2` between CPU and `SimGPU` using `HardwareGuaranteeProfile`. | `compiler` (meta/PTX) → `l1_sim` (`SimGPU`) → `l2_runtime` | Clean `Bound → Draining → Unbound` lifecycle; injected DMA fault marks `Poisoned` and blocks all subsequent reads. |
| **Slice 4: Raw Storage 16 KB + Power-Loss Recovery** | Persist Slice 1 output to file-backed `SimZNS` as aligned extents with out-of-band 16 KB Merkle tree and `Zone Commit Footer`. | `l1_sim` (`SimZNS`) → `storage` → `l2_runtime` | Mid-write power-loss retains previous `Snapshot`; wiping Track 1 index and scanning footers recovers 100% of data; bit-flip triggers slice-level `Poisoned`. |
| **Slice 5: Two-Node Hotswap + Emulated `USB Ratchet`** | Two local processes (Node A & Node B on `localhost`) perform Session Hotswap and domain handover via emulated `SimUSB` (`auth_gen`). | `l1_sim` (`SimNet` + `SimUSB`) → `l2_runtime` → `l3_services` | Takeover on Node B fences Node A (`StaleToken`); cloned `auth_gen` or USB unplug triggers instant local `Revoked`. |
| **Phase 4: Bare-Metal Foundation (QEMU + VirtIO)** | Implement minimal `1A / 1B / 1C`, signed A/B boot partition, and rootless `Init` on QEMU + VirtIO; port verified `l2_runtime`, `storage`, and `l3_services` onto bare-metal queues and real hardware bindings (Vulkan/SPIR-V, remote CUDA/PTX). | `1A / 1B / 1C`, `Init`, `l2_runtime`, `storage`, `l3_services` | Boots rootless on QEMU; passes the full Slice 1–5 regression suite over VirtIO/NVMe queues. |