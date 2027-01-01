---
title: "TinyBlock: a for-fun blockchain mined on less than a watt"
date: 2026-12-31 00:30:00 +0100
categories: [Hardware, Blockchain]
tags: [esp32, rust, proof-of-work, firmware, secure-boot, efuse, bitcoin]
description: "Follow one mining attempt through an ESP32-S3: 744 milliseconds, one RSA signature, a node that says no to everything, and a sandworm."
---

There's an LED on the board that flashes roughly every ten minutes. It means someone, somewhere, has just burned a ridiculous amount of electricity to find a Bitcoin block, and a microcontroller on a desk has taken note.

That board is an ESP32-S3, and it's mining TinyBlock: a proof-of-work blockchain that can only be mined by chips like this one. The whole miner draws between 0.6 and 0.9 watts, measured with a USB meter.

The project began as a way to learn Rust. The method is a little unusual: Claude writes the code and is asked, very politely, *not* to explain it. Then it's my turn to read the Rust and say what I think it does. What follows is a kind of dance between an expert in almost everything and someone with a bit of blockchain experience, until both agree on what the code says and what it should say.

Did I learn Rust that way? Of course. Could I have built this alone, from scratch? Not in a million years. xD

The curious part is that sometimes Claude is the one being corrected. More than once I've questioned its logic and it has told me I was right. Maybe I was. Maybe it was just being nice, even though one of its written rules is, very clearly, not to be.

## What's in the box

- **Bitcoin as the clock:** every Bitcoin block sets a new beat, and each node verifies it.
- **A block every 30 seconds:** difficulty adjusts after each one.
- **Shared rewards:** each block pays every board for the work it proved, not just the one that found it.
- **Light client on the chip:** the board verifies the chain by itself before mining on it.
- **Setup from a phone:** the board opens its own Wi-Fi network with a settings page.
- **Nodes over Tor:** no open ports, no visible IP addresses.
- **Web wallet:** 24 words, with keys that stay in the browser.
- **Block explorer:** blocks, addresses, miners and draws, live.
- **Lottery:** five tiers, drawn with a future Bitcoin block.
- **Shai-Hulud:** a sandworm that visits random accounts with a growing pot. Catch it and you keep it all.

The easiest way to see how it fits together is to follow a single mining attempt from start to finish. It takes 744 milliseconds.

## Before the clock starts: a hash nobody chose

Every attempt includes the hash of the latest Bitcoin block, called the *beat*. It can't be predicted, so there's no way to stockpile work for tomorrow.

It could be faked, though, if the node believed whatever it was sent. So it checks each Bitcoin header by itself:

```rust
pub fn check_pow(&self) -> bool {
    let Some(target) = compact_to_target(self.bits) else {
        return false;
    };
    let mut h = self.hash();
    h.reverse();
    h <= target
}
```

A Bitcoin header states its own difficulty in a compressed 4-byte field, `bits`. The first lines unpack it into a full 256-bit number, and if the field is nonsense, the answer is `false` and we're done. `let ... else` is Rust's polite way of saying "give me the value or get out".

Then the header is hashed and compared with that number. The `reverse()` is there because Bitcoin stores its hashes backwards, a decision that has been confusing programmers since 2009. Other checks make sure the header follows the previous one and that its difficulty is the right one for its height. To slip in a false beat, you'd have to mine Bitcoin for real. At that point, just keep the bitcoin.

## Milliseconds 0 to 740: the chip signs

This is the heart of the firmware, with the logging and most of the error handling trimmed:

```rust
let time = j.now_s.wrapping_add(j.got.elapsed().as_secs() as u32);
let nonce = ((time as u64) << 32) | counter as u64;
counter = counter.wrapping_add(1);

let pre = preimage(&j, &id, nonce);
let padded = pkcs1_sha256(&pre);
let Some(sig) = chip.sign_padded(&padded) else { continue };

if chip_digest(&pre, &sig)[..32] <= j.tick_target[..] {
    writeln!(&**s, "TICK {} {nonce} {}", j.job, hex(&sig));
}
```

The nonce is the number a miner changes on every try. Here it does two jobs: the upper half is the time and the lower half is a counter. The timestamp is therefore part of the work, and changing it later means doing the work again.

`preimage` packs 104 bytes: the block, the beat, the chip's identity and the nonce. The chip signs them with its RSA-3072 key, and `chip_digest` runs SHA-512 over the data plus the signature. If the result is low enough, the board sends a *tick* to the node. Ticks have an easier target than blocks, so they work as proof that the board is busy. Now and then, one of them is also good enough to be a block.

![A bar drawn to scale: 740 of the 744 milliseconds of an attempt are the signing hardware](/assets/img/tinyblock/one-attempt.svg){: width="480" }
_There isn't much left to optimise._

Why a signature, when a plain hash is so much simpler? Because the plain hash was tried. After a lot of register-level tuning, one core reached 802,000 hashes per second, and any graphics card would still have eaten it for breakfast. With a signature, speed stops mattering. What matters is owning the key, and the key lives inside the chip. The current rate is 1.35 attempts per second. All that tuning, gone, and the network is better for it.

## Where the key hides

The ESP32-S3 has a block called the Digital Signature peripheral. Talking to it takes a few lines:

```rust
#[repr(C, align(4))]
struct Buf([u8; RSA_BYTES]);
let (mut m, mut s) = (Buf(*m_be), Buf([0; RSA_BYTES]));
m.0.reverse();
match unsafe { esp_ds_sign(m.0.as_ptr(), ds, key_id, s.0.as_mut_ptr()) } {
    0 => { s.0.reverse(); Ok(s.0) }
    e => Err(e),
}
```

`Buf` is a 384-byte array with a promise attached: it will sit at a memory address divisible by four, because the hardware reads whole words. `unsafe` marks the call into Espressif's C code, a spot where the Rust compiler can't vouch for what happens. Around it, everything goes back to normal: `0` becomes `Ok`, anything else becomes an `Err` that the caller has to deal with.

The interesting part is what's missing. There's no private key anywhere, only `ds`, an encrypted blob, and `key_id`, the number of a slot. Three parts of the chip share the secret:

- The **eFuse**, memory that can be written once and never again, holds a key that software can't read.
- The **HMAC** block uses that key to unlock the blob, and hands the result straight to the signing hardware.
- The **Digital Signature** block signs and returns only the signature.

The RSA key was made on the board, with its own random generator. The program can ask for signatures all day long and never see it.

The rest of the chip earns its keep too. The RSA accelerator checks other miners' signatures in 3.4 ms, down from 116 ms in software. The SHA accelerator does the final hash. One CPU core mines while the other handles the Wi-Fi. The 8 MB of extra PSRAM do nothing at all, and seem happy that way.

## The board has trust issues

A miner normally does what its node tells it. This one reads the job first:

```rust
if tmpl.commit() != *commit {
    return Err("TMPL does not match the JOB commit".into());
}
if tmpl.miner_pubkey != *id || payout != Some(tmpl.payout) {
    return Err("job pays to another identity or address".into());
}
```

First: is the block I was shown the same one I'm being asked to sign? Second: does it pay *me*? `payout` is an `Option`, so if the board can't read its own address, the comparison fails and it won't mine. After that, it checks that the block continues the chain, which the board verifies by itself, header by header.

It's just as picky about its own software:

- **Secure Boot** refuses firmware that isn't signed.
- **JTAG**, the debugging port, is switched off permanently.
- **Updates** arrive over Wi-Fi, signed, and on probation. The new version has to connect and receive work. If it restarts before that, the previous one comes back.

## The node says no

A block that reaches a node goes through a long list of questions, and each one has its own way of failing: `WrongPrev`, `UnknownBeat`, `TimeTooOld`, `BadTxOrder`, `BadPow`. In Rust those are the variants of an `enum`, so an error is a precise answer instead of a line of text somebody has to interpret.

Transactions are applied to a copy of the ledger. If anything fails, the copy is thrown away and it's as if the block had never existed. The nodes find each other over Tor, and each one validates every block in full, no matter who sent it.

## Seventy minutes later: the lottery

Mining a block can also win a prize, if the miner holds a ticket. There are five tiers, and each block gets a single throw of the dice.

![Five bars of decreasing height: the rarer the tier, the bigger the prize](/assets/img/tinyblock/lottery-tiers.svg){: width="480" }
_The rarest tier pays the most. Dice have no sense of justice._

The dice are the hash of a Bitcoin block that arrives seven beats later, roughly seventy minutes. When the block is mined, that hash doesn't exist, so there's nothing to peek at.

There was still a way to cheat. If the network stops for two hours, the hash becomes public while the old window is still open. Someone could then mine blocks for that window, already knowing which ones win. These lines close the door:

```rust
let closed = self.blocks.iter().rev()
    .take_while(|b| b.header.beat_height > w)
    .any(|b| b.header.beat_height < w + delay);
```

Read it like a sentence. Start at the newest block and walk backwards (`rev`). Keep going while the blocks are newer than window `w` (`take_while`). Was any of them mined before the winning hash was known (`any`)? If so, the window was already closed in time and the draw is fair. If not, the draw is void and the prize rolls over.

There's no loop, no index and no "off by one" to hunt down at midnight. This is the kind of Rust that makes the learning curve worth it.

## Meanwhile, a sandworm

There's a worm loose in the chain. It's called Shai-Hulud, it carries a pot of coins, and with every Bitcoin block it can turn up in somebody's account, picked at random. Catch it while it's in yours and the whole pot is yours.

**Where the pot comes from.** To play, you plant a *thumper*, the device that calls the worm. Whatever you pay for it goes straight into the pot. The worm also feeds itself: while it's out, every lottery draw leaves it the decimals of the prize pots. If the prizes show round numbers, the worm is on the loose. The pot keeps growing until somebody catches it, and then the next worm starts from zero.

**How to catch it.** Half of its visits go to accounts with a thumper and the other half to accounts without one. In an account without a thumper nobody can touch it, so it just passes through. If it lands on yours and your thumper was already planted, you have until the next Bitcoin block to press the button. That's about ten minutes on average, but Bitcoin has never cared about averages. Too late, and the worm moves on with the pot.

![The worm on an account, with a Catch button that works until the next Bitcoin block](/assets/img/tinyblock/worm-catch.svg){: width="480" }
_Catching it only costs the network fee. Being awake is up to you._

**When it sleeps.** Between outings it goes back to its cave, where it visits nobody and eats no decimals. With every beat, the consensus rules decide whether it's out or in:

```rust
let (turn, stay, emerge) = curve(w.pot / COIN);
let go_out = match w.at {
    _ if self.thumpers.len() < min_thumpers => None,
    Some(_) if w.turn_left > 1 => Some(w.turn_left - 1),
    Some(_) => (dice < stay).then_some(turn),
    None => (dice < emerge).then_some(turn),
};
```

`w.at` is the account it's visiting, or `None` if it's in the cave. `dice` is a number from 0 to 999 taken from the Bitcoin hash, so nobody on TinyBlock gets to choose it. Line by line:

1. Too few thumpers planted: it sleeps.
2. Out, with beats left in its turn: on to the next account.
3. Turn over: roll the dice to stay out or go home.
4. In the cave: roll the dice to come out.

`curve` sets those odds from the size of the pot. A skinny worm is out most of the day. A fat one sleeps nearly all the time and comes out for a single beat, so the pot most worth catching is the one you'll hardly ever see.

And if it gets too fat, it dies. Most of the pot goes back to the lottery, and the rest is the inheritance of the next worm.

On the board, an LED pulses in the colour of sand while the worm is at your address. Of all the features in the project, this is the least necessary and the hardest to argue against.

## House rules

It's Rust from end to end, except for the web pages, which are plain JavaScript. Node and firmware compile the same core library, so a computer and a microcontroller can't disagree about what a valid block is.

There's no ECS here. That pattern is built for thousands of similar things that change every frame, and a blockchain is one thing that changes every thirty seconds, very carefully. The project follows its own method instead, called TinyCraft: thirteen rules, the same for human and AI. The short version:

- **The rules of the chain are pure functions.** No clock, no network, no decimals.
- **Nothing appears or vanishes** unless a rule says so.
- **If something looks odd, reject it.** Guessing is not a feature.
- **Every limit has a name and a reason.** No mysterious 500 in the middle of a function.
- **Speed is measured on the real device,** never on the laptop.

And the favourite: **the test is the specification**. Each test is named after the rule it protects, so the list reads like the manual:

```text
only_certified_chips_that_signed_the_attempt_can_mine
a_window_the_chain_did_not_close_before_its_seed_is_void
an_invalid_branch_never_replaces_the_chain
the_fatter_the_worm_the_less_it_shows_up
```

There are 182 of them. It's hard to get creative with a codebase that answers back.
