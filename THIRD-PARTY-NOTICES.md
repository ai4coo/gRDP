# Third-party notices

gRDP is our own code. For the RDP protocol it uses the open source libraries listed below, all
under permissive licenses (MIT, Apache-2.0, BSD, ISC, Unicode, Zlib and similar). Where a library
offers a choice (for example `MIT OR Apache-2.0`), gRDP uses it under MIT. The full license text
of each library is in its repository, linked in the table.

This list is made from gRDP's Cargo.lock for the Mac, Ubuntu and Windows builds and has 320
entries; the last column says which builds hold each one.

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

## ironrdp-acceptor, with a change by gRDP

gRDP carries a copy of `ironrdp-acceptor` 0.10.0 by Devolutions (same project and
licenses) with one change, in `src/credssp.rs`: the user name a client signs in with is compared
with the RDP login's without regard to upper and lower case, as Windows compares user names, and a
refused name's length is given in gRDP's log.

## The Windows installer

The Windows installer (`.msi`) is built with the [WiX Toolset](https://github.com/wixtoolset/wix)
and holds its small custom-action helper (`Wix4UtilCA`), which runs gRDP's setup scripts. The
WiX Toolset is under the Microsoft Reciprocal License (MS-RL); its source is in that repository.

## Ideas, not code

These projects were sources of ideas; gRDP contains no code from them:
macrdp by clintcan, Karabiner-DriverKit-VirtualHIDDevice by pqrs.org, and GNOME Remote Desktop.

## Libraries

| Component | Version | License | Repository | Builds |
|---|---|---|---|---|
| addchain | 0.2.2 | MIT OR Apache-2.0 | https://github.com/str4d/addchain | Mac, Ubuntu, Windows |
| adler2 | 2.0.1 | 0BSD OR MIT OR Apache-2.0 | https://github.com/oyvindln/adler2 | Mac, Ubuntu, Windows |
| aead | 0.6.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Ubuntu, Windows |
| aes | 0.9.4 | MIT OR Apache-2.0 | https://github.com/RustCrypto/block-ciphers | Mac, Ubuntu, Windows |
| aes-gcm | 0.11.0-rc.4 | Apache-2.0 OR MIT | https://github.com/RustCrypto/AEADs | Mac, Ubuntu, Windows |
| aes-kw | 0.3.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/key-wraps | Mac, Ubuntu, Windows |
| anyhow | 1.0.105 | MIT OR Apache-2.0 | https://github.com/dtolnay/anyhow | Mac, Ubuntu, Windows |
| asn1-rs | 0.7.2 | MIT OR Apache-2.0 | https://github.com/rusticata/asn1-rs.git | Mac, Ubuntu, Windows |
| asn1-rs-derive | 0.6.0 | MIT OR Apache-2.0 | https://github.com/rusticata/asn1-rs.git | Mac, Ubuntu, Windows |
| asn1-rs-impl | 0.2.0 | MIT/Apache-2.0 | https://github.com/rusticata/asn1-rs.git | Mac, Ubuntu, Windows |
| async-dnssd | 0.5.1 | MIT | https://github.com/stbuehler/rust-async-dnssd | Mac |
| async-recursion | 1.2.0 | MIT OR Apache-2.0 | https://github.com/dcchut/async-recursion | Mac, Ubuntu, Windows |
| async-trait | 0.1.92 | MIT OR Apache-2.0 | https://github.com/dtolnay/async-trait | Mac, Ubuntu, Windows |
| atomic-waker | 1.1.2 | Apache-2.0 OR MIT | https://github.com/smol-rs/atomic-waker | Mac, Ubuntu, Windows |
| autocfg | 1.5.1 | Apache-2.0 OR MIT | https://github.com/cuviper/autocfg | Mac, Ubuntu, Windows |
| aws-lc-rs | 1.19.0 | ISC AND (Apache-2.0 OR ISC) | https://github.com/aws/aws-lc-rs | Mac, Ubuntu, Windows |
| aws-lc-sys | 0.47.0 | ISC AND (Apache-2.0 OR ISC) AND Apache-2.0 AND MIT AND BSD-3-Clause AND (Apache-2.0 OR ISC OR MIT) AND (Apache-2.0 OR ISC OR MIT-0) | https://github.com/aws/aws-lc-rs | Mac, Ubuntu, Windows |
| base16ct | 1.0.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| base64 | 0.22.1 | MIT OR Apache-2.0 | https://github.com/marshallpierce/rust-base64 | Mac, Ubuntu, Windows |
| base64 | 0.23.1 | MIT OR Apache-2.0 | https://github.com/marshallpierce/rust-base64 | Mac, Ubuntu, Windows |
| base64ct | 1.8.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| bit_field | 0.10.4 | MIT OR Apache-2.0 | https://github.com/phil-opp/rust-bit-field | Mac, Ubuntu, Windows |
| bitflags | 1.3.2 | MIT/Apache-2.0 | https://github.com/bitflags/bitflags | Mac |
| bitflags | 2.13.2 | MIT OR Apache-2.0 | https://github.com/bitflags/bitflags | Mac, Ubuntu, Windows |
| bitvec | 1.1.1 | MIT | https://github.com/bitvecto-rs/bitvec | Mac, Ubuntu, Windows |
| block-buffer | 0.10.4 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| block-buffer | 0.12.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| block-padding | 0.4.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| bytemuck | 1.25.2 | Zlib OR Apache-2.0 OR MIT | https://github.com/Lokathor/bytemuck | Mac, Ubuntu, Windows |
| byteorder | 1.5.0 | Unlicense OR MIT | https://github.com/BurntSushi/byteorder | Mac, Ubuntu, Windows |
| bytes | 1.12.2 | MIT | https://github.com/tokio-rs/bytes | Mac, Ubuntu, Windows |
| cbc | 0.2.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/block-modes | Mac, Ubuntu, Windows |
| cc | 1.12.0 | MIT OR Apache-2.0 | https://github.com/rust-lang/cc-rs | Mac, Ubuntu, Windows |
| cfg-if | 1.0.5 | MIT OR Apache-2.0 | https://github.com/rust-lang/cfg-if | Mac, Ubuntu, Windows |
| chacha20 | 0.10.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/stream-ciphers | Mac, Ubuntu, Windows |
| cipher | 0.5.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Ubuntu, Windows |
| cmake | 0.1.58 | MIT OR Apache-2.0 | https://github.com/rust-lang/cmake-rs | Mac, Ubuntu, Windows |
| cmov | 0.5.4 | Apache-2.0 OR MIT | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| const-oid | 0.10.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| const-oid | 0.9.6 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/const-oid | Mac, Ubuntu, Windows |
| core-foundation | 0.9.4 | MIT OR Apache-2.0 | https://github.com/servo/core-foundation-rs | Mac |
| core-foundation-sys | 0.8.7 | MIT OR Apache-2.0 | https://github.com/servo/core-foundation-rs | Mac |
| cpubits | 0.1.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| cpufeatures | 0.2.17 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| cpufeatures | 0.3.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| crc32fast | 1.5.6 | MIT OR Apache-2.0 | https://github.com/srijs/rust-crc32fast | Mac, Ubuntu, Windows |
| crossbeam-deque | 0.8.8 | MIT OR Apache-2.0 | https://github.com/crossbeam-rs/crossbeam | Mac, Ubuntu, Windows |
| crossbeam-epoch | 0.9.21 | MIT OR Apache-2.0 | https://github.com/crossbeam-rs/crossbeam | Mac, Ubuntu, Windows |
| crossbeam-utils | 0.8.23 | MIT OR Apache-2.0 | https://github.com/crossbeam-rs/crossbeam | Mac, Ubuntu, Windows |
| crypto-bigint | 0.7.11 | Apache-2.0 OR MIT | https://github.com/RustCrypto/crypto-bigint | Mac, Ubuntu, Windows |
| crypto-common | 0.1.7 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Ubuntu, Windows |
| crypto-common | 0.2.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Ubuntu, Windows |
| crypto-mac | 0.11.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Ubuntu, Windows |
| crypto-primes | 0.7.2 | Apache-2.0 OR MIT | https://github.com/entropyxyz/crypto-primes | Mac, Ubuntu, Windows |
| cryptoki | 0.12.1 | Apache-2.0 | https://github.com/parallaxsecond/rust-cryptoki | Mac, Ubuntu, Windows |
| cryptoki-sys | 0.5.0 | Apache-2.0 | https://github.com/parallaxsecond/rust-cryptoki | Mac, Ubuntu, Windows |
| ctr | 0.10.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/block-modes | Mac, Ubuntu, Windows |
| ctutils | 0.4.8 | Apache-2.0 OR MIT | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| curve25519-dalek | 5.0.0-rc.1 | BSD-3-Clause | https://github.com/dalek-cryptography/curve25519-dalek/tree/main/curve25519-dalek | Mac, Ubuntu, Windows |
| curve25519-dalek-derive | 0.1.1 | MIT/Apache-2.0 | https://github.com/dalek-cryptography/curve25519-dalek | Ubuntu, Windows |
| der | 0.7.10 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/der | Mac, Ubuntu, Windows |
| der | 0.8.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| der-parser | 10.0.0 | MIT OR Apache-2.0 | https://github.com/rusticata/der-parser.git | Mac, Ubuntu, Windows |
| der_derive | 0.7.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/der/derive | Mac, Ubuntu, Windows |
| deranged | 0.5.9 | MIT OR Apache-2.0 | https://github.com/jhpratt/deranged | Mac, Ubuntu, Windows |
| des | 0.9.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/block-ciphers | Mac, Ubuntu, Windows |
| digest | 0.10.7 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Ubuntu, Windows |
| digest | 0.11.3 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Ubuntu, Windows |
| displaydoc | 0.2.7 | MIT OR Apache-2.0 | https://github.com/yaahc/displaydoc | Mac, Ubuntu, Windows |
| dunce | 1.0.5 | CC0-1.0 OR MIT-0 OR Apache-2.0 | https://gitlab.com/kornelski/dunce | Mac, Ubuntu, Windows |
| ecdsa | 0.17.0-rc.22 | Apache-2.0 OR MIT | https://github.com/RustCrypto/signatures | Mac, Ubuntu, Windows |
| ed25519 | 3.0.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/signatures | Mac, Ubuntu, Windows |
| ed25519-dalek | 3.0.0-rc.1 | BSD-3-Clause | https://github.com/dalek-cryptography/curve25519-dalek/tree/main/ed25519-dalek | Mac, Ubuntu, Windows |
| either | 1.19.0 | MIT OR Apache-2.0 | https://github.com/rayon-rs/either | Mac, Ubuntu, Windows |
| elliptic-curve | 0.14.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/traits | Mac, Ubuntu, Windows |
| equivalent | 1.0.3 | Apache-2.0 OR MIT | https://github.com/indexmap-rs/equivalent | Mac, Ubuntu, Windows |
| ff | 0.14.0 | MIT/Apache-2.0 | https://github.com/zkcrypto/ff | Mac, Ubuntu, Windows |
| find-msvc-tools | 0.1.16 | MIT OR Apache-2.0 | https://github.com/rust-lang/cc-rs | Mac, Ubuntu, Windows |
| flagset | 0.4.7 | Apache-2.0 | https://github.com/enarx/flagset | Mac, Ubuntu, Windows |
| flate2 | 1.1.11 | MIT OR Apache-2.0 | https://github.com/rust-lang/flate2-rs | Mac, Ubuntu, Windows |
| fnv | 1.0.7 | Apache-2.0 / MIT | https://github.com/servo/rust-fnv | Mac, Ubuntu, Windows |
| form_urlencoded | 1.2.3 | MIT OR Apache-2.0 | https://github.com/servo/rust-url | Mac, Ubuntu, Windows |
| fs_extra | 1.3.0 | MIT | https://github.com/webdesus/fs_extra | Mac, Ubuntu, Windows |
| funty | 2.0.0 | MIT | https://github.com/myrrlyn/funty | Mac, Ubuntu, Windows |
| futures | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac |
| futures-channel | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Ubuntu, Windows |
| futures-core | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Ubuntu, Windows |
| futures-executor | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac |
| futures-io | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Ubuntu, Windows |
| futures-macro | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Ubuntu, Windows |
| futures-sink | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Ubuntu, Windows |
| futures-task | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Ubuntu, Windows |
| futures-util | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/futures-rs | Mac, Ubuntu, Windows |
| generic-array | 0.14.7 | MIT | https://github.com/fizyk20/generic-array.git | Mac, Ubuntu, Windows |
| getrandom | 0.2.17 | MIT OR Apache-2.0 | https://github.com/rust-random/getrandom | Mac, Ubuntu, Windows |
| getrandom | 0.3.4 | MIT OR Apache-2.0 | https://github.com/rust-random/getrandom | Mac, Ubuntu, Windows |
| getrandom | 0.4.3 | MIT OR Apache-2.0 | https://github.com/rust-random/getrandom | Mac, Ubuntu, Windows |
| ghash | 0.6.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/universal-hashes | Mac, Ubuntu, Windows |
| group | 0.14.0 | MIT/Apache-2.0 | https://github.com/zkcrypto/group | Mac, Ubuntu, Windows |
| h2 | 0.4.21 | MIT | https://github.com/hyperium/h2 | Mac, Ubuntu, Windows |
| hash32 | 0.2.1 | MIT OR Apache-2.0 | https://github.com/japaric/hash32 | Mac, Ubuntu, Windows |
| hashbrown | 0.17.2 | MIT OR Apache-2.0 | https://github.com/rust-lang/hashbrown | Mac, Ubuntu, Windows |
| heapless | 0.7.17 | MIT OR Apache-2.0 | https://github.com/japaric/heapless | Mac, Ubuntu, Windows |
| hex | 0.4.3 | MIT OR Apache-2.0 | https://github.com/KokaKiwi/rust-hex | Mac, Ubuntu, Windows |
| hkdf | 0.13.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/KDFs/ | Mac, Ubuntu, Windows |
| hmac | 0.13.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/MACs | Mac, Ubuntu, Windows |
| http | 1.5.0 | MIT OR Apache-2.0 | https://github.com/hyperium/http | Mac, Ubuntu, Windows |
| http-body | 1.1.0 | MIT | https://github.com/hyperium/http-body | Mac, Ubuntu, Windows |
| http-body-util | 0.1.5 | MIT | https://github.com/hyperium/http-body | Mac, Ubuntu, Windows |
| httparse | 1.10.1 | MIT OR Apache-2.0 | https://github.com/seanmonstar/httparse | Mac, Ubuntu, Windows |
| hybrid-array | 0.4.15 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hybrid-array | Mac, Ubuntu, Windows |
| hyper | 1.13.0 | MIT | https://github.com/hyperium/hyper | Mac, Ubuntu, Windows |
| hyper-rustls | 0.27.10 | Apache-2.0 OR ISC OR MIT | https://github.com/rustls/hyper-rustls | Mac, Ubuntu, Windows |
| hyper-util | 0.1.21 | MIT | https://github.com/hyperium/hyper-util | Mac, Ubuntu, Windows |
| icu_collections | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| icu_locale_core | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| icu_normalizer | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| icu_normalizer_data | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| icu_properties | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| icu_properties_data | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| icu_provider | 2.4.0 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| idna | 1.1.0 | MIT OR Apache-2.0 | https://github.com/servo/rust-url/ | Mac, Ubuntu, Windows |
| idna_adapter | 1.2.2 | Apache-2.0 OR MIT | https://github.com/hsivonen/idna_adapter | Mac, Ubuntu, Windows |
| indexmap | 2.14.2 | Apache-2.0 OR MIT | https://github.com/indexmap-rs/indexmap | Mac, Ubuntu, Windows |
| inout | 0.2.6 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| ipnet | 2.12.3 | MIT OR Apache-2.0 | https://github.com/krisprice/ipnet | Mac, Ubuntu, Windows |
| ironrdp-acceptor (copy with a change by gRDP, see above) | 0.10.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-ainput | 0.8.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-async | 0.10.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-cliprdr | 0.7.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-connector | 0.10.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-core | 0.2.1 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-displaycontrol | 0.8.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-dvc | 0.8.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-echo | 0.4.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-error | 0.2.1 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-graphics | 0.9.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-pdu | 0.9.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-rdpsnd | 0.9.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-server (copy with changes by gRDP, see below) | 0.13.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-svc | 0.8.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| ironrdp-tokio | 0.10.0 | MIT OR Apache-2.0 | https://github.com/Devolutions/IronRDP | Mac, Ubuntu, Windows |
| iso7816 | 0.1.4 | Apache-2.0 OR MIT | https://github.com/trussed-dev/iso7816 | Mac, Ubuntu, Windows |
| iso7816-tlv | 0.4.4 | ISC | https://github.com/jkowalsk/iso7816-tlv | Mac, Ubuntu, Windows |
| itoa | 1.0.19 | MIT OR Apache-2.0 | https://github.com/dtolnay/itoa | Mac, Ubuntu, Windows |
| jobserver | 0.1.35 | MIT OR Apache-2.0 | https://github.com/rust-lang/jobserver-rs | Mac, Ubuntu, Windows |
| keccak | 0.2.2 | Apache-2.0 OR MIT | https://github.com/RustCrypto/sponges | Mac, Ubuntu, Windows |
| libc | 0.2.191 | MIT OR Apache-2.0 | https://github.com/rust-lang/libc | Mac, Ubuntu, Windows |
| libloading | 0.8.9 | ISC | https://github.com/nagisa/rust_libloading/ | Mac, Ubuntu, Windows |
| libz-sys | 1.1.33 | MIT OR Apache-2.0 | https://github.com/rust-lang/libz-sys | Mac, Ubuntu, Windows |
| litemap | 0.8.3 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| lock_api | 0.4.14 | MIT OR Apache-2.0 | https://github.com/Amanieu/parking_lot | Ubuntu, Windows |
| log | 0.4.35 | MIT OR Apache-2.0 | https://github.com/rust-lang/log | Mac, Ubuntu, Windows |
| md-5 | 0.10.6 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Ubuntu, Windows |
| md-5 | 0.11.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Ubuntu, Windows |
| md4 | 0.10.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Ubuntu, Windows |
| memchr | 2.8.3 | Unlicense OR MIT | https://github.com/BurntSushi/memchr | Mac, Ubuntu, Windows |
| minimal-lexical | 0.2.1 | MIT/Apache-2.0 | https://github.com/Alexhuszagh/minimal-lexical | Mac, Ubuntu, Windows |
| miniz_oxide | 0.9.1 | MIT OR Zlib OR Apache-2.0 | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide | Mac, Ubuntu, Windows |
| mio | 1.2.5 | MIT | https://github.com/tokio-rs/mio | Mac, Ubuntu, Windows |
| nom | 7.1.3 | MIT | https://github.com/Geal/nom | Mac, Ubuntu, Windows |
| num-bigint | 0.3.3 | MIT OR Apache-2.0 | https://github.com/rust-num/num-bigint | Mac, Ubuntu, Windows |
| num-bigint | 0.4.8 | MIT OR Apache-2.0 | https://github.com/rust-num/num-bigint | Mac, Ubuntu, Windows |
| num-conv | 0.2.2 | MIT OR Apache-2.0 | https://github.com/jhpratt/num-conv | Mac, Ubuntu, Windows |
| num-derive | 0.4.2 | MIT OR Apache-2.0 | https://github.com/rust-num/num-derive | Mac, Ubuntu, Windows |
| num-integer | 0.1.47 | MIT OR Apache-2.0 | https://github.com/rust-num/num-integer | Mac, Ubuntu, Windows |
| num-traits | 0.2.19 | MIT OR Apache-2.0 | https://github.com/rust-num/num-traits | Mac, Ubuntu, Windows |
| oid | 0.2.1 | MIT OR Apache-2.0 | https://github.com/UnnecessaryEngineering/oid | Mac, Ubuntu, Windows |
| once_cell | 1.21.4 | MIT OR Apache-2.0 | https://github.com/matklad/once_cell | Mac, Ubuntu, Windows |
| p256 | 0.14.0-rc.14 | Apache-2.0 OR MIT | https://github.com/RustCrypto/elliptic-curves | Mac, Ubuntu, Windows |
| p384 | 0.14.0-rc.14 | Apache-2.0 OR MIT | https://github.com/RustCrypto/elliptic-curves | Mac, Ubuntu, Windows |
| p521 | 0.14.0-rc.14 | Apache-2.0 OR MIT | https://github.com/RustCrypto/elliptic-curves | Mac, Ubuntu, Windows |
| pbkdf2 | 0.13.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/password-hashes | Mac, Ubuntu, Windows |
| pem-rfc7468 | 0.7.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/pem-rfc7468 | Mac, Ubuntu, Windows |
| pem-rfc7468 | 1.0.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| percent-encoding | 2.3.2 | MIT OR Apache-2.0 | https://github.com/servo/rust-url/ | Mac, Ubuntu, Windows |
| picky | 7.0.0-rc.25 | MIT OR Apache-2.0 | https://github.com/Devolutions/picky-rs | Mac, Ubuntu, Windows |
| picky-asn1 | 0.10.2 | MIT OR Apache-2.0 | https://github.com/Devolutions/picky-rs | Mac, Ubuntu, Windows |
| picky-asn1-der | 0.5.7 | MIT OR Apache-2.0 | https://github.com/Devolutions/picky-rs | Mac, Ubuntu, Windows |
| picky-asn1-x509 | 0.15.6 | MIT OR Apache-2.0 | https://github.com/Devolutions/picky-rs | Mac, Ubuntu, Windows |
| picky-krb | 0.12.4 | MIT OR Apache-2.0 | https://github.com/Devolutions/picky-rs | Mac, Ubuntu, Windows |
| pin-project-lite | 0.2.18 | Apache-2.0 OR MIT | https://github.com/taiki-e/pin-project-lite | Mac, Ubuntu, Windows |
| pin-utils | 0.1.1 | MIT OR Apache-2.0 | https://github.com/rust-lang/pin-utils | Mac |
| pkcs1 | 0.7.5 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/pkcs1 | Mac, Ubuntu, Windows |
| pkcs1 | 0.8.0-rc.4 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| pkcs8 | 0.11.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| pkg-config | 0.3.34 | MIT OR Apache-2.0 | https://github.com/rust-lang/pkg-config-rs | Mac, Ubuntu, Windows |
| polyval | 0.7.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/universal-hashes | Mac, Ubuntu, Windows |
| potential_utf | 0.1.6 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| powerfmt | 0.2.1 | MIT OR Apache-2.0 | https://github.com/jhpratt/powerfmt | Mac, Ubuntu, Windows |
| ppv-lite86 | 0.2.21 | MIT OR Apache-2.0 | https://github.com/cryptocorrosion/cryptocorrosion | Mac, Ubuntu, Windows |
| primefield | 0.14.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/elliptic-curves | Mac, Ubuntu, Windows |
| primeorder | 0.14.0-rc.14 | Apache-2.0 OR MIT | https://github.com/RustCrypto/elliptic-curves | Mac, Ubuntu, Windows |
| proc-macro2 | 1.0.107 | MIT OR Apache-2.0 | https://github.com/dtolnay/proc-macro2 | Mac, Ubuntu, Windows |
| qoicoubeh | 0.5.0 | MIT/Apache-2.0 | https://github.com/elmarco/qoi-rust | Mac, Ubuntu, Windows |
| quote | 1.0.47 | MIT OR Apache-2.0 | https://github.com/dtolnay/quote | Mac, Ubuntu, Windows |
| radium | 0.7.0 | MIT | https://github.com/bitvecto-rs/radium | Mac, Ubuntu, Windows |
| rand | 0.10.4 | MIT OR Apache-2.0 | https://github.com/rust-random/rand | Mac, Ubuntu, Windows |
| rand | 0.9.5 | MIT OR Apache-2.0 | https://github.com/rust-random/rand | Mac, Ubuntu, Windows |
| rand_chacha | 0.9.0 | MIT OR Apache-2.0 | https://github.com/rust-random/rand | Mac, Ubuntu, Windows |
| rand_core | 0.10.1 | MIT OR Apache-2.0 | https://github.com/rust-random/rand_core | Mac, Ubuntu, Windows |
| rand_core | 0.9.5 | MIT OR Apache-2.0 | https://github.com/rust-random/rand | Mac, Ubuntu, Windows |
| rayon | 1.12.0 | MIT OR Apache-2.0 | https://github.com/rayon-rs/rayon | Mac, Ubuntu, Windows |
| rayon-core | 1.13.0 | MIT OR Apache-2.0 | https://github.com/rayon-rs/rayon | Mac, Ubuntu, Windows |
| rc2 | 0.9.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/block-ciphers | Mac, Ubuntu, Windows |
| reqwest | 0.12.28 | MIT OR Apache-2.0 | https://github.com/seanmonstar/reqwest | Mac, Ubuntu, Windows |
| rfc6979 | 0.6.0-pre.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/signatures | Mac, Ubuntu, Windows |
| ring | 0.17.14 | Apache-2.0 AND ISC | https://github.com/briansmith/ring | Mac, Ubuntu, Windows |
| rsa | 0.10.0-rc.18 | MIT OR Apache-2.0 | https://github.com/RustCrypto/RSA | Mac, Ubuntu, Windows |
| rustc_version | 0.4.1 | MIT OR Apache-2.0 | https://github.com/djc/rustc-version-rs | Mac, Ubuntu, Windows |
| rustcrypto-ff | 0.14.0-rc.1 | MIT/Apache-2.0 | https://github.com/RustCrypto/ff | Mac, Ubuntu, Windows |
| rustcrypto-ff_derive | 0.14.0-rc.0 | MIT/Apache-2.0 | https://github.com/zkcrypto/ff | Mac, Ubuntu, Windows |
| rustcrypto-group | 0.14.0-rc.1 | MIT/Apache-2.0 | https://github.com/RustCrypto/group | Mac, Ubuntu, Windows |
| rusticata-macros | 4.1.0 | MIT/Apache-2.0 | https://github.com/rusticata/rusticata-macros.git | Mac, Ubuntu, Windows |
| rustls | 0.23.46 | Apache-2.0 OR ISC OR MIT | https://github.com/rustls/rustls | Mac, Ubuntu, Windows |
| rustls-pemfile | 2.2.0 | Apache-2.0 OR ISC OR MIT | https://github.com/rustls/pemfile | Mac, Ubuntu, Windows |
| rustls-pki-types | 1.16.0 | MIT OR Apache-2.0 | https://github.com/rustls/pki-types | Mac, Ubuntu, Windows |
| rustls-webpki | 0.103.17 | ISC | https://github.com/rustls/webpki | Mac, Ubuntu, Windows |
| ryu | 1.0.23 | Apache-2.0 OR BSL-1.0 | https://github.com/dtolnay/ryu | Mac, Ubuntu, Windows |
| scopeguard | 1.2.0 | MIT OR Apache-2.0 | https://github.com/bluss/scopeguard | Ubuntu, Windows |
| sec1 | 0.8.1 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| secrecy | 0.10.3 | Apache-2.0 OR MIT | https://github.com/iqlusioninc/crates/tree/main/secrecy | Mac, Ubuntu, Windows |
| semver | 1.0.28 | MIT OR Apache-2.0 | https://github.com/dtolnay/semver | Mac, Ubuntu, Windows |
| serde | 1.0.229 | MIT OR Apache-2.0 | https://github.com/serde-rs/serde | Mac, Ubuntu, Windows |
| serde_bytes | 0.11.19 | MIT OR Apache-2.0 | https://github.com/serde-rs/bytes | Mac, Ubuntu, Windows |
| serde_core | 1.0.229 | MIT OR Apache-2.0 | https://github.com/serde-rs/serde | Mac, Ubuntu, Windows |
| serde_derive | 1.0.229 | MIT OR Apache-2.0 | https://github.com/serde-rs/serde | Mac, Ubuntu, Windows |
| serde_json | 1.0.154 | MIT OR Apache-2.0 | https://github.com/serde-rs/json | Mac, Ubuntu, Windows |
| serde_urlencoded | 0.7.1 | MIT/Apache-2.0 | https://github.com/nox/serde_urlencoded | Mac, Ubuntu, Windows |
| serdect | 0.4.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| sha1 | 0.10.7 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Ubuntu, Windows |
| sha1 | 0.11.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Ubuntu, Windows |
| sha2 | 0.11.2 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Ubuntu, Windows |
| sha3 | 0.12.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/hashes | Mac, Ubuntu, Windows |
| shlex | 2.0.1 | MIT OR Apache-2.0 | https://github.com/comex/rust-shlex | Mac, Ubuntu, Windows |
| signature | 3.0.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/traits | Mac, Ubuntu, Windows |
| simd-adler32 | 0.3.10 | MIT | https://github.com/mcountryman/simd-adler32 | Mac, Ubuntu, Windows |
| slab | 0.4.12 | MIT | https://github.com/tokio-rs/slab | Mac, Ubuntu, Windows |
| smallvec | 1.16.6 | MIT OR Apache-2.0 | https://github.com/smallvec/smallvec | Mac, Ubuntu, Windows |
| socket2 | 0.6.5 | MIT OR Apache-2.0 | https://github.com/rust-lang/socket2 | Mac, Ubuntu, Windows |
| spin | 0.9.9 | MIT | https://github.com/mvdnes/spin-rs.git | Ubuntu, Windows |
| spki | 0.7.3 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/spki | Mac, Ubuntu, Windows |
| spki | 0.8.1 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| sponge-cursor | 0.1.0 | MIT OR Apache-2.0 | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| sspi | 0.21.3 | MIT OR Apache-2.0 | https://github.com/devolutions/sspi-rs | Mac, Ubuntu, Windows |
| stable_deref_trait | 1.2.1 | MIT OR Apache-2.0 | https://github.com/storyyeller/stable_deref_trait | Mac, Ubuntu, Windows |
| subtle | 2.6.1 | BSD-3-Clause | https://github.com/dalek-cryptography/subtle | Mac, Ubuntu, Windows |
| syn | 1.0.109 | MIT OR Apache-2.0 | https://github.com/dtolnay/syn | Mac, Ubuntu, Windows |
| syn | 2.0.119 | MIT OR Apache-2.0 | https://github.com/dtolnay/syn | Mac, Ubuntu, Windows |
| syn | 3.0.10 | MIT OR Apache-2.0 | https://github.com/dtolnay/syn | Mac, Ubuntu, Windows |
| sync_wrapper | 1.0.2 | Apache-2.0 | https://github.com/Actyx/sync_wrapper | Mac, Ubuntu, Windows |
| synstructure | 0.13.2 | MIT | https://github.com/mystor/synstructure | Mac, Ubuntu, Windows |
| synstructure | 0.14.0 | MIT | https://github.com/mystor/synstructure | Mac, Ubuntu, Windows |
| system-configuration | 0.7.0 | MIT OR Apache-2.0 | https://github.com/mullvad/system-configuration-rs | Mac |
| system-configuration-sys | 0.6.0 | MIT OR Apache-2.0 | https://github.com/mullvad/system-configuration-rs | Mac |
| tap | 1.0.1 | MIT | https://github.com/myrrlyn/tap | Mac, Ubuntu, Windows |
| thiserror | 2.0.21 | MIT OR Apache-2.0 | https://github.com/dtolnay/thiserror | Mac, Ubuntu, Windows |
| thiserror-impl | 2.0.21 | MIT OR Apache-2.0 | https://github.com/dtolnay/thiserror | Mac, Ubuntu, Windows |
| time | 0.3.55 | MIT OR Apache-2.0 | https://github.com/time-rs/time | Mac, Ubuntu, Windows |
| time-core | 0.1.9 | MIT OR Apache-2.0 | https://github.com/time-rs/time | Mac, Ubuntu, Windows |
| time-macros | 0.2.32 | MIT OR Apache-2.0 | https://github.com/time-rs/time | Mac, Ubuntu, Windows |
| tinystr | 0.8.5 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| tls_codec | 0.4.2 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| tls_codec_derive | 0.4.2 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats | Mac, Ubuntu, Windows |
| tokio | 1.54.1 | MIT | https://github.com/tokio-rs/tokio | Mac, Ubuntu, Windows |
| tokio-macros | 2.7.2 | MIT | https://github.com/tokio-rs/tokio | Mac, Ubuntu, Windows |
| tokio-rustls | 0.26.6 | MIT OR Apache-2.0 | https://github.com/rustls/tokio-rustls | Mac, Ubuntu, Windows |
| tokio-util | 0.7.20 | MIT | https://github.com/tokio-rs/tokio | Mac, Ubuntu, Windows |
| tower | 0.5.3 | MIT | https://github.com/tower-rs/tower | Mac, Ubuntu, Windows |
| tower-http | 0.6.11 | MIT | https://github.com/tower-rs/tower-http | Mac, Ubuntu, Windows |
| tower-layer | 0.3.3 | MIT | https://github.com/tower-rs/tower | Mac, Ubuntu, Windows |
| tower-service | 0.3.3 | MIT | https://github.com/tower-rs/tower | Mac, Ubuntu, Windows |
| tracing | 0.1.44 | MIT | https://github.com/tokio-rs/tracing | Mac, Ubuntu, Windows |
| tracing-attributes | 0.1.31 | MIT | https://github.com/tokio-rs/tracing | Mac, Ubuntu, Windows |
| tracing-core | 0.1.36 | MIT | https://github.com/tokio-rs/tracing | Mac, Ubuntu, Windows |
| try-lock | 0.2.5 | MIT | https://github.com/seanmonstar/try-lock | Mac, Ubuntu, Windows |
| typenum | 1.20.1 | MIT OR Apache-2.0 | https://github.com/paholg/typenum | Mac, Ubuntu, Windows |
| unicode-ident | 1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 | https://github.com/dtolnay/unicode-ident | Mac, Ubuntu, Windows |
| universal-hash | 0.6.1 | MIT OR Apache-2.0 | https://github.com/RustCrypto/traits | Mac, Ubuntu, Windows |
| untrusted | 0.9.0 | ISC | https://github.com/briansmith/untrusted | Mac, Ubuntu, Windows |
| url | 2.5.9 | MIT OR Apache-2.0 | https://github.com/servo/rust-url | Mac, Ubuntu, Windows |
| utf8_iter | 1.1.0 | Apache-2.0 OR MIT | https://github.com/hsivonen/utf8_iter | Mac, Ubuntu, Windows |
| utf_types | 1.0.0 | Apache-2.0 OR MIT | https://github.com/hsivonen/utf_types | Mac, Ubuntu, Windows |
| uuid | 1.29.3 | Apache-2.0 OR MIT | https://github.com/uuid-rs/uuid | Mac, Ubuntu, Windows |
| vcpkg | 0.2.15 | MIT/Apache-2.0 | https://github.com/mcgoo/vcpkg-rs | Mac, Ubuntu, Windows |
| version_check | 0.9.5 | MIT/Apache-2.0 | https://github.com/SergioBenitez/version_check | Mac, Ubuntu, Windows |
| want | 0.3.2 | MIT | https://github.com/seanmonstar/want | Mac, Ubuntu, Windows |
| widestring | 1.2.1 | MIT OR Apache-2.0 | https://github.com/VoidStarKat/widestring-rs | Mac, Ubuntu, Windows |
| windows | 0.62.2 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-collections | 0.3.2 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-core | 0.62.2 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-future | 0.3.2 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-implement | 0.60.2 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-interface | 0.59.3 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-link | 0.2.1 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-numerics | 0.3.1 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-registry | 0.6.1 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-result | 0.4.1 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-strings | 0.5.1 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-sys | 0.61.2 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| windows-threading | 0.2.1 | MIT OR Apache-2.0 | https://github.com/microsoft/windows-rs | Windows |
| winscard | 0.3.3 | MIT/Apache-2.0 | https://github.com/devolutions/sspi-rs | Mac, Ubuntu, Windows |
| writeable | 0.6.4 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| wyz | 0.5.1 | MIT | https://github.com/myrrlyn/wyz | Mac, Ubuntu, Windows |
| x25519-dalek | 3.0.0-rc.1 | BSD-3-Clause | https://github.com/dalek-cryptography/curve25519-dalek/tree/main/x25519-dalek | Mac, Ubuntu, Windows |
| x509-cert | 0.2.5 | Apache-2.0 OR MIT | https://github.com/RustCrypto/formats/tree/master/x509-cert | Mac, Ubuntu, Windows |
| yoke | 0.8.4 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| yoke-derive | 0.8.4 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| yuv | 0.8.21 | BSD-3-Clause OR Apache-2.0 | https://github.com/awxkee/yuvutils-rs | Mac, Ubuntu, Windows |
| zerocopy | 0.8.66 | BSD-2-Clause OR Apache-2.0 OR MIT | https://github.com/google/zerocopy | Mac, Ubuntu, Windows |
| zerofrom | 0.1.8 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| zerofrom-derive | 0.1.8 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| zeroize | 1.9.2 | Apache-2.0 OR MIT | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| zeroize_derive | 1.5.0 | Apache-2.0 OR MIT | https://github.com/RustCrypto/utils | Mac, Ubuntu, Windows |
| zerotrie | 0.2.5 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| zerovec | 0.11.9 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| zerovec-derive | 0.11.7 | Unicode-3.0 | https://github.com/unicode-org/icu4x | Mac, Ubuntu, Windows |
| zmij | 1.0.23 | MIT | https://github.com/dtolnay/zmij | Mac, Ubuntu, Windows |
| zstd-safe | 7.4.2 | BSD-3-Clause | https://github.com/gyscos/zstd-rs | Mac, Ubuntu, Windows |
| zstd-sys | 2.2.0+zstd.1.6.0 | BSD-3-Clause AND BSD-2-Clause | https://github.com/gyscos/zstd-rs | Mac, Ubuntu, Windows |
