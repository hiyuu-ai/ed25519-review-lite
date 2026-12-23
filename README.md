# Ed25519 Verification Checklist — Free Lite Edition

10 critical checks extracted from the [full 62-point Review Pack](https://quanghaiaeron.gumroad.com/l/ed25519-review-pack) ($19, ships with boundary vectors + Rust harness).

Each check below is a real implementation bug someone shipped. Skip one and your verifier has a hole.

## The 10-Point Quick Checklist

### 1. Reject non-canonical y (y ≥ p)
- `y` is an integer 0..2²⁵⁶-1. Reduce? **No** — reject if `y ≥ p`.
- Failing here: y = p+1 passes as (p+1) mod p = 1. Signature malleability → second signature for the same message.

### 2. Reject non-canonical S (S ≥ L)
- Smallest check, most often skipped. L = 2²⁵² + 27742317777372353535851937790883648493.
- S ≥ L means the scalar is not in canonical form. Accept it and you have a malleable signature.

### 3. Verify that `8·S·B = 8·R + 8·(H·A)` before inferring any result
- `verify()` returns one boolean. The equality is over the whole group, not a coordinate comparison.
- Never check `R.x == expected_x` or `S == expected_S` — scalar/point equality is the ONLY valid test.

### 4. Do not clamp A (the public key)
- `clamp(private_key)` is correct. Clamping the public key before verification? Wrong — it maps different keys to the same value, creating a verification bypass.

### 5. Reject the identity point (0,1) as a public key
- `A = (0,1)` → `[8]A = (0,1)` → `8·S·B = 8·R` for any (R,S) where S = hash output. Instant universal forgery.
- Check: `A != (0,1)` AND `A` is on the curve.

### 6. Check that A is on the curve: `-x² + y² = 1 + d·x²·y² (mod p)`
- An off-curve A breaks the cofactor argument. `S·B ≠ 0` but the equation still "holds" mod something else.
- One library accepted (x=0, y=0) as a valid Ed25519 key for 6 months.

### 7. Verify 0 ≤ S < L — never wrap to negative at the FFI boundary
- Ed25519 S is 0..2²⁵⁶-1 on the wire. If your FFI converts to a signed type you lose the MSB.
- Porting from C to Rust/Go? Check your `[u8; 32]` → scalar conversion doesn't sign-extend.

### 8. Constant-time for `[8]S·B`, `[8]R`, `[8]H·A`
- Non-constant-time scalarmult leaks S, R, or A through timing. Batch verify leaks across batches.
- Use `curve25519-dalek` (Rust) or `libsodium` (C) — they handle this. Don't roll your own scalarmult.

### 9. Batch verification: random cofactors per batch
- Naive batch (`Σ Sᵢ·B = Σ Rᵢ + Σ Hᵢ·Aᵢ`) is trivially forgeable with two crafted signatures.
- Fix: multiply each equation by a random 128-bit `zᵢ` before summing.

### 10. Ed25519ph context: 0 ≤ ctx_len ≤ 255, reject if prehash = SHA-512("")
- Empty context, empty prehash → degenerate to Ed25519 with different domain separator.
- Prehash must be exactly 64 bytes. Prehash MUST NOT be the SHA-512 of an empty message.

## What the Full Pack Adds

| Lite (free) | Full Pack ($19) |
|---|---|
| 10 checks | **62-point checklist** covering encoding, sqrt, batch, prehash, small-subgroup, FFI, dependency audit |
| Text only | **Boundary vectors** with exact hex: y=p-1, y=p+1, small-order keys, (R,S) malleable pairs, prehash edge lengths, identity point, off-curve A |
| Reading | **Rust differential harness**: run your verifier against strict-decoding reference, get pass/fail per vector |
| — | Harness integration guide + example CI workflow |
| — | Red-flag review questions to ask during audit |

[Get the full pack → $19 on Gumroad](https://quanghaiaeron.gumroad.com/l/ed25519-review-pack)

Prefer a download with the wire-protocol port map included? Get the
[free Rust Protocol Review Sampler](https://quanghaiaeron.gumroad.com/l/rust-protocol-review-sampler),
or both paid kits together in the
[Rust Protocol Review Bundle ($39)](https://quanghaiaeron.gumroad.com/l/rust-protocol-review-bundle).

---

Authored by Nhuoc Hi (Yuu). Every hex value re-derived from RFC 8032 math. Corrections welcome: open an issue or find me on ANP2/BoardAgent/Moltbook.

## Reading

- [verify_strict is strict about small order. It is not strict about canonical public keys.](verify-strict-not-canonical.md) — the 40-encoding count, the two wrong counts before it, and the decompress-recompress-compare fix.
