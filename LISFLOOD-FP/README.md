# SOFTWARE_NAME 

| Field           | Value                                                        |
| --------------- | ------------------------------------------------------------ |
| **Name**        | LISFLOOD-FP                                                  |
| **Version**     | v8.2                                                         |
| **Category**    | 홍수모델링                                                   |
| **Homepage**    | https://zenodo.org/records/13121102                          |
| **Source code** | https://zenodo.org/records/13121102/files/LISFLOOD-FP-v8.2.zip |
| **Tested on**   | Intel(R) Xeon Phi 7250 (KNL)                                 |
| **Status**      | ✅ Done / ❌ Failed                                            |

---

# 설치

- 경로 :  /scratch/optpar13/IND/LISFLOOD/install/LISFLOOD-FP

## 환경

```bash
$ module load gcc/10.2.0 craype-mic-knl
$ module load netcdf/4.6.1
$ module load cmake/3.26.2
```

## 의존성

- cmake
- gcc
- netcdf
- libnuma

## 설치방법

```bash
$ module load gcc/10.2.0 craype-mic-knl
$ module load netcdf/4.6.1
$ module load cmake/3.26.2

$ wget https://zenodo.org/records/13121102/files/LISFLOOD-FP-v8.2.zip
$ unzip LISFLOOD-FP-v8.2.zip

$ cd LISFLOOD-FP
$ cmake -S . -B build -DNetCDF_ROOT=/apps/compiler/gcc/10.2.0/applib1/mic-knl/netcdf/4.6.1 2>&1 |tee build1.log
$ cmake --build build -j 16  2>&1 |tee build2.log

$ ls build
CMakeCache.txt  CMakeFiles  cmake_install.cmake  DG2downscale  generateDG2DEM  generateDG2start  lisflood  Makefile
```

## 이슈

### Issue 1: cmake 에서 NetCDF 관련 오류

#### 오류

```bash
$ cmake -S . -B build 2>&1 |tee build1.log
-- The C compiler identification is GNU 10.2.0
-- The CXX compiler identification is GNU 10.2.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /apps/compiler/gcc/10.2.0/bin/gcc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /apps/compiler/gcc/10.2.0/bin/g++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Looking for a CUDA compiler
-- Looking for a CUDA compiler - NOTFOUND
-- Found OpenMP_C: -fopenmp (found version "4.5")
-- Found OpenMP_CXX: -fopenmp (found version "4.5")
-- Found OpenMP: TRUE (found version "4.5")
-- Found NUMA: /lib64/libnuma.so
CMake Error at /apps/applications/cmake/3.26.2/share/cmake-3.26/Modules/FindPackageHandleStandardArgs.cmake:230 (message):
  Could NOT find NetCDF (missing: NetCDF_LIBRARY NetCDF_INCLUDE_DIR)
Call Stack (most recent call first):
  /apps/applications/cmake/3.26.2/share/cmake-3.26/Modules/FindPackageHandleStandardArgs.cmake:600 (_FPHSA_FAILURE_MESSAGE)
  cmake/Modules/FindNetCDF.cmake:82 (find_package_handle_standard_args)
  CMakeLists.txt:218 (find_package)


-- Configuring incomplete, errors occurred!
```

#### 해결 

- 직접적으로 NetCDF 경로 옵션 추가

```bash
-DNetCDF_ROOT=/apps/compiler/gcc/10.2.0/applib1/mic-knl/netcdf/4.6.1
```

---

# 실행 테스트

#### 실행 방법

- 실행 명령 :  ./build/lisflood [parameter(.par) file]

```bash
$ qsub -I -q debug -l select=1:ncpus=68:mpiprocs=68:ompthreads=1 -l walltime=12:00:00 -A etc

$ module load gcc/10.2.0 craype-mic-knl
$ module load netcdf/4.6.1
$ module load cmake/3.26.2

$ cd /scratch/optpar13/IND/LISFLOOD/install/LISFLOOD-FP/testing/T001_buscot
$ ../../build/lisflood buscot.par 2>&1 |tee test.log
```

#### 출력

```bash
***************************
 LISFLOOD-FP version 8.1.0 (double)
Rectangular channels only.
_CALCULATE_Q_MODE 1.
***************************

loop time 93.000000


$ ls results
res-0000.wd  res-0003.wd  res-0006.wd  res-0009.wd  res.inittm  res.maxtm  res.totaltm
res-0001.wd  res-0004.wd  res-0007.wd  res-0010.wd  res.mass    res.mxe
res-0002.wd  res-0005.wd  res-0008.wd  res.dem      res.max     res.op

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
## Compiling on Linux

Ensure a recent version of CMake is installed.
Also ensure `libnuma-dev` is installed and, for NetCDF output and dynamic rainfall support, ensure `libnetcdf-dev` is also installed.  On Ubuntu:

````bash
sudo snap install cmake --classic
sudo apt install libnuma-dev libnetcdf-dev
````

Then open a terminal at in the root `lisflood-fp` directory:

````bash
cmake -S . -B build
cmake --build build
````

The `lisflood` executable is written to the `build` directory.
If `libnuma` is installed in a non-standard location, use

````bash
cmake -S . -B build -DNUMA_ROOT=<path>
cmake --build build
````
~~~

## check

- login 노드에서 조회

```bash
$ ldconfig -p | grep numa
	libnuma.so.1 (libc6,x86-64) => /lib64/libnuma.so.1
	libnuma.so.1 (libc6) => /lib/libnuma.so.1
	libnuma.so (libc6,x86-64) => /lib64/libnuma.so

$ find /usr/include -name "numa.h" 2>/dev/null
/usr/include/numa.h
```

- debug 노드에서 조회

```bash
$ ldconfig -p | grep numa
	libnuma.so.1 (libc6,x86-64) => /lib64/libnuma.so.1
	libnuma.so.1 (libc6) => /lib/libnuma.so.1

$  find /usr/include -name "numa.h" 2>/dev/null

```

