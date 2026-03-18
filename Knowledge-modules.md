# Knowledge Modules

Forge has 30 knowledge modules. They load on demand — only the relevant module loads per question.

To manually load a module, ask Forge:
```
read_knowledge("gas")
```
Or just ask your question naturally — Forge will load the right module automatically.

---

## Module Reference

### Core Debugging

| Module | Keyword | What it covers |
|---|---|---|
| Error Database | `errors` | Categorized UE5 error codes, LNK errors, UHT failures, common crash patterns |
| Error Handbook | `error_handbook` | Extended error reference with root causes and fixes for 50+ common errors |
| Error Frequency | `error_frequency` | Most common errors by category — proactive warnings |
| Null Pointer | `null_pointer`, `crash` | TObjectPtr vs raw pointer, UPROPERTY GC safety, safe access patterns |
| Community Debug | `community` | Patterns collected from UE5 community — forum-proven solutions |

### Multiplayer & Networking

| Module | Keyword | What it covers |
|---|---|---|
| Multiplayer | `multiplayer`, `network`, `replication` | Replication rules, RPC types, authority checks, NetUpdateFrequency, OnRep_ patterns |
| Multiplayer Security | `security`, `rpc` | Server RPC validation (WithValidation), 7 exploit categories, Category 5 (location manipulation) |
| Online Subsystem | `online`, `steam`, `eos` | Steam/EOS integration, session management, matchmaking |

### Gameplay Systems

| Module | Keyword | What it covers |
|---|---|---|
| GAS | `gas`, `ability` | InitAbilityActorInfo timing, AttributeSet setup, GameplayEffect replication, AbilityTask sync, prediction |
| Save / Load | `save`, `savegame` | USaveGame, async save, inventory serialization, versioning, slot management |
| Chaos Vehicles | `vehicle`, `chaos` | ChaosVehicles setup, 7 error patterns, multiplayer vehicle sync |
| AI / Behavior Tree | `ai`, `behavior_tree` | Custom BT tasks and services, EQS, Blackboard, BT debugging |

### Rendering & World

| Module | Keyword | What it covers |
|---|---|---|
| Lumen / Nanite | `lumen`, `nanite` | Lumen console variables, artifact fixes, Nanite mesh requirements, RDG basics |
| Render Pipeline / PCG | `rendering`, `pcg` | Render passes, custom depth, PCG graph setup, procedural generation |
| Material / Shader | `material`, `shader` | Material parameters, HLSL custom nodes, shader compile errors, black material fixes |
| World Partition | `world_partition`, `streaming` | Level streaming, data layers, HLOD setup, streaming debugging |

### Animation

| Module | Keyword | What it covers |
|---|---|---|
| Animation / IK | `animation`, `ik`, `motion_matching` | IK Retargeter, Motion Matching / Pose Search setup, Mixamo retarget workflow |

### Input & UI

| Module | Keyword | What it covers |
|---|---|---|
| Enhanced Input | `input`, `enhanced_input` | InputMappingContext, InputAction, trigger events, modifiers, legacy migration |
| UMG / UI | `ui`, `umg`, `widget` | BindWidget, widget animations, CommonUI, 3D Widget Component, input mode |

### C++ & Architecture

| Module | Keyword | What it covers |
|---|---|---|
| Blueprint ↔ C++ | `blueprint` | All UPROPERTY/UFUNCTION specifiers, BlueprintNativeEvent, delegate patterns |
| Architecture | `architecture`, `subsystem` | GameMode vs GameState vs PlayerController decisions, USubsystem patterns, Component composition |
| Patterns | `patterns` | UE5 design patterns — observer, component, service locator, object pool |
| Threading / Perf | `threading`, `performance` | AsyncTask, TaskGraph, TWeakObjectPtr in lambdas, Spsc TQueue, std::atomic |
| Plugin Dev | `plugin` | Plugin module structure, API macros, cross-module dependencies |

### Environment & Build

| Module | Keyword | What it covers |
|---|---|---|
| Dev Environment | `devenv`, `intellisense`, `hot_reload` | VS/Rider setup, IntelliSense fix, Live Coding, Hot Reload vs full rebuild |
| Packaging / Cook | `packaging`, `cook` | Cook errors, "works in editor fails packaged", platform-specific failures |
| Versions | `versions`, `migration` | UE5.0→5.5 breaking changes, deprecated APIs, migration checklist per version |

### Audio

| Module | Keyword | What it covers |
|---|---|---|
| Audio / MetaSounds | `audio`, `metasounds` | MetaSound graph setup, parameters, attenuation, audio debugging |

---

## Loading Multiple Modules

For complex questions, Forge loads multiple modules:

```
"My GAS ability causes a crash in a World Partition level after upgrading to UE5.4"
→ Loads: gas + world_partition + versions
```

---

## Module Limitations

Each module covers its domain deeply but not exhaustively. If Forge says "I don't have specific information about X," it means that topic isn't in the current knowledge base. Check the [Contributing](Contributing) page to add it.
