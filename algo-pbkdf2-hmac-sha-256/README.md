# algo-pbkdf2-hmac-sha-256

Family: KDF. Files dated 24 September 2026; each json file has its OpenTimestamps proof beside it (`.ots`).

The ground-truth file holds one output computed by Python for the input `test message for ground truth` (password `password`, salt `saltsaltsaltsalt` (the first 16 bytes for HKDF and scrypt); PBKDF2 1000 iterations, 32 bytes; HKDF info `ground truth`, 32 bytes; scrypt n=2^14, r=8, p=1; output from Python hashlib and cryptography.)

`vectors/standard` holds no test vectors.

The JavaScript and Rust entries in the ground-truth file name a library; no JavaScript or Rust output was computed.

`vectors/hostile` holds 1 file: `hostile.json` 31 entries. These entries give an input and an expected-behavior label; 0 of 31 entries carry an `expected_output_hex`.

The generator is `generator/generate_ground_truths_v2.py` at the root of this repository.
