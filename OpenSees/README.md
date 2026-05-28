# OpenSees

| Field           | Value                                               |
| --------------- | --------------------------------------------------- |
| **Name**        | Open System for Earthquake Engineering Simulation   |
| **Version**     | 3.8.0                                               |
| **Category**    | Simulation of seismic response of structural system |
| **Homepage**    | https://opensees.berkeley.edu                       |
| **Source code** | https://github.com/OpenSees/OpenSees                |
| **Tested on**   | Intel(R) Xeon Phi 7250 (KNL)                        |
| **Benchmark**   | Mega-Tall Building Benchmark Models                 |
| **Assignee**    | Le, Viet Duc                                        |
| **Status**      | ✅ Done                                              |

---

# 설치

## 환경 (conda)

```bash
conda create -n opensees python=3.11 

source activate opensees 
pip install conan==1.66.0
```

## 의존성

| Name | Version | Installation Method |
|---|---|---|
| CMake | 3.26.2 | cmake/3.26.2 |
| Python                 | 3.11    | conda               |
| Conan                  | 1.66    | pip                 |
| C/C++/Fortran Compiler | 21.3    | intel/oneapi_21.3   |
| MPI                    | 21.3    | impi/oneapi_21.3    |
| MKL | 21.3 | intel/oneapi_21.3 |
| Eigen | 3.4.0 | conan |
| HDF5 | 1.14.0 | conan |
| Tcl | 8.6.11 | conan |
| Zlib | 1.3.1 | conan |
| MUMPS | 5.5.1 | src build |

### MUMPS 빌드

```bash
module purge 
module load cmake/3.26.2
module load intel/oneapi_21.3 impi/oneapi_21.3 

git clone https://github.com/OpenSees/mumps.git
cd mumps
mkdir build && cd build

cmake -Dopenmp=on ..
cmake --build . -j 8
```

### OpenSees 빌드

```bash
source activate opensees

git clone https://github.com/OpenSees/OpenSees.git

cd OpenSees
mkdir -p build && cd build

conan install .. --build missing --generator virtualenv

module load intel/oneapi_21.3 impi/oneapi_21.3

cmake .. --preset release -DMUMPS_DIR=<MUMPS_DIR>/build

cmake --build Release --target OpenSees -j16
cmake --build Release --target OpenSeesPy -j16
```

- MUMPS_DIR: MUMPS' source directory

- 생성된 파일

  | File                  |                       |
  | --------------------- | --------------------- |
  | Release/OpenSees      | binary                |
  | Release/OpenSeesPy.so | python binding        |
  | activate.sh           | conan 환경 activate   |
  | deactivate.sh         | conan 환경 deactivate |

# 실행 테스트

예실 

- OpenSees Example 1a. 2D Elastic Cantilever Column

- https://opensees.berkeley.edu/wiki/images/f/f6/Ex1a.Canti2D.Push.tcl

#### 실행 방법

```bash
source <OpenSees_DIR>/build/activate.sh 

OpenSees Ex1a.Canti2D.Push.tcl 
```

#### 출력

```
       OpenSees -- Open System For Earthquake Engineering Simulation
                 Pacific Earthquake Engineering Research Center
        Version 3.8.0 64-Bit (1178c0134e08d06b1580f5ba64cf345ed0d6b38d)

      (c) Copyright 1999-2016 The Regents of the University of California
                              All Rights Reserved
  (Copyright and Disclaimer @ http://www.berkeley.edu/OpenSees/copyright.html)


Done!
```

# 벤치마크 테스트

사용 벤치마크: **Mega-tall Building (606 m)** — Tsinghua University (Lu et al., 2015)

- Model 1: 27,220 nodes (coarse mesh)
- Model 2: 81,572 nodes (fine mesh, subdivided shear walls & coupling beams)
- 입력 지진동: El-Centro (PGA = 220 cm/s², MCE level)
- 다운로드: http://www.thu-civil.net/download/OpenSees-Mega-tall-Building.zip

### PBS 스크립트

TBD

### 성능 결과

TBD

| select | mpiprocs | ompthreads | walltime (s) |
| ------ | -------- | ---------- | ------------ |
|        |          |            |              |

---

# 참고

- OpenSees 공식 문서 (빌드): https://opensees.github.io/OpenSeesDocumentation/developer/build.html
- OpenSees 예제 모음: https://opensees.berkeley.edu/wiki/index.php/Examples
- Mega-tall Building 벤치마크: http://www.luxinzheng.net/download/OpenSEES/Mega-tall_Building_Benchmark_OpenSees.htm
- Lu XZ et al., "A shear wall element for nonlinear seismic analysis of super-tall buildings using OpenSees", *Finite Elements in Analysis and Design*, 2015, 98: 14–25.
