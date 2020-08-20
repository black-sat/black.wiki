BLACK has been tested on Linux (Ubuntu ≥ 18.04 and Fedora ≥ 29) and macOS Mojave
and later, but it should work on any Linux or macOS system satisfying a few simple
requirements (see later). For recent versions of those systems, ready-to-install 
binary packages are available. Otherwise, BLACK can be compiled from source.

1. [Installation on macOS](#installation-on-macos)
2. Installation on Linux
3. [Installation from source](#installation-from-source)

## Installation on macOS
On macOS, BLACK can be installed through the [Homebrew][Homebrew] package manager. To install Homebrew, just follow the very easy one-line instructions provided on their website. Then, BLACK can be installed as follows:

```
$ brew tap black-sat/black
$ brew install black-sat
```

## Installation from Linux
Binary packages are available for Ubuntu ≥ 20.04, Fedora ≥ 32, and CentOS/RHEL ≥ 8. 

| Ubuntu ≥ 20.04             | Fedora ≥ 32, CentOS/RHEL ≥ 8 |
|----------------------------|------------------------------|
| [Download v0.1.1][pkg.deb] | [Download v0.1.1][pkg.rpm]   |


The packages should work also on other recent Debian-based or Red Hat-based distributions, provided the needed dependencies are available.

## Installation from source
Compiling and installing BLACK from source needs some simple requirements:

1. A C++17 compliant compiler, *e.g.* GCC ≥ 8.2 or clang ≥ 7
    (Xcode ≥ 10.2 available on macOS Mojave)
2. [CMake][CMake] 3.10 or upper (see below)
3. [zlib][zlib] 1.x
4. [libfmt][fmtlib] 5.x or 6.x
5. [Hopscotch-map][hopscotch] v.2.8

Optionally:

4. [MathSAT][MathSAT] 5.5 or later
5. [Z3][Z3] 4.4 or later
5. [CryptoMiniSAT][CMS] 5.x
6. [MiniSAT][MiniSAT] 2.2

Precompiled packages for major Linux distributions are being prepared. In the
meantime, the following setup instructions are given for Ubuntu 18.04 and newer.
On macOS Mojave and later, BLACK can be installed from Homebrew as shown below.

[CMake]: https://cmake.org
[zlib]: https://zlib.net/
[CMS]: https://github.com/msoos/cryptominisat
[MiniSAT]: http://minisat.se/
[Z3]: https://github.com/Z3Prover/z3
[MathSAT]: http://mathsat.fbk.eu
[Homebrew]: https://brew.sh
[hopscotch]: https://github.com/Tessil/hopscotch-map
[pkg.deb]: https://github.com/black-sat/black/releases/download/v0.1.1/black-sat-0.1.1-1.x86_64.deb
[pkg.rpm]: https://github.com/black-sat/black/releases/download/v0.1.1/black-sat-0.1.1-1.x86_64.rpm