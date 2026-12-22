# linux-patches

Patch series for the Linux kernel, used on three Gentoo systems in daily
use:

- two desktops, one for gaming and development, one for office work and
  development, both running all series, with btrfs on SSD/HDD pools and
  bcache in front of the HDDs;
- a server VM with web hosting workloads in systemd-nspawn containers,
  running a subset of the series (btrfs, pf-ksm and Clear Linux tweaks,
  still on 6.18).

All of them use Snapper snapshots and a daily backup (borg or restic).

Each series is a branch of the fork [kakra/linux][fork] with a pull
request that tracks it; this repository pins those branches as submodules
and keeps an exported copy of every series, so the history of a series
stays readable after its branch was rebased.

**Status:** use at your own risk. The series change file systems, block
caching, memory management and scheduling. Only use them if you can recover
your system by booting another kernel. There is no support and no warranty
(see [LICENSE](LICENSE)).

## Quick start

The ready-to-apply patches are in [`patches/7.3/`](patches/7.3/), one
directory per series. They are plain `git format-patch` files on top of
the upstream stable tags from kernel.org: neither the fork nor the
submodules are needed to use them.

| Series | Patches | Applies on |
|---|---|---|
| `bcache` | [`patches/7.3/bcache/`](patches/7.3/bcache/) | `v7.3` or a later 7.3 stable release |
| `btrfs` | [`patches/7.3/btrfs/`](patches/7.3/btrfs/) | `v7.3.8` or later |
| `gaming` | [`patches/7.3/gaming/`](patches/7.3/gaming/) | `v7.3.5` or later |
| `platform` | [`patches/7.3/platform/`](patches/7.3/platform/) | `v7.3.7` or later |

Every series works alone. To combine several, apply them on the newest
release one of them needs, in the order of this table; the test builds
check each series alone and all of them together. The Kconfig options a
series needs are listed in [`configs/<name>.config`](configs/).

## Series

Active series, maintained for the current kernel series (7.3):

| Series | Content | Since |
|---|---|---|
| `bcache` | bcache IO hinting: low priority IO bypasses the cache | 5.4 |
| `btrfs` | btrfs allocator hints and RAID1 read balancing policies | 5.15 |
| `gaming` | Gaming and desktop interactivity patches: ZEN interactive defaults, ADIOS; formerly `steam-patches` | 5.4 |
| `platform` | Patches useful on servers and recommended for desktops: process KSM for uksmd, Clear Linux network and locking tweaks, BBRv3 | 7.3 |

Historical series, kept as exports in `patches/`:

| Series | Content | Kernel series | What became of it |
|---|---|---|---|
| `ck` | Con Kolivas' patch set | 5.4, 5.10 | given up; threaded IRQs moved to `gaming` until 6.18 |
| `cltweaks` | Selected Clear Linux performance patches | 5.4 to 6.18 | dissolved into `platform` and `gaming` |
| `memory` | Working set protection under memory pressure (le9uo) | 6.18 | moved into `gaming`, dropped in 7.3 |
| `pf-ksm` | post-factum's KSM patches for uksmd | 5.4 to 6.18 | moved into `platform` |
| `xpadneo` | xpadneo Xbox controller driver as in-kernel driver | 5.10 to 6.12 | given up as an in-kernel series |

[HISTORY.md](HISTORY.md) describes each kernel series: which branches, on
which stable release, with which pull request.

## Layout

| Path | Content |
|---|---|
| `base/` | Submodule: branch `base-<version>` of [kakra/linux][fork], the stable release the series of a kernel series are tracked against |
| `series/<name>/` | Submodule: branch `rebase-<version>/<branch>` of [kakra/linux][fork] |
| `patches/<version>/<name>/` | The series exported from that branch, applicable with `git am` to its base tag |
| `benchmarks/<date>-<topic>/` | Benchmark runs and published results, with raw data |
| `observations/<version>.md` | Dated notes on how the system behaves with a kernel series |
| `configs/<name>.config` | Kconfig fragments with the options each series needs, used by the test builds |
| `tools/` | Export, check and submodule helpers; `tools/bench/` holds the benchmark scripts |
| `docs/` | Workflow |
| `HISTORY.md` | The series per kernel series, and what changed |

`patches/<version>/<name>/source` names the branch, the stable tag the
series is based on, the exported commit and the pull request.

## Using a series

On a clone of the kernel:

```sh
git checkout -b my-7.3 v7.3.8
git am /path/to/linux-patches/patches/7.3/btrfs/*.patch
```

Without git, on an unpacked release tarball:

```sh
cd linux-7.3.7
for p in /path/to/linux-patches/patches/7.3/platform/*.patch; do
    patch -p1 < "$p" || break
done
```

A series also applies to later stable releases of the same kernel series as
long as they don't conflict (see [docs/workflow.md](docs/workflow.md)).

The submodules point at large kernel branches. Cloning them is not needed to
use the patches; if you do, the submodules are marked shallow:

```sh
git submodule update --init --depth 1 series/btrfs
```

## Contributing results

Testers, also those working with AI agents, are welcome to work from a
clone of this repository and send results as a pull request instead of
a comment on a kernel pull request. The `AGENTS.md` files in the clone
hold the rules of each directory for agents.

- Measurements with a method go into `benchmarks/<date>-<topic>/` after
  [benchmarks/TEMPLATE.md](benchmarks/TEMPLATE.md); notes from daily use
  go into `observations/<version>.md`, the file of the series whose patch
  state is used. Follow the conventions of the
  [benchmarks](benchmarks/README.md) and
  [observations](observations/README.md) there.
- Name the author, the kernel version and where the kernel comes from
  (e.g. a distribution kernel with a port of a series), the series and
  its commit or patch state, the hardware and storage layout, the active
  policies and options (e.g. `read_policy`, allocator hints), the method
  and exact commands, the duration of each run, and any differences
  between the runs. `tools/state.sh` prints most of the state.
- Add the raw data as files in the pull request, compressed with `xz`
  and without host names, user names, serial numbers or file system
  UUIDs; no links to data elsewhere. Prefer A/B comparisons on the same
  setup; for btrfs read policies, record `read_stats` per devid before
  and after each run.
- Say which parts an AI agent produced: the measurement, the analysis,
  the text.
- One report per pull request, in small commits.

## About this repository

The tools, documentation and history reconstruction were written with the
help of an AI assistant (Claude) and reviewed by the maintainer. The patches
themselves come from the branches of the fork and keep their original
authors.

## License

The patches modify the Linux kernel and are licensed like it under the GNU
General Public License version 2 (see [LICENSE](LICENSE)); individual
patches keep the license of the files they change. The tools and
documentation in this repository are licensed under the same terms.

[fork]: https://github.com/kakra/linux
