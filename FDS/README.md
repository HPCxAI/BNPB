# SOFTWARE_NAME 

| Field           | Value                             |
| --------------- | --------------------------------- |
| **Name**        | Fire Dynamics Simulator (FDS)     |
| **Version**     | v8.2                              |
| **Category**    | 산불 및 화재 확산                 |
| **Homepage**    | https://pages.nist.gov/fds-smv/   |
| **Source code** | https://github.com/firemodels/fds |
| **Tested on**   | Intel(R) Xeon Phi 7250 (KNL)      |
| **Status**      | ✅ Done / ❌ Failed                 |

---

# 설치

- 경로 :  /scratch/optpar13/IND/FDS/install/fds

## 환경

```bash
$ module load craype-mic-knl intel/19.1.2 impi/19.1.2
$ module load python/3.9.5 git/2.35.1
```

## 의존성

- python
- MPI
- git

## 설치방법

```bash
$ module load craype-mic-knl intel/19.1.2 impi/19.1.2
$ module load python/3.9.5 git/2.35.1


$ git clone https://github.com/firemodels/fds.git

$ cd fds
$ git checkout FDS-6.9.1
Updating files: 100% (2745/2745), done.
Note: switching to 'FDS-6.9.1'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>

Or undo this operation with:

  git switch -

Turn off this advice by setting config variable advice.detachedHead to false

HEAD is now at 889da6ae08 Merge pull request #12760 from RIO4FDS/master


$ cd Build/impi_intel_linux

###### 내용 수정
$ vi ../makefile
- BEFORE
# Linux Intel Fortran Compiler and Intel MPI
impi_intel_linux : FFLAGS = -m64 -fc=$(I_IFORT) -O2 -ipo -no-wrap-margin $(GITINFO) $(FFLAGSMKL_INTEL) -DUSE_IFPORT

- AFTER
# Linux Intel Fortran Compiler and Intel MPI
impi_intel_linux : FFLAGS = -m64 -fc=$(I_IFORT) -O2 -xMIC-AVX512 -ipo -no-wrap-margin $(GITINFO) $(FFLAGSMKL_INTEL) -DUSE_IFPORT


$ ./make_fds.sh  2>&1 |tee make.log

$ ls Build/impi_intel_linux
boxtetra_routines.mod   global_constants.mod        mkl_cluster_sparse_solver.mod          rcal.o
ccib.o                  globmat_solver.mod          mkl_cluster_sparse_solver_private.mod  read_input.mod
cc_scalars.mod          gsmv.o                      mkl_pardiso.mod                        read.o
comp_functions.mod      hvac.o                      mkl_pardiso_private.mod                smvv.o
complex_geometry.mod    hvac_routines.mod           openmp_fds.mod                         soot.o
comp_operators.mod      imkl.o                      output_clocks.mod                      soot_routines.mod
cons.o                  init.mod                    output_data.mod                        specdata.mod
control_functions.mod   init.o                      part.mod                               thermo_props.mod
control_variables.mod   isosmoke.mod                part.o                                 tran.mod
ctrl.o                  locmat_solver.mod           physical_functions.mod                 turb.o
data.o                  main.o                      pois.mod                               turbulence.mod
devc.o                  make_fds.sh                 pois.o                                 type.o
device_variables.mod    make.log                    precision_parameters.mod               types.mod
divg.mod                manufactured_solutions.mod  prec.o                                 vege.mod
divg.o                  mass.mod                    pres.mod                               vege.o
dump.mod                mass.o                      pres.o                                 velo.mod
dump.o                  math_functions.mod          property_data.mod                      velo.o
fds_impi_intel_linux    memory_functions.mod        prop.o                                 wall.o
fire.mod                mesh.o                      radcal_calc.mod                        wall_routines.mod
fire.o                  mesh_pointers.mod           radcal_var.mod                         wsgg_arrays.mod
func.o                  mesh_variables.mod          radcons.mod
geometry_functions.mod  miev.mod                    radi.o
geom.o                  misc_functions.mod          rad.mod
```

## 이슈

### Issue 1: -

#### 오류

```bash
-
```

#### 해결 

```bash
-
```

---

# 실행 테스트

#### 실행 방법

- 실행 명령 :  mpirun -np [개수] ./fds_impi_intel_linux [input file]

```bash
$ qsub -I -q debug -l select=1:ncpus=68:mpiprocs=68:ompthreads=1 -l walltime=12:00:00 -A etc

$ module load craype-mic-knl intel/19.1.2 impi/19.1.2
$ module load python/3.9.5 git/2.35.1

$ cd /scratch/optpar13/IND/FDS/install/fds/Verification/NS_Analytical_Solution
$ mpirun -np 1 ../../Build/impi_intel_linux/fds_impi_intel_linux ns2d_8.fds 2>&1 |tee mpirun.log
```

#### 출력

```bash
 Starting FDS ...

 MPI Process      0 started on node8109

 Reading FDS input file ...

WARNING: SPEC BACKGROUND is not in the table of pre-defined species. Any unassigned SPEC variables in the input were assigned the properties of nitrogen.

 Fire Dynamics Simulator

 Current Date     : May 15, 2026  15:46:45
 Revision         : FDS-6.9.1-0-g889da6a-HEAD
 Revision Date    : Sun Apr 7 17:05:06 2024 -0400
 Compiler         : Intel(R) Fortran Intel(R) 64 Compiler for applications running on Intel(R) 64, Version 19.1.2.254Build 20200623
 Compilation Date : May 15, 2026 14:39:20

 Number of MPI Processes:  1

 MPI version: 3.1
 MPI library version: Intel(R) MPI Library 2019 Update 8 for Linux* OS


 Job TITLE        : Analytical solution to the 2d Navier-Stokes equations
 Job ID string    : ns2d_8

 Time Step:       1, Simulation Time:      0.04 s
 Time Step:       2, Simulation Time:      0.08 s
 Time Step:       3, Simulation Time:      0.12 s
 Time Step:       4, Simulation Time:      0.16 s
 Time Step:       5, Simulation Time:      0.20 s
 Time Step:       6, Simulation Time:      0.24 s
 Time Step:       7, Simulation Time:      0.28 s
 Time Step:       8, Simulation Time:      0.32 s
 Time Step:       9, Simulation Time:      0.36 s
 Time Step:      10, Simulation Time:      0.40 s
 Time Step:      20, Simulation Time:      0.81 s
 Time Step:      30, Simulation Time:      1.21 s
 Time Step:      40, Simulation Time:      1.61 s
 Time Step:      50, Simulation Time:      2.02 s
 Time Step:      60, Simulation Time:      2.42 s
 Time Step:      70, Simulation Time:      2.82 s
 Time Step:      80, Simulation Time:      3.23 s
 Time Step:      90, Simulation Time:      3.63 s
 Time Step:     100, Simulation Time:      4.03 s
 Time Step:     156, Simulation Time:      6.28 s

STOP: FDS completed successfully (CHID: ns2d_8)


$ ls ns2d_8*
ns2d_8_1_1.sf      ns2d_8_1_3.sf.bnd  ns2d_8_1_6.sf      ns2d_8_1_8.sf.bnd  ns2d_8_hrr.csv
ns2d_8_1_1.sf.bnd  ns2d_8_1_4.sf      ns2d_8_1_6.sf.bnd  ns2d_8_cpu.csv     ns2d_8_nupt1.fds
ns2d_8_1_2.sf      ns2d_8_1_4.sf.bnd  ns2d_8_1_7.sf      ns2d_8_devc.csv    ns2d_8.out
ns2d_8_1_2.sf.bnd  ns2d_8_1_5.sf      ns2d_8_1_7.sf.bnd  ns2d_8.fds         ns2d_8.smv
ns2d_8_1_3.sf      ns2d_8_1_5.sf.bnd  ns2d_8_1_8.sf      ns2d_8_git.txt     ns2d_8_steps.csv

```

---

# 벤치마크 테스트

### PBS 스크립트

```bash
#!/bin/sh

#PBS -N test
#PBS -q test1
#PBS -A etc
#PBS -l select=1:ncpus=68:mpiprocs=1:ompthreads=64
#PBS -l walltime=24:00:00
#PBS -V

module purge
module load ...

cd $PBS_O_WORKDIR

/usr/bin/time \
	-p \ 
	-o timing.dat \
	...
```

### 성능 결과

| select | mpiprocs | ompthreads | walltime (s) |
| ------ | -------- | ---------- | ------------ |
| 1      |          |            |              |
| 2      |          |            |              |
| 4      |          |            |              |
| 8      |          |            |              |

---

# 참고

## README

~~~bash
## Compiling FDS

The folders above are used for compiling FDS with different versions of MPI (impi is for Intel MPI; ompi is for Open MPI), different Fortran compilers (intel, gnu), different operating systems (Windows, Linux, Mac OS X), and mode (db means debug, dv means low level of optimization, no suffix indicates release version). The attribute `openmp` indicatesthat the executable has been built with OpenMP directives. For the Intel Fortran compiler, it was found that compiling with OpenMP incurs an overhead tax of 20%. All builds that use the Gnu Fortran compiler include OpenMP.

All folders contain a single bash script called `make_fds.sh` that invokes the same `makefile`. All the build targetsare listed in the `makefile`.

The links to the Intel MKL libraries were created using a [tool provided by Intel](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl-link-line-advisor.html#gs.xoagc3).

If you find a particular set of options that is no longer appropriate, let us know, preferably via a pull request forthe makefile.
~~~

