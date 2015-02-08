Compiling INMOST with Zoltan on Linux
======

INMOST may be configured with optional Zoltan support. In this case INMOST will support calling graph partitioners from Zoltan package, i.e. you will be able to use Partitioner::Zoltan_RCB, Partitioner::Zoltan_RIB, Partitioner::Zoltan_HSFC, Partitioner::Zoltan_PHG in Partitioner::SetMethod. 
If you also provide Parmetis or Scotch libraries to Zoltan then you will be able to use Partitioner::Zoltan_Parmetis or Partitioner::Zoltan_Scotch.

Zoltan is distributed with Trilinos package.
INMOST is known to work with Zoltan from Trilinos version 11.12.1.
You are advised to refer to [[Trilinos installation guide|0404-Compilation-Trilinos-Linux]].

Assuming you already unpacked Trilinos source and prepared configure scripts, just add `Trilinos_ENABLE_Zoltan` option to `do-configure` script:
```
cd "$TRILINOS_BASE"
cd build
./do-configure -DTrilinos_ENABLE_Zoltan=ON
make all
make install
```
Note, if you do not want to use Trilinos solvers, remove all `Trilinos_ENABLE_*` lines from `MyConfigureOptions.cmake`.

```
cd "$INMOST_ROOT"
mkdir -p INMOST-build
cd INMOST-build
cmake -DUSE_PARTITIONER_ZOLTAN=ON -DZOLTAN_DIR="$TRILINOS_INSTALL_PATH" ../INMOST-0.1
make all
```


[![Analytics](https://ga-beacon.appspot.com/UA-59408561-4/wiki/0406-Compilation-Zoltan-Linux.md?pixel)](https://github.com/igrigorik/ga-beacon)
