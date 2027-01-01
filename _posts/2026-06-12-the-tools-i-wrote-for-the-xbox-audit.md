---
title: "The tools behind the Xbox audit"
date: 2026-06-12 12:00:00 +0200
categories: [Hardware, Tooling]
tags: [xbox, native-code, reverse-engineering, hypervisor, tooling]
description: "~35 native x64 binaries, each run on the console over SSH as a limited dev user. What every one of them did."
---

In the [Xbox Series X audit]({% post_url 2026-06-11-auditing-an-xbox-series-x-in-developer-mode %})
every line was a test that actually ran. This is the toolkit behind those
lines: about **35 native x64 binaries**, each run on the console over SSH as a
limited dev user. What each one did:

## Execution + context

- **marker** — writes a marker file to prove native x64 code executes on the console
- **probe** — dumps the token, user, SID, groups, privileges, integrity level
- **pslist** — lists every process and loaded module; other tokens need SeDebug
- **netprobe** — opens an outbound TCP socket to an external listener, proving free egress

## Hypervisor / hardware

- **sysaudit** — reads guest CPUID, fingerprints the Xb#1 VMM, maps writable volumes
- **hvprobe** — issues privileged instructions to see how the hypervisor traps them
- **hwprobe** — full CPUID dump: vendor, family/model/stepping, feature leaves
- **memcheck** — total physical RAM versus what a user process can actually get

## Local enum (RPC / SMB / net)

- **lsaprobe** — queries LSA for password policy and domain info over MS-RPC
- **netenum** — pulls SMB workstation and server info, versions, domain, type
- **pipeenum** — enumerates the named pipes reachable from the current user
- **shareinfo** — lists SMB shares and active sessions on the console
- **netinfo** — lists every interface IPv4 address the console holds

## Priv-esc / ring0

- **adminprobe** — checks the token's elevation type and whether it holds admin rights
- **dev_enum** — walks `\Device`, tests which drivers open from a Medium-IL token, flags custom ones
- **ioctl_probe** — opens a driver and sweeps device-type × method × function for live IOCTL handlers
- **privesc** — hunts classic escalation vectors: unquoted services, weak DACLs, writable images
- **pspsra_char / magic / outsz / poc** — map `\Device\pspsra`'s IOCTLs and test if handlers deref attacker pointers

## Guest to host

- **hvsock_probe** — tries AF_HYPERV (hvsocket) connects from the guest to the host partition and loopback
- **xvbus_ioctl** — opens `\Device\XvBus` from ring3 and maps the paravirtual guest/host bus

## VM partition driver (XVmCtrl)

- **dev_char** — generic IOCTL mapper: finds live functions then sweeps their parameters
- **xvm_confirm** — proves the driver's real DeviceType is 0x15, not 0x22, via its state IOCTL
- **xvm_map** — safely maps the real 0x15 IOCTLs; null input falls through to default, avoiding mutators
- **xvm_mksection** — drives the create-section primitive (0x15026c) that returns a memory section id
- **xvm_gpa / gpab** — map a guest physical page, then try to register it persistently with the VMM
- **xvm_fuzz / fuzz2** — targeted then broad fuzzing of the memory IOCTLs, hunting a crash or corruption
- **xvm_q278** — chases a MORE_DATA (0xEA) response, retrying with larger buffers to pull the rest

## Misc

- **vmcall_probe** — probes the Microsoft Xb VMM through vmcall
- **partprobe** — probes partitions and mounted volumes
- **grependll / 2** — greps a DLL for a pattern, ASCII and UTF-16LE

## Deployed but never launched

- **auditloose** — native payload in an unsigned UWP package; it installed and registered, but launch needs an interactive user session

Every line is a test that ran, logged with its command and result.

## How these were built

I decided what each tool had to test and what would count as a result. The code
was written with an AI assistant under my direction. I ran the tools on the
console and checked the output myself.

That goes for this audit and for the ones that come next: I use AI as a tool,
not as an autonomous pentest, aka "hack while I'm drinking a coffee".
