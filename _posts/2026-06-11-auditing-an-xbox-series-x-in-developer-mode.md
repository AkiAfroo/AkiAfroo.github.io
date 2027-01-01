---
title: "Auditing an Xbox Series X in Developer Mode"
date: 2026-06-11 12:00:00 +0200
categories: [Hardware, Bug Bounty]
tags: [xbox, msrc, developer-mode, hardware, trust-boundary]
description: "Weeks auditing a console in Developer Mode, logged one line at a time. Spoiler: the Xbox is a tank."
---

I spent the last weeks auditing an Xbox Series X in Developer Mode. The goal:
find a path to remote access or code execution, and log every single test so
it's reproducible.

Spoiler: **the Xbox is a tank.**

Here's exactly what I ran, one line at a time.

## Device Portal / Developer Mode surface

→ Swept the LAN for the Device Portal ports: found on HTTPS, plain HTTP resets  
→ Inventoried the read-only endpoints: OS, network, processes, apps, registry, dumps all readable  
→ Tested the anti-CSRF control on mutating requests: enforced, rejected without a token  
→ Tested path traversal, listing vs delete endpoint: listing validates, delete doesn't  
→ Uploaded a file with "../" in the name: sanitized, stays in the sandbox  
→ Tried a registry write via the portal: not supported, 404  
→ Tested read/write/delete on another app's profile: worked, even a retail app  
→ Hit an endpoint leaking dev credentials with no auth: returned live SMB/SSH creds (auth-off only)  
→ Turned "Require authentication" back on: the leak endpoint returns 401 (the password also rotates per session)  
→ Reused the dev credential on SMB and SSH: both accepted, shell as the dev user  
→ Escaped the file API sandbox via reparse points: portal reads the whole FS and writes the data volumes as SYSTEM  
→ Repeated the escape with auth enabled: still works inside an authenticated session  
→ Compared portal reach vs the SSH user's reach: no gain, same access  
→ Tested SSH key persistence across the auth change: survives, still logs in  
→ Tested binary execution: .NET rejected, native x64 runs (by design)  
→ Deployed an unsigned UWP package with no auth: installs and registers, launch needs a signed-in user  
→ Enumerated services, tasks and drivers on writable volumes: none, no escalation path  
→ Read the hypervisor via guest CPUID: proprietary VMM, not Hyper-V  
→ Extracted a VM partition driver: reversed its IOCTL dispatch  
→ Reproduced a guest to host primitive: the basic path works, the persistent variant the VMM rejects  
→ Fuzzed the driver memory IOCTLs: no crash, no corruption  
→ Tried to extract the core I/O driver: blocked, protected boot driver  

## Retail surface, at the sign-in screen after a factory reset

→ Checked network before login: already online (DHCP, ICMP)  
→ Swept TCP ports, full range: nothing open  
→ Enumerated SSDP/UPnP: one MediaRenderer advertised  
→ Checked its SOAP control channel: firewalled from the LAN  
→ Checked mDNS and SSH: no mDNS, SSH closed  
→ Light fuzz of the discovery responder: strict parsing, no crash, no leak  

## The honest takeaway

The powerful things — running code and reading files — are what Dev Mode is
built to do, so they are not findings. The real bugs were about **consistency
in access control**: everything stayed inside the trusted developer surface,
and nothing crossed the hardware virtualization boundary. No RCE on a retail
console, no hypervisor escape. Saying that plainly is part of the job.

One impact worth naming: with the portal auth left off, the confirmed code
execution plus free outbound traffic would let an attacker turn the console
into a quiet reverse-tunnel pivot — a relay between them and the rest of the
network. This misconfiguration makes it a credible abuse path, and a reason not
to leave Dev Mode open and unauthenticated on a shared network.

---

*Authorized research, shared in line with coordinated disclosure.*
