---
title: "Your license was an if: why client-side licensing is already broken"
date: 2026-12-27 12:00:00 +0100
categories: [Reverse Engineering, Software]
tags: [licensing, anti-tamper, reverse-engineering, drm, trust-boundary, macos]
description: "I took apart the license layer of a desktop app that ships you the whole product and then asks you to subscribe. Some of these subscriptions run to tens or hundreds of dollars a month, and the lock turned out to be a boolean."
---

Last month I pulled apart the licensing layer of a commercial desktop app on
macOS (arm64). I'm not going to name it, I'm not publishing a tool, and there
are no addresses, bytes or steps in here. That's not what this is about.

This is about a pattern I keep seeing, and that pattern is worth saying out
loud: **when the whole product already lives on the user's disk, the license
is not a lock. It's a suggestion.**

## The setup

The app is distributed as one complete bundle. Everything (the pro features,
the export, the works) ships inside the binary that anyone can download. At
startup it phones home, checks a subscription, and flips the app between
"free" and "paid" based on the answer.

So I asked the only question that matters here: **where does "paid" actually
get decided?** Not where the UI reads it. Where the *decision* is made.

## What I found, in one line

It was decided locally.

Deep in a native library there's a cluster of small functions, each one a yes/no
question about the user's status, some variant of *are you allowed to do this?*
Each is a tiny routine that runs a check and returns **true or false**, and the
entire paid/free split of the product hangs off the return values of a handful
of them.

Here's a made-up version of what that looks like once you decompile it. The
names are invented and the vendor is fictional; the point is only the shape:

```cpp
// nothing real here, just the shape of the thing
bool Licensing::isProUser() {
    return account.tier == TIER_PRO;    // one gate, decided right here
}

bool Features::isExportEnabled() {
    return account.tier == TIER_PRO;    // a separate gate that decides the same way
}
```

Note they don't chain: each feature asks its own local question. There's no
single master switch, just a row of sibling booleans, every one of them decided
on the client.

That's the finding, and it isn't subtle:

→ The "value" of the subscription was **a boolean computed on the client**  
→ The server was consulted, but the *verdict* was formed and trusted locally  
→ Nothing the user paid for was *delivered* by the server; it was already there, just gated  
→ The validation traffic is **separable**: a handful of calls to one host, sitting next to features that never touch it  
→ The decision is formed locally, so the server's answer is advisory, not load-bearing  

And the two halves come apart cleanly. The features ship inside the binary; the
validation and telemetry calls go to one host that is entirely separate from
them. Null-route that host and the feature code doesn't even notice (fictional
host shown):

```bash
# fictional illustration: no real product, no real domain
echo "127.0.0.1  license.acme-example.test" | sudo tee -a /etc/hosts
# the export pipeline and the pro tools don't live here; they never call out.
# the server was asked for an opinion, never for the goods.
```

But cutting the wire is not what unlocks anything. Say that plainly: sever the
network on an untouched copy and it simply decides "not registered" and sulks;
the verdict is a local one, and a missing server reads as *no*. The real point
is worse than "it works offline": because the decision is computed on the
client, it can be *made* to read "paid" without the server's cooperation at all.
The network was never where the lock lived.

Once the decision lives on the client, the client owns it. That's not a bug in
one app; it's structural.

## The part that looked like a wall

Here's the honest other half, because negative results are results.

The only thing that pushed back at all wasn't the vendor's. It was the
**operating system's code signature.** On arm64 macOS you can't hand-edit a
signed binary and run it; the OS refuses a broken signature outright:

```console
$ codesign --verify --deep --strict ./Acme.app
./Acme.app: invalid signature (code or signature have been modified)
```

But "won't run a *broken* signature" is not "won't run," and that gap is the
whole story. A signature only proves the bytes haven't changed since they were
signed. It says nothing about *who* signed them. Re-sign the edited bundle
ad-hoc, a one-liner the OS hands you for free, and that same strict verification
passes and the app launches. The signature made me sign again; it didn't make me
stop.

So the code signature isn't the lock either. It's a speed bump. The vendor's
anti-piracy story leaned, without meaning to, on a platform control that only
ever guaranteed *integrity*: proof the file is unchanged, never proof that its
owner is allowed to run it. That control was Apple's, and it was never built to
protect anyone's subscription revenue.

## Why "just obfuscate it" isn't the answer

The usual reflex is "add obfuscation, add anti-debug, add integrity checks."
Those raise the cost. They don't change the physics. Anything that runs on a
machine you don't control can, given time, be understood and changed on that
machine. Obfuscation buys you days or weeks against a determined person, not
immunity. If your business model *requires* immunity, you've built it on the
wrong foundation.

## What actually raises the cost

If you ship software and you want the license to mean something, the lesson is
old and boring and correct: **don't make a decision on the client that you need
to be true.**

- **Keep real value server-side.** If the pro feature's output is computed or
  unlocked by a server that checks entitlement *as part of doing the work*,
  there's nothing local to flip. The user can't patch a boolean into a result
  they never received.
- **Make the server the source of truth, not a formality.** A license check
  whose answer the client is free to ignore is theatre. If the client can
  override the verdict, the verdict wasn't enforced.
- **Gate on delivery, not on display.** "Hide the Export button unless paid"
  is a UI state. "The export pipeline refuses to run without a valid, bound
  entitlement" is a boundary.
- **Bind entitlements to something, and verify it where it's used.** A token
  that any copy can present is a password written on the box.
- **Design for the offline case honestly.** If you want the product usable
  offline, accept that the offline grant is, ultimately, trust. Price and
  position for that reality instead of pretending a client-side check closed it.

The difference, in two fictional snippets. The weak version decides on the
client, so the client can un-decide:

```bash
# weak: a boolean you handed to the user
if app.is_pro; then
    enable_export        # one return value stands between free and paid
fi
```

The stronger version never computes the thing locally; the server does the
work and checks entitlement *as part of doing it*:

```console
$ curl -X POST https://api.acme-example.test/v1/export \
       -H "Authorization: Bearer $TOKEN" --data @project.cproj
HTTP/1.1 402 Payment Required
# no valid entitlement, no result. there is no local boolean to flip,
# because the output never arrives in the first place.
```

None of this makes piracy impossible. It makes it *expensive*, and more
importantly it stops you from shipping the full product to everyone and then
acting surprised that the lock on it was a single `if`.

## The uncomfortable business note

There's a second lesson here that isn't technical.

If you hand the user the entire product and then charge a recurring fee enforced
by a check on their own machine, you've built a model where the honest customer
pays and the technical one doesn't, and the gap between them is one return
value. That's not a security problem you can patch. It's a design decision about
**what the subscription is actually for.** Sometimes the answer is to move the
value where it can't be copied. Sometimes it's to admit the thing you're selling
is support, updates, and trust, and to price it like that.

Either way: the lock being a boolean isn't the attacker's cleverness. It's the
model showing you where it was always going to break.

---

*Generic, defensive analysis. No product named, no tooling, no operational
detail, on purpose.*
