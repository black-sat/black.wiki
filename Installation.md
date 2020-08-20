BLACK has been tested on Linux (Ubuntu ≥ 18.04 and Fedora ≥ 29) and macOS Mojave
and later, but it should work on any Linux or macOS system satisfying a few simple
requirements (see later). For recent versions of those systems, ready-to-install 
binary packages are available. Otherwise, BLACK can be compiled from source.

1. [Installation on macOS](#installation-on-macos)
2. [Installation on Linux](#installation-on-linux)
3. [Installation from source](#installation-from-source)

## Installation on macOS
On macOS, BLACK can be installed through the [Homebrew][Homebrew] package manager. To install Homebrew, just follow the very easy one-line instructions provided on their website. Then, BLACK can be installed as follows:

```
$ brew tap black-sat/black
$ brew install black-sat
```

## Installation on Linux
Binary packages are available for Ubuntu ≥ 20.04, Fedora ≥ 32, and CentOS/RHEL ≥ 8. 

| Ubuntu ≥ 20.04             | Fedora ≥ 32, CentOS/RHEL ≥ 8 |
|----------------------------|------------------------------|
| [![Download](https://badgen.net/badge/Download%20v0.1.1/.deb/green)][pkg.deb] | [![Download](https://badgen.net/badge/Download%20v0.1.1/.rpm/green)][pkg.rpm]   |
| How to install:<br/>`sudo apt install ⟨file⟩` | How to install:<br/>`sudo dnf install ⟨file⟩` |

The packages should work also on other recent Debian-based or Red Hat-based distributions, provided the needed dependencies are available. Both packages are compiled with the Glucose and Z3 backends builtin.
To enable other backends, or to make it work on different distributions, compiling BLACK from source is the way forward.

## Installation from source
Compiling and installing BLACK from source needs a few things:

1. A C++17 compliant compiler, *e.g.* GCC ≥ 8.2 or clang ≥ 7.  
   (Xcode ≥ 10.2 available on macOS Mojave)
2. [CMake][CMake] 3.10 or upper (see below)
3. [zlib][zlib] 1.x
4. [libfmt][libfmt] 5.x or 6.x
5. [Hopscotch-map][hopscotch] v.2.8

Optionally:

4. [MathSAT][MathSAT] 5.5 or later
5. [Z3][Z3] 4.4 or later
5. [CryptoMiniSAT][CMS] 5.x
6. [MiniSAT][MiniSAT] 2.2

How to install the dependencies varies from system to system. Most of them are available from Homebrew on macOS or from your distribution's package manager. If not, they can be compiled from source pretty easily.

Then, follow these instructions to compile BLACK.

### Compilation
1. Clone the repository and `cd` into the source directory:
   ```
   $ git clone https://github.com/black-sat/black.git
   $ cd black
   ```
2. <details><summary><strong>Optional</strong> Additional SAT backends</summary>
    The default backend SAT solver is Glucose, which is built into
   BLACK's sources and does not need to be installed separately. 
   
   The MiniSAT, CryptoMiniSAT, and Z3 backends will be automatically if their
   installation is found on the system.  
   
   To enable the MathSAT backend and install its dependencies, proceed as follows:
   <details>
   <summary>On Ubuntu and other Debian-based distributions</summary>

   ```
   $ sudo apt install libgmp-dev
   $ ./download-mathsat5.sh
   ```
   </details>
   <details>
   <summary>On Fedora and other Red Hat-based distributions</summary>

   ```
   $ sudo yum install gmp-devel gmp-c++
   $ ./download-mathsat5.sh
   ```
   </details>
   </details>

3. Create a `build` directory and `cd` into it:
   ```
   $ mkdir build
   ```
4. Run `cmake`, pointing it to the `build` directory
   ```
   $ cmake -S . -B build
   ```
5. Build, test (optional), and install the tool
   ```
   $ make
   $ make test
   $ make install
   ```

[CMake]: https://cmake.org
[zlib]: https://zlib.net/
[CMS]: https://github.com/msoos/cryptominisat
[MiniSAT]: http://minisat.se/
[Z3]: https://github.com/Z3Prover/z3
[MathSAT]: http://mathsat.fbk.eu
[libfmt]: https://github.com/fmtlib/fmt
[Homebrew]: https://brew.sh
[hopscotch]: https://github.com/Tessil/hopscotch-map
[pkg.deb]: https://github.com/black-sat/black/releases/download/v0.1.1/black-sat-0.1.1-1.x86_64.deb
[pkg.rpm]: https://github.com/black-sat/black/releases/download/v0.1.1/black-sat-0.1.1-1.x86_64.rpm