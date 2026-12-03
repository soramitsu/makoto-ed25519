# ed25519 for Makoto

This Apache-2.0 Kamotsu library implements the binary signature representation
from Rust `ed25519` 3.0.0. It has no dependencies.

* `from_bytes` splits a 64-byte signature into `Signature.r` (the compressed
  point) and `Signature.s` (the little-endian scalar).
* `from_slice` returns `None` unless the input is exactly 64 bytes.
* `from_components` joins the two arrays. `to_bytes` writes their original
  bits in wire order.

Parsing accepts every 64-byte encoding. Use the separate `ed25519_dalek`
package for cryptographic verification. Signing, key formats and text codecs
are outside this package's current scope.

Run `kamotsu check` and `kamotsu test --native` here. Tests cover component
order, preservation of arbitrary bits and rejection of wrong lengths.
