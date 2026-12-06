# Third-party notices

gRDP is our own code. For the RDP protocol it uses the open source libraries listed below, all
under permissive licenses (MIT, Apache-2.0, BSD, ISC, Unicode, Zlib and similar). Where a library
offers a choice (for example `MIT OR Apache-2.0`), gRDP uses it under MIT. The full license text
of each library is in its repository, linked in the table.

This list is for gRDP 0.2.4 (the Mac build and the Ubuntu preview package) and has 307
entries. The Ubuntu package also uses system libraries that Ubuntu installs (systemd, PipeWire,
OpenSSL); it does not carry them.

## ironrdp-server, with changes by gRDP

gRDP carries a copy of `ironrdp-server` 0.13.0 by Devolutions
([IronRDP](https://github.com/Devolutions/IronRDP), MIT or Apache-2.0) with these changes, all in
`src/server.rs`:

1. A way to end a session with a reason: the server sends the client the reason, then
   disconnects. Without it, a PC pushed out by a newer sign-in would reconnect by itself.
2. A counter of the sound pieces taken off the server's queue, so gRDP can stop adding sound when
   a client has stopped reading.
3. A counter of graphics batches written, and a wake-up after each one and when the client hides
   or shows its window, so H.264 frames never pile up on a slow link.

## Ideas, not code

These projects were sources of ideas; gRDP contains no code from them:
macrdp by clintcan, Karabiner-DriverKit-VirtualHIDDevice by pqrs.org, and GNOME Remote Desktop.

## Libraries

| Component | Version | License | Repository | Used on |
|---|---|---|---|---|
| addchain | 0.2.2 | MIT OR Apache-2.0 | https://github.com/str4d/addchain | Mac, Linux |
| adler2 | 2.0.1 | 0BSD OR MIT OR Apache-2.0 | https://github.com/oyvindln/adler2 | Mac, Linux |
| aead | 0.6.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Linux |
| aes | 0.9.4 | MIT OR Apache-2.0 | https://github.com/RustCrypto/block-ciphers | Mac, Linux |
| aes-gcm | 0.11.0-rc.4 | Apache-2.0 OR MIT | https://github.com/RustCrypto/AEADs | Mac, Linux |
| aes-kw | 0.3.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/key-wraps | Mac, Linux |
| anyhow | 1.0.105 | MIT OR Apache-2.0 | https://github.com/dtolnay/anyhow | Mac, Linux |
| asn1-rs | 0.7.2 | MIT OR Apache-2.0 | https://github.com/rusticata/asn1-rs.git | Mac, Linux |
| asn1-rs-derive | 0.6.0 | MIT OR Apache-2.0 | https://github.com/rusticata/asn1-rs.git | Mac, Linux |
| asn1-rs-impl | 0.2.0 | MIT/Apache-2.0 | https://github.com/rusticata/asn1-rs.git | Mac, Linux |
| async-dnssd | 0.5.1 | MIT | https://github.com/stbuehler/rust-async-dnssd | Mac |
| async-recursion | 1.2.0 | MIT OR Apache-2.0 | https://github.com/dcchut/async-recursion | Mac, Linux |
| async-trait | 0.1.92 | MIT OR Apache-2.0 | https://github.com/dtolnay/async-trait | Mac, Linux |
| atomic-waker | 1.1.2 | Apache-2.0 OR MIT | https://github.com/smol-rs/atomic-waker | Mac, Linux |
| autocfg | 1.5.1 | Apache-2.0 OR MIT | https://github.com/cuviper/autocfg | Mac, Linux |
| aws-lc-rs | 1.19.0 | ISC AND (Apache-2.0 OR ISC) | https://github.com/aws/aws-lc-rs | Mac, Linux |
| aws-lc-sys | 0.47.0 | ISC AND (Apache-2.0 OR ISC) AND Apache-2.0 AND MIT AND BSD-3-Clause AND (Apache-2.0 OR ISC OR MIT) AND (Apache-2.0 OR ISC OR MIT-0) | https://github.com/aws/aws-lc-rs | Mac, Linux |
| base16ct | 1.0.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| base64 | 0.22.1 | MIT OR Apache-2.0 | https://github.com/marshallpierce/rust-base64 | Mac, Linux |
| base64 | 0.23.1 | MIT OR Apache-2.0 | https://github.com/marshallpierce/rust-base64 | Mac, Linux |
| base64ct | 1.8.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| bit_field | 0.10.4 | MIT OR Apache-2.0 | https://github.com/phil-opp/rust-bit-field | Mac, Linux |
| bitflags | 1.3.2 | MIT/Apache-2.0 | https://github.com/bitflags/bitflags | Mac |
| bitflags | 2.13.2 | MIT OR Apache-2.0 | https://github.com/bitflags/bitflags | Mac, Linux |
| bitvec | 1.1.1 | MIT | https://github.com/bitvecto-rs/bitvec | Mac, Linux |
| block-buffer | 0.10.4 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Linux |
| block-buffer | 0.12.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Linux |
| block-padding | 0.4.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Linux |
| bytemuck | 1.25.2 | Zlib OR Apache-2.0 OR MIT | https://github.com/Lokathor/bytemuck | Mac, Linux |
| byteorder | 1.5.0 | Unlicense OR MIT | https://github.com/BurntSushi/byteorder | Mac, Linux |
| bytes | 1.12.2 | MIT | https://github.com/tokio-rs/bytes | Mac, Linux |
| cbc | 0.2.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/block-modes | Mac, Linux |
| cc | 1.12.0 | MIT OR Apache-2.0 | https://github.com/rust-lang/cc-rs | Mac, Linux |
| cfg-if | 1.0.5 | MIT OR Apache-2.0 | https://github.com/rust-lang/cfg-if | Mac, Linux |
| chacha20 | 0.10.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/stream-ciphers | Mac, Linux |
| cipher | 0.5.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Linux |
| cmake | 0.1.58 | MIT OR Apache-2.0 | https://github.com/rust-lang/cmake-rs | Mac, Linux |
| cmov | 0.5.4 | Apache-2.0 OR MIT | https://github.com/RustCrypto/utils | Mac, Linux |
| const-oid | 0.10.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| const-oid | 0.9.6 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/const-oid | Mac, Linux |
| core-foundation | 0.9.4 | MIT OR Apache-2.0 | https://github.com/servo/core-foundation-rs | Mac |
| core-foundation-sys | 0.8.7 | MIT OR Apache-2.0 | https://github.com/servo/core-foundation-rs | Mac |
| cpubits | 0.1.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Linux |
| cpufeatures | 0.2.17 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Linux |
| cpufeatures | 0.3.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Linux |
| crc32fast | 1.5.6 | MIT OR Apache-2.0 | https://github.com/srijs/rust-crc32fast | Mac, Linux |
| crossbeam-deque | 0.8.8 | MIT OR Apache-2.0 | https://github.com/crossbeam-rs/crossbeam | Mac, Linux |
| crossbeam-epoch | 0.9.21 | MIT OR Apache-2.0 | https://github.com/crossbeam-rs/crossbeam | Mac, Linux |
| crossbeam-utils | 0.8.23 | MIT OR Apache-2.0 | https://github.com/crossbeam-rs/crossbeam | Mac, Linux |
| crypto-bigint | 0.7.11 | Apache-2.0 OR MIT | https://github.com/RustCrypto/crypto-bigint | Mac, Linux |
| crypto-common | 0.1.7 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Linux |
| crypto-common | 0.2.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Linux |
| crypto-mac | 0.11.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Linux |
| crypto-primes | 0.7.2 | Apache-2.0 OR MIT | https://github.com/entropyxyz/crypto-primes | Mac, Linux |
| cryptoki | 0.12.1 | Apache-2.0 | https://github.com/parallaxsecond/rust-cryptoki | Mac, Linux |
| cryptoki-sys | 0.5.0 | Apache-2.0 | https://github.com/parallaxsecond/rust-cryptoki | Mac, Linux |
| ctr | 0.10.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/block-modes | Mac, Linux |
| ctutils | 0.4.8 | Apache-2.0 OR MIT | https://github.com/RustCrypto/utils | Mac, Linux |
| curve25519-dalek | 5.0.0-rc.1 | BSD-3-Clause | https://github.com/dalek-cryptography/curve25519-dalek/tree/main/curve25519-dalek | Mac, Linux |
| curve25519-dalek-derive | 0.1.1 | MIT/Apache-2.0 | https://github.com/dalek-cryptography/curve25519-dalek | Linux |
| der | 0.7.10 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/der | Mac, Linux |
| der | 0.8.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| der-parser | 10.0.0 | MIT OR Apache-2.0 | https://github.com/rusticata/der-parser.git | Mac, Linux |
| der_derive | 0.7.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/der/derive | Mac, Linux |
| deranged | 0.5.9 | MIT OR Apache-2.0 | https://github.com/jhpratt/deranged | Mac, Linux |
| des | 0.9.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/block-ciphers | Mac, Linux |
| digest | 0.10.7 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Linux |
| digest | 0.11.3 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Linux |
| displaydoc | 0.2.7 | MIT OR Apache-2.0 | https://github.com/yaahc/displaydoc | Mac, Linux |
| dunce | 1.0.5 | CC0-1.0 OR MIT-0 OR Apache-2.0 | https://gitlab.com/kornelski/dunce | Mac, Linux |
| ecdsa | 0.17.0-rc.22 | Apache-2.0 OR MIT | https://github.com/RustCrypto/signatures | Mac, Linux |
| ed25519 | 3.0.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/signatures | Mac, Linux |
| ed25519-dalek | 3.0.0-rc.1 | BSD-3-Clause | https://github.com/dalek-cryptography/curve25519-dalek/tree/main/ed25519-dalek | Mac, Linux |
| either | 1.19.0 | MIT OR Apache-2.0 | https://github.com/rayon-rs/either | Mac, Linux |
| elliptic-curve | 0.14.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/traits | Mac, Linux |
| equivalent | 1.0.3 | Apache-2.0 OR MIT | https://github.com/indexmap-rs/equivalent | Mac, Linux |
| ff | 0.14.0 | MIT/Apache-2.0 | https://github.com/zkcrypto/ff | Mac, Linux |
| find-msvc-tools | 0.1.16 | MIT OR Apache-2.0 | https://github.com/rust-lang/cc-rs | Mac, Linux |
| flagset | 0.4.7 | Apache-2.0 | https://github.com/enarx/flagset | Mac, Linux |
| flate2 | 1.1.11 | MIT OR Apache-2.0 | https://github.com/rust-lang/flate2-rs | Mac, Linux |
| fnv | 1.0.7 | Apache-2.0 / MIT | https://github.com/servo/rust-fnv | Mac, Linux |
| form_urlencoded | 1.2.3 | MIT OR Apache-2.0 | https://github.com/servo/rust-url | Mac, Linux |
| fs_extra | 1.3.0 | MIT | https://github.com/webdesus/fs_extra | Mac, Linux |
| funty | 2.0.0 | MIT | https://github.com/myrrlyn/funty | Mac, Linux |
| futures | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac |
| futures-channel | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Linux |
| futures-core | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Linux |
| futures-executor | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac |
| futures-io | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Linux |
| futures-macro | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Linux |
| futures-sink | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Linux |
| futures-task | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Linux |
| futures-util | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Linux |
| generic-array | 0.14.7 | MIT | https://github.com/fizyk20/generic-array.git | Mac, Linux |
| getrandom | 0.2.17 | MIT OR Apache-2.0 | https://github.com/rust-random/getrandom | Mac, Linux |
| getrandom | 0.3.4 | MIT OR Apache-2.0 | https://github.com/rust-random/getrandom | Mac, Linux |
| getrandom | 0.4.3 | MIT OR Apache-2.0 | https://github.com/rust-random/getrandom | Mac, Linux |
| ghash | 0.6.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/universal-hashes | Mac, Linux |
| group | 0.14.0 | MIT/Apache-2.0 | https://github.com/zkcrypto/group | Mac, Linux |
| h2 | 0.4.21 | MIT | https://github.com/hyperium/h2 | Mac, Linux |
| hash32 | 0.2.1 | MIT OR Apache-2.0 | https://github.com/japaric/hash32 | Mac, Linux |
| hashbrown | 0.17.2 | MIT OR Apache-2.0 | https://github.com/rust-lang/hashbrown | Mac, Linux |
| heapless | 0.7.17 | MIT OR Apache-2.0 | https://github.com/japaric/heapless | Mac, Linux |
| hex | 0.4.3 | MIT OR Apache-2.0 | https://github.com/KokaKiwi/rust-hex | Mac, Linux |
| hkdf | 0.13.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/KDFs/ | Mac, Linux |
| hmac | 0.13.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/MACs | Mac, Linux |
| http | 1.5.0 | MIT OR Apache-2.0 | https://github.com/hyperium/http | Mac, Linux |
| http-body | 1.1.0 | MIT | https://github.com/hyperium/http-body | Mac, Linux |
| http-body-util | 0.1.5 | MIT | https://github.com/hyperium/http-body | Mac, Linux |
| httparse | 1.10.1 | MIT OR Apache-2.0 | https://github.com/seanmonstar/httparse | Mac, Linux |
| hybrid-array | 0.4.15 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hybrid-array | Mac, Linux |
| hyper | 1.13.0 | MIT | https://github.com/hyperium/hyper | Mac, Linux |
| hyper-rustls | 0.27.10 | Apache-2.0 OR ISC OR MIT | https://github.com/rustls/hyper-rustls | Mac, Linux |
| hyper-util | 0.1.21 | MIT | https://github.com/hyperium/hyper-util | Mac, Linux |
| icu_collections | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| icu_locale_core | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| icu_normalizer | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| icu_normalizer_data | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| icu_properties | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| icu_properties_data | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| icu_provider | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| idna | 1.1.0 | MIT OR Apache-2.0 | https://github.com/servo/rust-url/ | Mac, Linux |
| idna_adapter | 1.2.2 | Apache-2.0 OR MIT | https://github.com/hsivonen/idna_adapter | Mac, Linux |
| indexmap | 2.14.2 | Apache-2.0 OR MIT | https://github.com/indexmap-rs/indexmap | Mac, Linux |
| inout | 0.2.6 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Linux |
| ipnet | 2.12.3 | MIT OR Apache-2.0 | https://github.com/krisprice/ipnet | Mac, Linux |
| ironrdp-acceptor | 0.10.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-ainput | 0.8.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-async | 0.10.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-cliprdr | 0.7.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-connector | 0.10.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-core | 0.2.1 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-displaycontrol | 0.8.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-dvc | 0.8.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-echo | 0.4.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-error | 0.2.1 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-graphics | 0.9.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-pdu | 0.9.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-rdpsnd | 0.9.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-server (copy with changes by gRDP, see above) | 0.13.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-svc | 0.8.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| ironrdp-tokio | 0.10.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Linux |
| iso7816 | 0.1.4 | Apache-2.0 OR MIT | https://github.com/trussed-dev/iso7816 | Mac, Linux |
| iso7816-tlv | 0.4.4 | ISC | https://github.com/jkowalsk/iso7816-tlv | Mac, Linux |
| itoa | 1.0.19 | MIT OR Apache-2.0 | https://github.com/dtolnay/itoa | Mac, Linux |
| jobserver | 0.1.35 | MIT OR Apache-2.0 | https://github.com/rust-lang/jobserver-rs | Mac, Linux |
| keccak | 0.2.2 | Apache-2.0 OR MIT | https://github.com/RustCrypto/sponges | Mac, Linux |
| libc | 0.2.191 | MIT OR Apache-2.0 | https://github.com/rust-lang/libc | Mac, Linux |
| libloading | 0.8.9 | ISC | https://github.com/nagisa/rust_libloading/ | Mac, Linux |
| libz-sys | 1.1.33 | MIT OR Apache-2.0 | https://github.com/rust-lang/libz-sys | Mac, Linux |
| litemap | 0.8.3 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| lock_api | 0.4.14 | MIT OR Apache-2.0 | https://github.com/Amanieu/parking_lot | Linux |
| log | 0.4.35 | MIT OR Apache-2.0 | https://github.com/rust-lang/log | Mac, Linux |
| md-5 | 0.10.6 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Linux |
| md-5 | 0.11.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Linux |
| md4 | 0.10.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Linux |
| memchr | 2.8.3 | Unlicense OR MIT | https://github.com/BurntSushi/memchr | Mac, Linux |
| minimal-lexical | 0.2.1 | MIT/Apache-2.0 | https://github.com/Alexhuszagh/minimal-lexical | Mac, Linux |
| miniz_oxide | 0.9.1 | MIT OR Zlib OR Apache-2.0 | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide | Mac, Linux |
| mio | 1.2.5 | MIT | https://github.com/tokio-rs/mio | Mac, Linux |
| nom | 7.1.3 | MIT | https://github.com/Geal/nom | Mac, Linux |
| num-bigint | 0.3.3 | MIT OR Apache-2.0 | https://github.com/rust-num/num-bigint | Mac, Linux |
| num-bigint | 0.4.8 | MIT OR Apache-2.0 | https://github.com/rust-num/num-bigint | Mac, Linux |
| num-conv | 0.2.2 | MIT OR Apache-2.0 | https://github.com/jhpratt/num-conv | Mac, Linux |
| num-derive | 0.4.2 | MIT OR Apache-2.0 | https://github.com/rust-num/num-derive | Mac, Linux |
| num-integer | 0.1.47 | MIT OR Apache-2.0 | https://github.com/rust-num/num-integer | Mac, Linux |
| num-traits | 0.2.19 | MIT OR Apache-2.0 | https://github.com/rust-num/num-traits | Mac, Linux |
| oid | 0.2.1 | MIT OR Apache-2.0 | https://github.com/UnnecessaryEngineering/oid | Mac, Linux |
| once_cell | 1.21.4 | MIT OR Apache-2.0 | https://github.com/matklad/once_cell | Mac, Linux |
| p256 | 0.14.0-rc.14 | Apache-2.0 OR MIT | https://github.com/RustCrypto/elliptic-curves | Mac, Linux |
| p384 | 0.14.0-rc.14 | Apache-2.0 OR MIT | https://github.com/RustCrypto/elliptic-curves | Mac, Linux |
| p521 | 0.14.0-rc.14 | Apache-2.0 OR MIT | https://github.com/RustCrypto/elliptic-curves | Mac, Linux |
| pbkdf2 | 0.13.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/password-hashes | Mac, Linux |
| pem-rfc7468 | 0.7.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/pem-rfc7468 | Mac, Linux |
| pem-rfc7468 | 1.0.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| percent-encoding | 2.3.2 | MIT OR Apache-2.0 | https://github.com/servo/rust-url/ | Mac, Linux |
| picky | 7.0.0-rc.25 | MIT OR Apache-2.0 | https://github.com/Devolutions/picky-rs | Mac, Linux |
| picky-asn1 | 0.10.2 | MIT OR Apache-2.0 | https://github.com/Devolutions/picky-rs | Mac, Linux |
| picky-asn1-der | 0.5.7 | MIT OR Apache-2.0 | https://github.com/Devolutions/picky-rs | Mac, Linux |
| picky-asn1-x509 | 0.15.6 | MIT OR Apache-2.0 | https://github.com/Devolutions/picky-rs | Mac, Linux |
| picky-krb | 0.12.4 | MIT OR Apache-2.0 | https://github.com/Devolutions/picky-rs | Mac, Linux |
| pin-project-lite | 0.2.18 | Apache-2.0 OR MIT | https://github.com/taiki-e/pin-project-lite | Mac, Linux |
| pin-utils | 0.1.1 | MIT OR Apache-2.0 | https://github.com/rust-lang/pin-utils | Mac |
| pkcs1 | 0.7.5 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/pkcs1 | Mac, Linux |
| pkcs1 | 0.8.0-rc.4 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| pkcs8 | 0.11.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| pkg-config | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/pkg-config-rs | Mac, Linux |
| polyval | 0.7.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/universal-hashes | Mac, Linux |
| potential_utf | 0.1.6 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| powerfmt | 0.2.1 | MIT OR Apache-2.0 | https://github.com/jhpratt/powerfmt | Mac, Linux |
| ppv-lite86 | 0.2.21 | MIT OR Apache-2.0 | https://github.com/cryptocorrosion/cryptocorrosion | Mac, Linux |
| primefield | 0.14.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/elliptic-curves | Mac, Linux |
| primeorder | 0.14.0-rc.14 | Apache-2.0 OR MIT | https://github.com/RustCrypto/elliptic-curves | Mac, Linux |
| proc-macro2 | 1.0.107 | MIT OR Apache-2.0 | https://github.com/dtolnay/proc-macro2 | Mac, Linux |
| qoicoubeh | 0.5.0 | MIT/Apache-2.0 | https://github.com/elmarco/qoi-rust | Mac, Linux |
| quote | 1.0.47 | MIT OR Apache-2.0 | https://github.com/dtolnay/quote | Mac, Linux |
| radium | 0.7.0 | MIT | https://github.com/bitvecto-rs/radium | Mac, Linux |
| rand | 0.10.4 | MIT OR Apache-2.0 | https://github.com/rust-random/rand | Mac, Linux |
| rand | 0.9.5 | MIT OR Apache-2.0 | https://github.com/rust-random/rand | Mac, Linux |
| rand_chacha | 0.9.0 | MIT OR Apache-2.0 | https://github.com/rust-random/rand | Mac, Linux |
| rand_core | 0.10.1 | MIT OR Apache-2.0 | https://github.com/rust-random/rand_core | Mac, Linux |
| rand_core | 0.9.5 | MIT OR Apache-2.0 | https://github.com/rust-random/rand | Mac, Linux |
| rayon | 1.12.0 | MIT OR Apache-2.0 | https://github.com/rayon-rs/rayon | Mac, Linux |
| rayon-core | 1.13.0 | MIT OR Apache-2.0 | https://github.com/rayon-rs/rayon | Mac, Linux |
| rc2 | 0.9.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/block-ciphers | Mac, Linux |
| reqwest | 0.12.28 | MIT OR Apache-2.0 | https://github.com/seanmonstar/reqwest | Mac, Linux |
| rfc6979 | 0.6.0-pre.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/signatures | Mac, Linux |
| ring | 0.17.14 | Apache-2.0 AND ISC | https://github.com/briansmith/ring | Mac, Linux |
| rsa | 0.10.0-rc.18 | MIT OR Apache-2.0 | https://github.com/RustCrypto/RSA | Mac, Linux |
| rustc_version | 0.4.1 | MIT OR Apache-2.0 | https://github.com/djc/rustc-version-rs | Mac, Linux |
| rustcrypto-ff | 0.14.0-rc.1 | MIT/Apache-2.0 | https://github.com/RustCrypto/ff | Mac, Linux |
| rustcrypto-ff_derive | 0.14.0-rc.0 | MIT/Apache-2.0 | https://github.com/zkcrypto/ff | Mac, Linux |
| rustcrypto-group | 0.14.0-rc.1 | MIT/Apache-2.0 | https://github.com/RustCrypto/group | Mac, Linux |
| rusticata-macros | 4.1.0 | MIT/Apache-2.0 | https://github.com/rusticata/rusticata-macros.git | Mac, Linux |
| rustls | 0.23.46 | Apache-2.0 OR ISC OR MIT | https://github.com/rustls/rustls | Mac, Linux |
| rustls-pemfile | 2.2.0 | Apache-2.0 OR ISC OR MIT | https://github.com/rustls/pemfile | Mac, Linux |
| rustls-pki-types | 1.16.0 | MIT OR Apache-2.0 | https://github.com/rustls/pki-types | Mac, Linux |
| rustls-webpki | 0.103.17 | ISC | https://github.com/rustls/webpki | Mac, Linux |
| ryu | 1.0.23 | Apache-2.0 OR BSL-1.0 | https://github.com/dtolnay/ryu | Mac, Linux |
| scopeguard | 1.2.0 | MIT OR Apache-2.0 | https://github.com/bluss/scopeguard | Linux |
| sec1 | 0.8.1 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| secrecy | 0.10.3 | Apache-2.0 OR MIT | https://github.com/iqlusioninc/crates/tree/main/secrecy | Mac, Linux |
| semver | 1.0.28 | MIT OR Apache-2.0 | https://github.com/dtolnay/semver | Mac, Linux |
| serde | 1.0.229 | MIT OR Apache-2.0 | https://github.com/serde-rs/serde | Mac, Linux |
| serde_bytes | 0.11.19 | MIT OR Apache-2.0 | https://github.com/serde-rs/bytes | Mac, Linux |
| serde_core | 1.0.229 | MIT OR Apache-2.0 | https://github.com/serde-rs/serde | Mac, Linux |
| serde_derive | 1.0.229 | MIT OR Apache-2.0 | https://github.com/serde-rs/serde | Mac, Linux |
| serde_json | 1.0.154 | MIT OR Apache-2.0 | https://github.com/serde-rs/json | Mac, Linux |
| serde_urlencoded | 0.7.1 | MIT/Apache-2.0 | https://github.com/nox/serde_urlencoded | Mac, Linux |
| serdect | 0.4.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| sha1 | 0.10.7 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Linux |
| sha1 | 0.11.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Linux |
| sha2 | 0.11.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Linux |
| sha3 | 0.12.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Linux |
| shlex | 2.0.1 | MIT OR Apache-2.0 | https://github.com/comex/rust-shlex | Mac, Linux |
| signature | 3.0.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/traits | Mac, Linux |
| simd-adler32 | 0.3.10 | MIT | https://github.com/mcountryman/simd-adler32 | Mac, Linux |
| slab | 0.4.12 | MIT | https://github.com/tokio-rs/slab | Mac, Linux |
| smallvec | 1.16.6 | MIT OR Apache-2.0 | https://github.com/smallvec/smallvec | Mac, Linux |
| socket2 | 0.6.5 | MIT OR Apache-2.0 | https://github.com/rust-lang/socket2 | Mac, Linux |
| spin | 0.9.9 | MIT | https://github.com/mvdnes/spin-rs.git | Linux |
| spki | 0.7.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/spki | Mac, Linux |
| spki | 0.8.1 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| sponge-cursor | 0.1.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Linux |
| sspi | 0.21.3 | MIT OR Apache-2.0 | https://github.com/devolutions/sspi-rs | Mac, Linux |
| stable_deref_trait | 1.2.1 | MIT OR Apache-2.0 | https://github.com/storyyeller/stable_deref_trait | Mac, Linux |
| subtle | 2.6.1 | BSD-3-Clause | https://github.com/dalek-cryptography/subtle | Mac, Linux |
| syn | 1.0.109 | MIT OR Apache-2.0 | https://github.com/dtolnay/syn | Mac, Linux |
| syn | 2.0.119 | MIT OR Apache-2.0 | https://github.com/dtolnay/syn | Mac, Linux |
| syn | 3.0.10 | MIT OR Apache-2.0 | https://github.com/dtolnay/syn | Mac, Linux |
| sync_wrapper | 1.0.2 | Apache-2.0 | https://github.com/Actyx/sync_wrapper | Mac, Linux |
| synstructure | 0.13.2 | MIT | https://github.com/mystor/synstructure | Mac, Linux |
| synstructure | 0.14.0 | MIT | https://github.com/mystor/synstructure | Mac, Linux |
| system-configuration | 0.7.0 | MIT OR Apache-2.0 | https://github.com/mullvad/system-configuration-rs | Mac |
| system-configuration-sys | 0.6.0 | MIT OR Apache-2.0 | https://github.com/mullvad/system-configuration-rs | Mac |
| tap | 1.0.1 | MIT | https://github.com/myrrlyn/tap | Mac, Linux |
| thiserror | 2.0.21 | MIT OR Apache-2.0 | https://github.com/dtolnay/thiserror | Mac, Linux |
| thiserror-impl | 2.0.21 | MIT OR Apache-2.0 | https://github.com/dtolnay/thiserror | Mac, Linux |
| time | 0.3.55 | MIT OR Apache-2.0 | https://github.com/time-rs/time | Mac, Linux |
| time-core | 0.1.9 | MIT OR Apache-2.0 | https://github.com/time-rs/time | Mac, Linux |
| time-macros | 0.2.32 | MIT OR Apache-2.0 | https://github.com/time-rs/time | Mac, Linux |
| tinystr | 0.8.5 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| tls_codec | 0.4.2 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| tls_codec_derive | 0.4.2 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Linux |
| tokio | 1.54.1 | MIT | https://github.com/tokio-rs/tokio | Mac, Linux |
| tokio-macros | 2.7.2 | MIT | https://github.com/tokio-rs/tokio | Mac, Linux |
| tokio-rustls | 0.26.6 | MIT OR Apache-2.0 | https://github.com/rustls/tokio-rustls | Mac, Linux |
| tokio-util | 0.7.20 | MIT | https://github.com/tokio-rs/tokio | Mac, Linux |
| tower | 0.5.3 | MIT | https://github.com/tower-rs/tower | Mac, Linux |
| tower-http | 0.6.11 | MIT | https://github.com/tower-rs/tower-http | Mac, Linux |
| tower-layer | 0.3.3 | MIT | https://github.com/tower-rs/tower | Mac, Linux |
| tower-service | 0.3.3 | MIT | https://github.com/tower-rs/tower | Mac, Linux |
| tracing | 0.1.44 | MIT | https://github.com/tokio-rs/tracing | Mac, Linux |
| tracing-attributes | 0.1.31 | MIT | https://github.com/tokio-rs/tracing | Mac, Linux |
| tracing-core | 0.1.36 | MIT | https://github.com/tokio-rs/tracing | Mac, Linux |
| try-lock | 0.2.5 | MIT | https://github.com/seanmonstar/try-lock | Mac, Linux |
| typenum | 1.20.1 | MIT OR Apache-2.0 | https://github.com/paholg/typenum | Mac, Linux |
| unicode-ident | 1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 | https://github.com/dtolnay/unicode-ident | Mac, Linux |
| universal-hash | 0.6.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Linux |
| untrusted | 0.9.0 | ISC | https://github.com/briansmith/untrusted | Mac, Linux |
| url | 2.5.9 | MIT OR Apache-2.0 | https://github.com/servo/rust-url | Mac, Linux |
| utf8_iter | 1.1.0 | Apache-2.0 OR MIT | https://github.com/hsivonen/utf8_iter | Mac, Linux |
| utf_types | 1.0.0 | Apache-2.0 OR MIT | https://github.com/hsivonen/utf_types | Mac, Linux |
| uuid | 1.29.3 | Apache-2.0 OR MIT | https://github.com/uuid-rs/uuid | Mac, Linux |
| vcpkg | 0.2.15 | MIT/Apache-2.0 | https://github.com/mcgoo/vcpkg-rs | Mac, Linux |
| version_check | 0.9.5 | MIT/Apache-2.0 | https://github.com/SergioBenitez/version_check | Mac, Linux |
| want | 0.3.2 | MIT | https://github.com/seanmonstar/want | Mac, Linux |
| widestring | 1.2.1 | MIT OR Apache-2.0 | https://github.com/VoidStarKat/widestring-rs | Mac, Linux |
| winscard | 0.3.3 | MIT/Apache-2.0 | https://github.com/devolutions/sspi-rs | Mac, Linux |
| writeable | 0.6.4 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| wyz | 0.5.1 | MIT | https://github.com/myrrlyn/wyz | Mac, Linux |
| x25519-dalek | 3.0.0-rc.1 | BSD-3-Clause | https://github.com/dalek-cryptography/curve25519-dalek/tree/main/x25519-dalek | Mac, Linux |
| x509-cert | 0.2.5 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/x509-cert | Mac, Linux |
| yoke | 0.8.4 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| yoke-derive | 0.8.4 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| yuv | 0.8.21 | BSD-3-Clause OR Apache-2.0 | https://github.com/awxkee/yuvutils-rs | Mac, Linux |
| zerocopy | 0.8.66 | BSD-2-Clause OR Apache-2.0 OR MIT | https://github.com/google/zerocopy | Mac, Linux |
| zerofrom | 0.1.8 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| zerofrom-derive | 0.1.8 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| zeroize | 1.9.2 | Apache-2.0 OR MIT | https://github.com/RustCrypto/utils | Mac, Linux |
| zeroize_derive | 1.5.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/utils | Mac, Linux |
| zerotrie | 0.2.5 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| zerovec | 0.11.9 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| zerovec-derive | 0.11.7 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Linux |
| zmij | 1.0.23 | MIT | https://github.com/dtolnay/zmij | Mac, Linux |
| zstd-safe | 7.4.2 | BSD-3-Clause | https://github.com/gyscos/zstd-rs | Mac, Linux |
| zstd-sys | 2.2.0+zstd.1.6.0 | BSD-3-Clause AND BSD-2-Clause | https://github.com/gyscos/zstd-rs | Mac, Linux |
