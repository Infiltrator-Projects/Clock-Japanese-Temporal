# Late Edo Japanese Temporal Clock

The late Edo model divides computed daylight and darkness into six unequal seasonal toki each, displaying a traditional branch name and bell count.

If computed dawn and dusk are 05:00 and 19:00 in apparent solar time, each daylight toki lasts 140 ordinary minutes. The first is U, six bells. At 07:20 it advances to Tatsu, five bells. The night toki in this illustrative example last 100 minutes.

## Version 1.0.14

A rejected output leaves the buffer and length untouched. The timer wakes on the first valid millisecond after polar unavailability. The late Edo depression angle is 7 degrees 21 minutes 40 seconds.

This freestanding C++20 module implements the existing version 1 clock interface. It has no dynamic imports, startup constructors or runtime library dependencies. The pinned Common checkout supplies the public interface, test loader and packaging helpers. Neither build requires ICU.

## Build and test

Use a Linux checkout with Git, GNU Make, GCC and G++ with C++20 support, binutils, Bash and dpkg.

```sh
git submodule update --init --recursive
make -j4 check
make -j4 audit-authorities
make -j4 sanitise
```

Use `make deb` for portable amd64 and `make native-deb` for a trained native package. The release workflow tests rewrite branches. Publication runs only on main.

[Illustrated guide](docs/GUIDE.pdf) · [Clock model](docs/MODEL.md) · [Benchmarks](docs/COMPARISON.md) · [Verification](docs/VALIDATION.md) · [Packaging](docs/PACKAGING.md) · [Source history](SOURCE.md)
