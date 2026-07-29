# libsodium Port for z/OS

This is a port of libsodium (Sodium crypto library) to z/OS using the zopen build system.

## About libsodium

libsodium is a modern, easy-to-use software library for encryption, decryption, signatures, password hashing and more. It is a portable, cross-compilable, installable, packageable fork of NaCl, with a compatible API, and an extended API to improve usability even further.

- **Version**: 1.0.23
- **License**: ISC License
- **Homepage**: https://libsodium.org
- **Repository**: https://github.com/jedisct1/libsodium

## Features

- Authenticated encryption
- Public-key cryptography
- Secret-key cryptography
- Hashing
- Password hashing
- Key derivation
- Random number generation

## Building

This port uses the zopen build system:

```bash
zopen build
```

## Dependencies

- autoconf
- automake
- libtool
- make
- zoslib

## Installation

After building, install with:

```bash
zopen install
```

## Usage

Include the libsodium header in your C/C++ code:

```c
#include <sodium.h>

int main(void) {
    if (sodium_init() < 0) {
        /* panic! the library couldn't be initialized, it is not safe to use */
        return 1;
    }
    /* ... */
    return 0;
}
```

Link with `-lsodium`.

## Testing

Run tests with:

```bash
zopen check
```

## Known Issues

- Some tests may fail on z/OS due to platform-specific differences
- Performance characteristics may differ from other platforms

## Contributing

Contributions are welcome! Please see CONTRIBUTING.md for guidelines.

## License

This port maintains the original ISC License from libsodium.
