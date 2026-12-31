# SoftHier v2

SoftHier v2 is the SoftHier platform (`pulp/pulp/chips/softhier`) built from
io_v2 models. The architecture, the topologies, the software runtime and the
make flow are the same; what changes is the models:

| | SoftHier | SoftHier v2 |
|---|---|---|
| Cores | Snitch + Spatz (iss) | Snitch + Spatz (iss_v2) with the Snitch hardware barrier CSR |
| TCDM | `L1_interleaver` + `DmaInterleaver` | `SpatzTcdmInterco` crossbar, `memory_v3` banks |
| iDMA | `SnitchDma` | `SnitchDmaV3` (xdma front-end, ND mid-end, AXI managers) |
| Crossbars, memories | io v1 routers, memories | `router_v2`, `memory_v3` |
| NoC | FlooNoC-Flex | FlooNoC v2 graph NoC (`pulp/floonoc_v2`): per-router ID tables, wormhole arbitration |

Differences to be aware of:

- The NoC topology is generated from the arch when the platform is built
  (with the same FlooGen generator, `topologies/gen_floogen_topology.py`),
  so the hardware needs no configuration step and does not depend on the
  current directory.
- The FlooNoC v2 routers use wormhole arbitration with a single virtual
  channel, like the FlooNoC RTL, so routing tables whose channel dependency
  graph has a cycle can deadlock under load. The NoC refuses such tables,
  except for the topologies setting `noc_allow_deadlock` in
  `softhier_arch_base.py` (`3d_torus`, `ring`, `hierarchical_ring`,
  `folded_hexatorus`), which are built with a warning showing the cycle.
  `folded_hexatorus` does deadlock when every cluster reads 64 KB from its
  neighbour with the iDMA (`app_verify`), like SoftHier v1.
- The NoC has no component of its own: each cluster sits in a tile
  (`system/tile_<cluster id>`) with its NoC arbiters and the network
  interface and routers of its node (`req_router`, `rsp_router`,
  `wide_router`, `ni`), and the routers of nodes serving no cluster (the
  hubs of `hierarchical_ring`) in a tile named after their node. The GUI
  model view of the system is then the topology, one box per node. The tiles
  are pure grouping components, the timing is the same as without them.
- Arch overrides are gvrun target parameters (see below) instead of
  `--config-opt` options.
- The platform runs through gvrun (`make sh2-run`): like the other platforms
  built from typed model configs, it does not run with the legacy `gvsoc`
  launcher.

## Getting Started

1. Navigate to the root directory of the GVSOC repository and add the following line to your `Makefile`:

   ```makefile
   include pulp/pulp/chips/softhier_v2/softhier_v2.mk
   ```

2. From the root directory, run the following command to install the required toolchains:

   ```bash
   source pulp/pulp/chips/softhier_v2/softhier_init.sh
   ```

3. Ensure that the environment variables `CC`, `CXX`, and `CMAKE` are correctly set.

4. Compile the SoftHier hardware:

   ```bash
   make sh2-hw
   ```

5. Compile the SoftHier software:

   ```bash
   make sh2-sw
   ```

   The default application is located at:

   ```
   pulp/pulp/chips/softhier_v2/common/sw/app_example
   ```

   `common/sw/app_verify` checks the data paths of the platform (iDMA,
   remote accesses, vector accesses, atomics) and times a few traffic
   patterns (`make sh2-sw app=pulp/pulp/chips/softhier_v2/common/sw/app_verify`).

6. Run the simulation:

   ```bash
   make sh2-run
   ```

7. Chips with specific topologies can be called as follows:

   ```bash
      make sh2-hw TOPOLOGY=[topology]
      make sh2-sw TOPOLOGY=[topology]
      make sh2-run TOPOLOGY=[topology]
   ```

   Where `[topology]` can be `2d_mesh` (the default, used when `TOPOLOGY=` is
   omitted), `2d_torus`, `3d_mesh`, `3d_torus`, `ring`, `hierarchical_ring`,
   `hexamesh` or `folded_hexatorus`.

## Topology configuration

Every topology's parameters (cluster count, dimensions, link latencies, ...)
are defined as a class in
[`softhier_arch_base.py`](softhier_arch_base.py), keyed by topology name in
its `TOPOLOGIES` dict. When the platform is built,
[`topologies/gen_floogen_topology.py`](topologies/gen_floogen_topology.py)
generates the FlooGen topology, routing table and per-link latencies of the
selected topology from its `TOPOLOGIES` entry, and the NoC is built from
them. `make sh2-config` (run by `make sh2-sw`) generates the C headers
consumed by the SoftHier runtime (`common/sw/runtime/include/softhier_arch.h`/`.inc`).

Ways to change a topology's parameters:

- **`PARAMS=key=value,key2=value2`**, given the same to `sh2-sw`, `sh2-hw`
  and `sh2-run`. The parameters go to the software headers and to the
  platform, as target parameters. Example:

  ```bash
  make sh2-sw sh2-hw sh2-run TOPOLOGY=2d_torus PARAMS=num_cluster=100,link_latency=2
  ```

- **Target parameters**, when running gvrun directly: every arch attribute
  is a parameter of the `system` component, given on the target name:

  ```bash
  gvrun --target pulp.chips.softhier_v2.topologies.softhier_2d_mesh_target:system/num_core_per_cluster=2 ...
  ```

  The same target name must be built (`make TARGETS=<target name> build`),
  since a parameter can change the shape of the platform.

- **`cfg=<path-to-file>`** (at `make sh2-config` time): scrapes the arch
  parameters of the software headers from a custom Python file instead of
  the `TOPOLOGIES` registry. The platform keeps the registry values, so the
  file must not change what the platform depends on.

### West HBM channels on the 2D mesh

The default 4 × 4 mesh has four west HBM channels. **When resizing the mesh,
set `hbm_west_channels` manually** in [`SoftHierArch2DMesh`](softhier_arch_base.py)
or through `PARAMS`. The count stays at 4 unless you change it.

For one channel per row, set `hbm_west_channels` equal to `num_cluster_y`.
You can use fewer channels or set the count to `0` to disable HBM.
The count cannot exceed `num_cluster_y`. For a 2 × 2 mesh with two channels,
use the same parameters for hardware, software and simulation.

```bash
make sh2-hw sh2-sw sh2-run TOPOLOGY=2d_mesh PARAMS=num_cluster=4,num_cluster_x=2,num_cluster_y=2,hbm_west_channels=2
```

## MXCore

Each cluster has one MXCore. The defaults are `mxcore_vs=32`, `mxcore_npe=32`,
`mxcore_reuse=64` and `mxcore_tcdm_bw=512`. The first three accept powers of
two from 1 to 1024. The last is the width of one local TCDM transfer in bits.
It must be a power of two from 32 to 4096 and span a whole number of banks
within the cluster. The default transfer spans 16 shared 4-byte banks.
`noc_link_width` controls the NoC independently and is measured in bytes.

Pass the same settings to all three make targets to keep hardware and software in sync.

```bash
make sh2-hw sh2-sw sh2-run PARAMS=mxcore_vs=1,mxcore_npe=1,mxcore_reuse=1,mxcore_tcdm_bw=512
```

Use `ARCH_MXCORE_REG_BASE` (default `0x00100000`) and `ARCH_ITC_REG_BASE`
(default `0x00100400`) from the generated headers. The configuration read
windows at offsets `0x020`, `0x120` and `0x220` select the current write
bank, bank 0 and bank 1 respectively. Write the job through the current
window. Completion reaches core 0 through ITC event 0.

## PulpOS

Both SoftHier generations can run PulpOS applications (`pulpos/core`,
`python/pulpos/softhier.py` and `arch/softhier`): the boards declare the
`softhier` target and describe their architecture in their attributes. Set
`SOFTHIER_GCC` to the SoftHier toolchain (the `install` directory of
`third_party/toolchain`), then from an application directory:

```bash
gvrun --target pulp.chips.softhier_v2.topologies.softhier_2d_mesh_target build run
```

The same binary runs on every cluster: core 0 of each cluster runs `main`,
or every core with `--parameter <executable>/pulpos/multicore=true`. The
simulation stops once every core finished. On SoftHier v2 the exit status is
the OR of the statuses returned by `main`; on SoftHier v1 it is always 0, so
a test must be checked on its output there. `arch/softhier/kernel/softhier.h` gives
the position of the core, the remote TCDM addresses and the cluster and
global barriers; the `.l1` section places buffers in the TCDM.
