# rattle-siv

RFC 5297 `AES-128-SIV` deterministic nonce-misuse-resistant AEAD, `S2V` PRF & NIST SP 800-38B `AES-CMAC` — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_siv`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_siv_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
