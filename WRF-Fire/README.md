# WRF-Fire

| Field           | Value                                                |
| --------------- | ---------------------------------------------------- |
| **Name**        | WRF                                                  |
| **Version**     | 4.7.1                                                |
| **Category**    |                                                      |
| **Homepage**    | https://www.mmm.ucar.edu/models/wrf                  |
| **Source code** | https://github.com/wrf-model/WRF/releases/tag/v4.7.1 |
| **Tested on**   | Intel(R) Xeon Phi 7250 (KNL)                         |
| **Benchmark**   |                                                      |
| **Assignee**    | kim, jeonghun                                        |
| **Status**      | None                                                 |

---

# 설치

## 의존성

| Name   | Version     | Installation Method |
| ------ | ----------- | ------------------- |
| INTEL  | oneapi 21.2 | intel/oneapi_21.2   |
| MPI    | oneapi 21.2 | impi/oneapi_21.2    |
| MKL    | oneapi 21.2 | oneapi_21.2         |
| HDF4   | 4.2.13      | hdf4/4.2.13         |
| NETCDF | 4.6.1       | netcdf/4.6.1        |
| NCL    | 6.6.2       | ncl/6.6.2           |

### Download

```bash
wget https://github.com/wrf-model/WRF/releases/download/v4.7.1/v4.7.1.tar.gz
```

**Source Build**

```bash
tar -xzvf v4.7.1.tar.gz

cd WRFV4.7.1
./configure
...
Enter selection [1-83] : 70
Compile for nesting? (1=basic, 2=preset moves, 3=vortex following) [default 1]: 1
...

./compile em_fire

ls main |grep exe
ideal.exe
wrf.exe
```

# 실행 테스트

예실 

- WRF Fire Example

#### 실행 방법

```bash
cd <WRF DIR PATH>/test/em_fire
./ideal.exe
./wrf.exe
```

#### 출력

```
FIRE:Time       0.500 s Fire area              0.196E+00 m^2
...
FIRE:Time    2400.000 s Fire area              0.389E+06 m^2
...
FIRE:Time    3600.000 s Fire area              0.584E+06 m^2
d01 0001-01-01_01:00:00 wrf: SUCCESS COMPLETE WRF
```



![wrf_output](./wrf_output.png)

### **참고**

- WRF 공식 Github : https://github.com/wrf-model/WRF
- WRF test_cases : https://github.com/wrf-model/WRF/blob/master/doc/README.test_cases
