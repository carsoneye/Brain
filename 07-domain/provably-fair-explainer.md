---
type: domain
date: 2026-04-19
tags: [domain, #domain/games, #status/active]
---

# Provably Fair — How It Works

Plain-English explanation of the provably-fair system. Source for the public Fairness page (Phase 12).

## The Problem
How does a player know the casino didn't change the outcome after seeing their bet?

## The Solution: Commit-Reveal

### Before the game
1. Server generates a **server seed** (secret random string)
2. Server computes `SHA-256(server_seed)` — the **hash commitment**
3. Hash commitment is shown to the player (proves the seed existed before play)
4. Player provides or accepts a **client seed** (their input)

### During the game
5. Outcome is computed: `HMAC-SHA256(server_seed, client_seed + ":" + nonce)`
6. The resulting hash is converted to a game result using **cursor + positional-sum-decode**:
   - Start at byte position 0 (cursor)
   - Take 4 bytes, convert to a 32-bit integer
   - If result is unusable (overflow), advance cursor by 4 bytes and retry
   - Map the integer to the game's outcome space

### After the game
7. Server seed is **revealed** to the player
8. Player can independently compute `SHA-256(revealed_seed)` and verify it matches the commitment
9. Player can recompute `HMAC-SHA256(revealed_seed, client_seed + ":" + nonce)` and verify the outcome

## Why It's Trustworthy
- The server **cannot change** the seed after committing (hash would mismatch)
- The player's seed ensures the server **cannot predict** the final input
- The nonce ensures each bet produces a **unique outcome** even with same seeds
- Anyone can verify — no trust required

## Implementation
Already implemented per ADR-0011. Code: `src/lib/games/provably-fair.ts`.

## Algorithm
HMAC-SHA256 per RFC 2104. Not branded — this is a standard cryptographic construction.
