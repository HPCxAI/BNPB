# GeoClaw

| Field           | Value                                                        |
| --------------- | ------------------------------------------------------------ |
| **Name**        | GeoClaw                                                      |
| **Version**     | 5.14                                                         |
| **Category**    |                                                              |
| **Homepage**    | https://www.clawpack.org/geoclaw.html                        |
| **Source code** | https://www.clawpack.org/installing_pip.html#install-quick-pyclaw |
| **Tested on**   | Intel(R) Xeon Phi 7250 (KNL)                                 |
| **Benchmark**   |                                                              |
| **Assignee**    | kim, jeonghun                                                |
| **Status**      | None                                                         |

---

# 설치

## 환경 (conda)

```bash
conda create --name clawpack_test python==3.12 -y
conda activate clawpack_test

```

## 의존성

| Name     | Version  | Installation Method |
| -------- | -------- | ------------------- |
| CMake    | 3.26.2   | cmake/3.26.2        |
| Python   | 3.12     | conda               |
| GCC      | 10.2.0   | gcc/10.2.0          |
| MPI      | 3.1.0    | openmpi/3.1.0       |
| MKL      | 2024.2.2 | pip                 |
| meson    | 1.9.2    | pip                 |
| ninja    | 1.13.0   | pip                 |
| numpy    | 2.4.4    | pip                 |
| scipy    | 1.17.1   | conda               |
| clawpack | 5.14.0   | pip                 |

### pip / conda install

```python
pip install meson-python
pip install ninja
pip install numpy matplotlib
conda install scipy
pip install clawpack
```

- pip install 설치 시, url 관련 오류 발생시 url 수정 예시

```
$ pip config list
global.index-url='https://pypi.qlu.edu.cn/simple'

$ pip config unset global.index-url
$ pip config set global.index-url https://pypi.org/simple

$ pip config list
global.index-url='https://pypi.org/simple'
```

# 실행 테스트

예실 

- GeoClaw topotools examples

**Example Download**

```
pip install --src=$PWD --user --no-build-isolation -e git+https://github.com/clawpack/clawpack.git@v5.14.0#egg=clawpack
```

#### 실행 방법

```bash
export CLAW=<CLAW_DIR_PATH>
mkdir $CLAW/1_test && cd $CLAW/1_test
cp -r $CLAW/geoclaw/examples/tsunami/chile2010_adjoint .

cd adjoint
make all
```

#### 출력

```
============================== Timing Data ==============================

Integration Time (stepgrid + BC + overhead)
Level           Wall Time (seconds)    CPU Time (seconds)   Total Cell Updates
  1                     5.050                  5.038            0.347E+07
  2                     0.060                  0.060            0.368E+05
total                   5.110                  5.098            0.351E+07

All levels:
stepgrid                5.046                  5.034    
BC/ghost cells          0.062                  0.062
Regridding              0.161                  0.160  
Output (valout)         1.276                  0.291  

Total time:             6.647                  5.599  
Using  1 thread(s)

```

# 참고

- Clawpack 공식 Docs : https://www.clawpack.org/contents.html
