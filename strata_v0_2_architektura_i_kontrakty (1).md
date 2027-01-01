# STRATA — Architecture & Contracts Summary (v0.2)

**Status:** Architectural Baseline v0.2 (Concept & Core Contracts)  
**Scope:** Zrewidowany podział warstw, granice odpowiedzialności oraz bazowe zasady kontraktów wykonania, zasobów i danych.

## 1. Zasada nadrzędna (Core Invariant)

> **STRATA must never confuse resource availability, execution authority and data ownership.**

Dostępność zasobu, prawo do wykonania oraz własność danych to trzy odrębne pojęcia. Nie mogą być reprezentowane jednym stanem ani jednym uprawnieniem.

## 2. Zrewidowana architektura warstw (v0.2)

Zależności nadal płyną wyłącznie w dół (`Higher → Lower`). Zamiast sześciu płaskich domen w Warstwie 1, fundament posiada wewnętrzną strukturę zależności (bez cykli).

| Poziom | Nazwa | Zakres odpowiedzialności |
|---|---|---|
| **4** | Application & Experience | Aplikacje, środowiska użytkownika, interfejsy, wskazówki wydajnościowe (*hints*) |
| **3** | System Services | Sieć, routing, discovery, szyfrowanie, tożsamość, autoryzacja, usługi danych, opcjonalne transakcje wielodomenowe, sterowniki wysokopoziomowe (grafika, audio, input) |
| **2** | System Runtime | Koordynacja wykonania, scheduler (świadomy profili gwarancji), zarządzanie `MemoryRegion`, egzekwowanie uprawnień, dzierżawy, atomowość pojedynczej domeny zapisu |
| **1C** | Execution Primitives | **Wyłącznie konteksty CPU:** tworzenie/przełączanie kontekstów, przestrzenie adresowe, tryby uprzywilejowania, obsługa wyjątków |
| **1B** | Machine Primitives | **Data & Memory Primitives** (mapowanie, ochrona), **Resource Primitives** (wykrywanie możliwości), **Device I/O** (MMIO, DMA, IOMMU), **Communication Primitives** (lokalne kolejki lock-free, bufory, prymitywy synchronizacji, sygnały zdarzeń) |
| **1A** | Machine Core | Inicjalizacja maszyny, przerwania, zegary, MMU, podstawowa synchronizacja sprzętowa |
| **0** | Physical Hardware | Fizyczne procesory, akceleratory (GPU/NPU), pamięć, dyski, kontrolery i urządzenia |

### Kluczowe korekty względem v0.1

1. **Usunięcie `Interaction` z fundamentu:** Zastąpione uniwersalną domeną `1B Device I/O`. Wyświetlanie, audio, input i sterowniki GPU działają wyżej jako izolowane komponenty.
2. **Rozdział `Communication`:** `1B` zawiera wyłącznie lokalne prymitywy (bez pojęcia zadań, procesów czy sieci). Stos sieciowy, kryptografia i tożsamość zdalnych węzłów należą do `L3`.
3. **CPU-only `1C Execution Primitives`:** Fundament nie zawiera logiki uruchamiania konkretnych GPU/NPU. Akceleratory są obsługiwane przez `L2/L3` za pośrednictwem `1B Device I/O`.

## 3. Kluczowe kontrakty i mechanizmy

### 3.1 Rejestracja zasobów zdalnych (IoC: L3 → L2)

Aby `L2` nie zależało od sieci w `L3`, wprowadzono rozróżnienie:

* **Resource Descriptor:** opis dostępnego zasobu lub zdalnego celu wykonania (rejestrowany przez `L3` w `L2`).
* **Resource Binding:** aktywne powiązanie zasobu z mechanizmem wykonawczym w `L2`.

Dwa osobne tryby unieważnienia:

* **`Stale / Degraded` (inicjuje L2):** problem operacyjny / brak łączności. `L2` zdejmuje `Binding` ze schedulera i raportuje do `L3`.
* **`Revoked` (inicjuje L3 → L2):** naruszenie zaufania / odwołanie certyfikatu. **Odwołanie musi być egzekwowane lokalnie** (natychmiastowa blokada `Binding` po stronie wykrywającej, ograniczone `lease` i `fencing_token` po stronie zdalnej, obowiązkowa ponowna weryfikacja po powrocie sieci).

### 3.2 Hardware Guarantee Profiles

Każdy zasób/węzeł deklaruje sprzętowe gwarancje izolacji (ochrona pamięci, izolacja DMA/IOMMU, izolacja wykonania, kryptografia sprzętowa) oraz natywne możliwości atomowe (`atomic_widths`, `atomic_ops`, `atomic_scope`, `memory_order`). Scheduler w `L2` filtruje cele najpierw pod kątem minimalnego profilu gwarancji, dopiero potem pod kątem wydajności.

### 3.3 Write-Authority Domain, WriteAuthorityGrant i Domain Epoch Store

* **Jednostka zapisu:** `FencingToken` jest przypisany do **domeny zapisu (`Write-Authority Domain`)**, a nie bezwarunkowo do całego `MemoryRegion`.
* **Struktura tokena:** `FencingToken = (authority_epoch, generation)` porównywany leksykograficznie.
* **Domain Epoch Store:** Każda domena zapisu posiada dokładnie jeden autorytatywny punkt epoki skojarzony z punktem zatwierdzania (struktura `L2` dla domen ulotnych; trwały rejestr lub kworum `L3` dla domen trwałych/zdalnych). Nowy kontroler po awarii lub migracji nie może wydać żadnego grantu, dopóki nie podbije i nie utrwali `min_accepted_epoch`.
* **Dwa tryby autoryzacji zapisu:**
  * **`ExclusiveWrite`:** dokładnie jeden aktywny posiadacz prawa do zapisu i jedna aktywna dzierżawa. Wygaśnięcie, abort lub `Revoked` wymagają przejścia przez barierę `Fencing` przed wydaniem nowej generacji.
  * **`SharedAtomic`:** wielu równoległych posiadaczy w jednej generacji, każdy z własnym `grant_id` i `lease`, ale wspólną barierą `fencing_token`. **Ograniczony wyłącznie do natywnych sprzętowo operacji atomowych na pojedynczych, wyrównanych wartościach** (bez ukrytej emulacji blokad w `L2`). Złożone atomowe struktury danych buduje się wyżej w `L3/L4` (np. lock-free/RCU lub usługa z `ExclusiveWrite`).
* **`WriteAuthorityGrant`:** logiczny rekord przydzielenia prawa (`domain_id`, `mode`, `fencing_token`, `grant_id`, `holder_id`, `lease`, `capabilities`). Pozwala odwołać pojedynczego holdera w `SharedAtomic` (bezpośrednio przez `unmap`/IOMMU drain albo przez listę odwołanych `grant_id` / barierę fencing w ścieżce zdalnej).
* **`Lease` vs `FencingToken`:** `Lease` (oparty wyłącznie na lokalnym zegarze monotonicznym) ogranicza czas obowiązywania prawa do wykonania; `FencingToken` (weryfikowany atomowo w punkcie zatwierdzania) chroni przed spóźnionym zapisem z „zombie-zadania”.

### 3.4 Wielowymiarowy model `MemoryRegion`

Zamiast jednej płaskiej maszyny stanów, `MemoryRegion` opisują cztery niezależne wymiary stanu:

| Wymiar | Stany |
|---|---|
| **Lifecycle** | `Allocated`, `Active`, `Releasing`, `Released` |
| **Access Mode** | `PrivateRW`, `SharedRO`, `SharedAtomic` |
| **Device Binding** | `Unbound`, `Bound`, `Draining` |
| **Integrity** | `Valid`, `Poisoned` |

Kluczowe niezmienniki:
* **`Released` jest nieodwracalne** dla danego `region_id` i wymaga wcześniejszego `Device Binding == Unbound`, zdjęcia mapowań CPU (TLB shootdown) oraz braku aktywnych odwołań do migawek.
* **`Poisoned`** natychmiast blokuje wszelkie odczyty, zapisy i wiązania urządzeń; wyjście wymaga jawnej procedury odzyskania integralności (`scrub / recover`) po odłączeniu urządzeń albo przejścia w `Releasing → Released`.
* Zmiana `Access Mode` w stanie `Device Binding == Bound` wymaga uprzedniego `Draining → Unbound` lub jawnej rekonfiguracji IOMMU.

### 3.5 Effect Model vs Input Consistency

Rozdzielenie skutków ubocznych od spójności danych wejściowych pozwala `L2` jednoznacznie decydować o ponowieniu (`retry`) przy statusie `Uncertain`:

| Effect Model | Znaczenie | Egzekwowanie / Retry w L2 |
|---|---|---|
| **Pure** | Brak skutków ubocznych | Brak uprawnień do zapisu/I/O (weryfikowane przez Toolchain i Capabilities). Bezpieczne retry, jeśli pozwala na to `Input Consistency` (np. `Snapshot(v)`). |
| **Idempotent** | Powtórzenie nie zmienia efektu końcowego | Wymuszane na granicy zapisu (`fencing_token` lub deduplikacja po `request_id`). |
| **Transactional** | Skutki zatwierdzane atomowo | Zapis do bufora roboczego (*staging*), zatwierdzenie warunkowe w obrębie jednej domeny zapisu. |
| **NonRepeatable** | Skutki uboczne bez gwarancji powtarzalności | **Zakaz automatycznego retry** w `L2`; eskalacja `Uncertain` do `L3/L4`. |

Semantyka wyniku wykonania: `Done`, `Failed`, `Unavailable`, `Uncertain`.

### 3.6 Granica atomowości (Single-Domain vs Multi-Domain)

* **STRATA Core (L1–L2):** Gwarantuje atomowość **wyłącznie w obrębie pojedynczej `Write-Authority Domain`**.
* **Prymitywy L2 dla wyższych warstw:** *Fenced Commit* (warunkowe zatwierdzenie tokenem i deduplikacja po `request_id`), *Stage / Commit* (odizolowany bufor roboczy utrzymywany w ramach `lease`), *Versioned Input* (`Snapshot(v)`).
* **L3 (System Services):** Mechanizmy wielodomenowe (**2PC, Saga, MVCC, CRDT**) są wyłącznie **opcjonalnymi, wymiennymi usługami warstwy L3**, a nie obowiązkowymi mechanizmami STRATA Core. Każda z nich ma własną semantykę awarii i musi deklarować ją jawnie w swoim kontrakcie.

## 4. Logiczny kontrakt `ExecutionRequest`

* **Identity & Correlation:** `request_id` (stały dla wszystkich prób ponowienia tej samej logicznej operacji — deduplikacja i korelacja po `Uncertain`), `attempt_id` (unikalny dla pojedynczej próby wykonania)
* **Resource Availability:** `constraints`, `placement_hints`
* **Execution Authority:** `operation`, `capabilities`, `guarantee_profile`, `lease`
* **Data Ownership & Semantics:** `data_regions` (w tym `region_id`, `access_mode`, `consistency_requirement`, opcjonalne `write_authority { authority_id, fencing_token, grant_id }`), `effect_model`

## 5. Następny krok

Spisanie normatywnej specyfikacji **STRATA — Execution & Resource Contracts v0.1** (z wymaganiami `MUST / MUST NOT`, formalnymi przejściami stanów dla `Write-Authority Domain` i 4-wymiarowego `MemoryRegion`, regułami `Domain Epoch Store` oraz protokołem lokalnego egzekwowania `Revocation`).