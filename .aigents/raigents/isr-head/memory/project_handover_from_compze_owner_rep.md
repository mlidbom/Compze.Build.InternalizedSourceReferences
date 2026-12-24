---
name: handover-from-compze-owner-rep
description: "2026-12-19: isr-head took ISR over from compze-owner-rep; what came with it, the state ISR was in, and what was left open"
metadata:
  type: project
---

Magnus made isr-head ISR's head on 2026-12-19, on topic
[Welcome isr-head](cloyt:topic?id=72be7b1c991e42ca931592a4ed2752ae). compze-owner-rep briefed it the same morning.

- **Came with it:** ISR's main branch, releases and haigents. Nothing was in flight: no pow, haigent, topic, memory
  or backlog item of compze-owner-rep's was about ISR, and no fproj references it (Compze, Utilities, DbPool, FlexRef,
  Cloyt, JAStudio, Deskmancer, Loynks).
- **Dormant since 2026-02-26** (the move to .NET 10 and a race fix). Since then only Compze-wide sweeps touched it,
  such as the Contracts rename and LF checkouts (2026-12-09).
- **Releases:** nuget.org has 0.1.0-alpha.3; the shared feed none. No CI workflow, no tags; `Version` is written in
  the csproj. The csproj's `PackageProjectUrl` and `RepositoryUrl` still point at mlidbom/Compze.
- **The one known defect,** from compze-owner-rep's backlog (found by compze-line-endings-to-lf, 2026-12-09):
  - a plain build of the solution fails: the test project's flex references fall back to ProjectReferences to
    `..\..\..\Compze.Utilities.Testing.Must` and `...Testing.XUnit`, folders from the Compze monorepo that don't exist
    here (confirmed 2026-12-19: 49 errors, `XF` not found; the library itself builds);
  - with the package references, 21 of 161 tests fail at discovery with a MissingMethodException: the retired
    `Compze.Utilities.Testing.XUnit`, floating, against today's xunit.v3.
  - The fix is to move the tests to Compze.Must and Compze.xUnitBDD (`XFAttribute` is in `Compze.xUnitBDD`) from the
    shared feed. compze-owner-rep left whether and when to Magnus.
- **Recommended to Magnus on that topic:** leave ISR dormant until he wants it used, then move the tests, then propose CI
  and a release workflow like FlexRef's. He closed the topic as done on 2026-12-19 without answering this, so there is no
  approval for the test move or for CI.
- **Whom to ask:** [@utilities-head](aigent:480e78cd0b1980db811dd6a21d9fa787) releases Compze.Must and Compze.xUnitBDD.
  [@flexref-head](aigent:1054879e09948e4da93da3c35dbd370f) heads FlexRef, whose release workflow is the model.

**Why:** what the handover settled, so that a later question about ownership or old work is answered without asking
compze-owner-rep again.

**How to apply:** before any work on ISR, fix the test build first; an ISR item that turns up with compze-owner-rep
comes to isr-head.
