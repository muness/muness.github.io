---
title: "Software Breaks at the Seams (Working Draft / Seed)"
author: muness
status: draft
excerpt: "Most software feels broken not because engineers don't care, but because the hardest problems live across four or five layers nobody owns together. Coding agents change the economics of crossing those seams."
---

> **Working seed for a larger essay.** Opened as a draft PR to capture the thesis, concrete exhibits, tone guardrails, and open questions before drafting.

## Core thesis

A lot of software feels worse than it should, and a lot of users look like they "don't care." Both impressions misdiagnose the same structural problem: **the hardest friction lives at the seams between layers.**

Each team owns its layer and makes it work cleanly in isolation. Crossing four or five layers (or org boundaries) to diagnose and fix one user-facing annoyance used to cost days or weeks of unfamiliar archaeology. Nobody had the margin for that, so users learned to restart and move on, and engineers fixed what lived inside their own layer and stopped looking.

Coding agents change the economics of crossing seams. One motivated person who refuses to put up with friction on their own machine can now trace across layers they have never worked in, build a minimal reproducer, and upstream the fix—turning a selfish 100x bar into something everyone else inherits.

## Tone & framing guardrails

- **No finger-wagging.** The target is the cost of spanning layers and missing cross-layer feedback loops, *not* lazy engineers or uncaring users.
- **Generous to people, blunt about mechanisms.** Every example below happened because each individual layer behaved reasonably inside its own scope:
  - Apple shipping one-screen Mac Virtual Display is a clean boundary between macOS and visionOS.
  - Aurora adding polled NVMe I/O (`#3019`) made reads faster and passed its local tests; nobody had a post-sleep check that `omarchy-mac`'s boot-time `nr_requests` survived a lid-close.
  - Chrome engineers aren't responsible for Btrfs COW VM disks or `nvme-apple`'s wake path.
- **Keep the Drazen exchange grounded:**
  - *"People don't care!"* / *"I think they kinda care."*
  - People don't care about kernel patches, `blk-mq` tagsets, or visionOS window APIs. They care when their browser freezes on a call, their laptop drains in a bag, or their headset fights how they work. What looks like apathy is mostly learned helplessness.

## Concrete exhibits (spanning both ends of the stack)

### Exhibit 1 — Top of the stack: Apple Vision Pro + Screenferry
- **The seam:** desktop compositor windows ↔ hardware video encoding ↔ visionOS spatial window coordinates ↔ input/clipboard routing.
- **What existed:** Apple's Mac Virtual Display stops at mirroring one giant flat/ultrawide desktop.
- **What crossing the seam unlocked in ~2 days:**
  - Pulling individual Linux windows out of Hyprland into 3D space alongside native visionOS apps ([`open-horizon-labs/screenferry`](https://github.com/open-horizon-labs/screenferry)).
  - Using visionOS 26 spatial window geometry so the cursor moves seamlessly across Linux spatial windows like a multi-monitor arrangement.
  - Clipboard sharing + shared Bluetooth keyboard/mouse + auto-curving wide windows (`60° / 90° / 120°`).
  - *And* it wasn't just app-layer work: making 5K ultrawide / multi-window streaming smooth required tracing down into the M2 Max's AVE video encoders and Aura bootloader to enable both encoders and roughly double throughput (`~212 → ~410 Mpx/s`, [Linux #6968](https://github.com/aurora-silicon/linux/pull/6968), [Aura #947](https://github.com/aurora-silicon/aura/pull/947)).
- **Visual asset:** `screenferry/assets/linux-and-visionos.png` (native visionOS app sitting between two streamed Linux windows).

### Exhibit 2 — Bottom of the stack: Chrome freezing on calls → upstream `linux-block`
- **The surface symptom:** Chrome popping "Wait or Terminate" for 5–8 seconds during calls while CPU was low and GPU was clean.
- **The five layers the bug crossed:**
  1. **Window manager (`Hyprland` / Omarchy):** `anr_missed_pings = 3` turned every 3-second UI stall into a Terminate dialog.
  2. **Userspace (`Chrome`):** 4 Hz `/proc` watcher caught Chrome's main thread blocked inside the kernel in `D:balance_dirty_pages` (not JavaScript, not GPU).
  3. **Storage / distro config:** 36 GB Windows VM disk on compressed COW Btrfs (`zstd:3`) + `omarchy-mac`'s `vm.dirty_bytes = 64 MiB` writeback cap.
  4. **SoC NVMe driver (`nvme-apple`):** Apple's ANS2 controller has a shallow 63-slot hardware queue (`61` usable I/O slots). `omarchy-mac` tunes `nvme0n1/queue/nr_requests = 1024` at boot so `mq-deadline` can prioritize interactive reads ahead of writeback. Adding polled I/O ([`#3019`](https://github.com/aurora-silicon/linux/pull/3019)) changed `nr_maps` from `1` to `HCTX_MAX_TYPES`, which silently broke a short-circuit in `block/blk-mq.c`—so the first lid-close of every boot wiped `nr_requests` `1024 → 126` (and reset `iosched/*`) while `queue/scheduler` still reported `[mq-deadline]`.
  5. **Mainline Linux core (`block/blk-mq-sched.c`):** `blk_mq_alloc_sched_res_batch()` hardcodes `blk_mq_default_nr_requests(set)` instead of preserving `q->nr_requests` across `__blk_mq_update_nr_hw_queues()`. That hits servers and cloud VMs across `nvme-tcp`/`nvme-rdma`/`nvme-fc` failover, PCIe NVMe controller resets, `nbd` reconnects, and `xen-blkfront` live migrations—right when a machine is already under stress.
- **Artifacts:**
  - Issue: [aurora-silicon/linux#7685](https://github.com/aurora-silicon/linux/issues/7685)
  - 3-line Apple Silicon fix: [aurora-silicon/linux#7698](https://github.com/aurora-silicon/linux/pull/7698)
  - Upstream `linux-block` patch (backed by a 1-second QEMU KVM `null_blk` + `lockdep` reproducer): [lore.kernel.org](https://lore.kernel.org/r/20261222-preserve-nr-requests-v1-1-12e7943c7635@gmail.com)

### Exhibit 3 — Everyday hardware seams (the 6-week Aurora run, 24 merged PRs)
- Each bug lived at a boundary between two pieces that worked fine alone:
  - **Docked sleep crash ([Aura #995](https://github.com/aurora-silicon/aura/pull/995)):** signing in with a monitor attached opened DisplayPort audio, which crashed the SIO coprocessor due to an address-table mismatch above 1 TiB, which then caused `s2r` sleep to refuse hours later—even after undocking.
  - **SEP handoff ([Linux #7378](https://github.com/aurora-silicon/linux/pull/7378)):** bootloader vs. device-tree address range caused Touch ID's chip to go silent on Aura `main`; fixing the address range got Aura `main` booting cleanly and cut Linux's wait for SEP readiness from `3.12 s` to `0.62 s`.
  - **AVE1 shared power vote ([Linux #6968](https://github.com/aurora-silicon/linux/pull/6968), [#7027](https://github.com/aurora-silicon/linux/issues/7027)):** sharing AVE0's vote entry kept AVE0's parent power domain alive for 2 s after AVE1 stopped, preventing AVE0 from restarting within a second of both stopping together.
  - **Wake memory speed & camera ([Linux #6222](https://github.com/aurora-silicon/linux/pull/6222), [#6254](https://github.com/aurora-silicon/linux/pull/6254)):** PMP / post-wake clock state left memory ~3x slower or the camera dead until a cold boot.

### Exhibit 4 — Workflow / personal-agency seam (optional or brief)
- **Flux (`sudo` fallback + notifications):** upstream accepted Touch ID/password fallback when the phone is out of reach, passed on the phone notification service—and because the software is free (as in freedom), you can still run your own patch across the seam between OS auth and your phone.
- **Swarm / Tether / Tern / Outcomes / `call-memory` (Voice Boost):** only include if it strengthens the seams argument without turning the essay into a grab-bag of projects.

## Why AI changes the seam economics (without hype)

- Crossing seams requires two things that used to be scarce together: **working knowledge of 4–5 unfamiliar codebases** and **fast, low-friction verification harnesses** (a 4 Hz `/proc` watcher, a one-shot boot trial harness, a 1-second QEMU KVM `null_blk` test).
- Agents don't replace judgment—they remove the activation energy that kept people inside their own layer.
- Selfishness + open source / upstreaming is an underrated "force for good" loop: raising your own bar 100x on your own machine produces reproducers and patches that eliminate the seam for everyone who never had time to chase it.

## Open questions before drafting

1. **Scope:** Anchor the whole essay on just **two** contrasting seams (Vision Pro Screenferry + Chrome → `linux-block`) with the 24 Aurora PRs as brief supporting context, or include the broader personal-computing/swarm vision ("having a PC will seem quaint")? *(Bias: keep it tightly anchored on the two seams so the argument hits hard.)*
2. **Outcome of upstream patches:** Wait to see what Jens Axboe / `linux-block` maintainers say on the `nr_requests` patch and whether `#7698` merges—that gives a real human-maintainer validation beat instead of ending mid-flight.
3. **Title candidates:**
   - *Software Breaks at the Seams*
   - *Why We Put Up With Lousy Software (And Why We Don't Have To)*
   - *Crossing the Seams*
4. **Diagram idea (D2 sketch):** One clean seam diagram contrasting the two traces side-by-side (Vision Pro top-down across 4 layers vs. Chrome freeze bottom-up across 5 layers).
