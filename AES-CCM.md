# Notes about AES-CCM for Rust

## Documents
* [RFC3610](https://tools.ietf.org/html/rfc3610)
* [NIST SP800-38C](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38c.pdf)
* [Counter with CBC-MAC (CCM) AES Mode of Operation](https://csrc.nist.rip/groups/ST/toolkit/BCM/documents/proposedmodes/ccm/ccm.pdf)

## Implementations

### Rust
* [Tock (A secure embedded operating system for Cortex-M based microcontrollers)](https://github.com/tock/tock/blob/master/capsules/src/aes_ccm.rs)

### C
Self-contained implementations may be transpiled using [c2rust](https://github.com/immunant/c2rust).
* [TinyCrypt Cryptographic Library](https://github.com/intel/tinycrypt/blob/master/lib/source/ccm_mode.c)
* [hostapd/wpa_supplicant](https://w1.fi/cgit/hostap/tree/src/crypto/aes-ccm.c)
