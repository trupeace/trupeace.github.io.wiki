# Summary

## 1. MIPS memory architecture
  - 4 section 구조
    + address[63:62] determines section
  - xkseg : 0xc000_0000_0000_0000-0xffff_ffff_ffff_ffff
    + Kernel mapped
  - xkphys: 0x8000_0000_0000_0000-0xbfff_ffff_ffff_ffff
    + Kernel Unmapped
    + a window into physical address space
    + unmapped! 즉 address translation 없이 PA를 주기 위한 방법이라고 생각하면 됨.
  - xsseg : 0x4000_0000_0000_0000-0x7fff_ffff_ffff_ffff
    + Supervisor Mapped
    + 보통 사용안함
  - xuseg : 0x0000_0000_0000_0000-0x3fff_ffff_ffff_ffff
    + User Mapped
    + user applications이 사용하는 주소 영역
  - 정리하면 xkphys 제외하고 모두 virtual 주소임
    + MIPS에서 IO space및 shared system memory 접근을 위하여 0x8로 시작하는 아래 주소 사용
    + system memory(bootmem_alloc,cvmx_shared): 0x8000_0000_xxxx_xxxx
    + CSR(PSM,HAB,...)및 SMEM: 0x8001_dxxx_xxxx_xxxx
    + 위의 이유로 MIPS에서는 0x8xxx_xxxx_xxxx_xxxx인 주소에서 8은 단순 MIPS section을 의미하므로 device driver(예: bphy job descriptor)에서는 PA인 0x0xxx_xxxx_xxxx_xxxx으로 변경되어야 함.

## 2. MIPS memory map
  - VA(Virtual Address):  64b address
    + 상기 section 정보 참조
  - PA(Physical Address): 49b
    + PA[48] = 0 -> system memory(DDR) space
      > 예: 0x8000_0000_2000_0000(shared memory)
    + PA[49] = 1 -> I/O space(BPHY(PSM, SMEM, HAB, DAB), PKO/PKI/SSO/FPA/...)
      > 예: 0x8001_d000_0000_0000(smem base address)

## 3. system memory
  - PA[48] = 0
  - 3 region
    + DR0: 0x0_0000_0000++256MB
    + DR1: 0x4_1000_0000++256MB
    + DR2: 0x0_2000_0000++15.5GB
    + 중간의 0x0_1000_0000++256MB는 Boot Bus용
    + 중간의 BootBus로 인해 요상한 모양으로 보임


## 4. SE-S의 특징
  - 동일 이미지를 multi-core에 load 가능
    + Read-only 영역(RO data, code)는 동일하게 사용
    + RW data는 core별로 확보 필요
    + booter에서 load시 RW data의 VA에 코어별로 다른 PA를 할당
  - 256MB이상 크기 이미지 불가
    + 메모리 크기는 상관없고 elf 이미지의 크기임
    + 이미지는 BootBus영역(0x1000_0000-0x1fff_ffff)에 위치하여야 하며 해당 영역이 256MB
    + 몇가지 설정을 통해 256MB이상 사용가능하나 로드시 속도등의 문제가 있으므로 해당 제약은 지킬 것을 추천함.
 

## 5. MIPS shared memory
  - local variable은 코어간 공유 불가
    + 즉 일반적으로 선언한 변수는 VA이며 다른 코어 및 bphy에서 접근 불가
  - shared system memory는 다음 방법으로 사용
    + toolchain 활용
        * cvmx_shared vs bootmem_alloc
        * cvmx_shared는 load 속도가 느림
        * cvmx_shared는 pointer와 같이 간단한 정보 저장 용도
         CVMX_SHARED uint64_t mbox_bits[CVMX_MAX_CORES];
        * 대량의 data는 bootmem_alloc으로 할당
    + 직접 주소 할당
        * smem의 경우 사용
        * ddr의 경우 해당 방법사용시 library가 제공하는 memory allocation 기능과 충돌가능성이 있으므로 비추천

## S8400 관련 참고사항
  - 메모리 설정
    + 시험을 위해 memsize는 충분히 크게  잡고 하길 추천
      현재 Simulator에서 4GB이상은 에러 발생하는데 원인 불명
    + -memsize=2048
  - binary data load
    + -ld=0x100000000:<file>
        * 0x1_0000_0000은 2GB밖의 주소이므로 bootmem_alloc함수와 충돌하지 않음
	+ bootmem_alloc함수의 특성이 주소 미지정시 system memory를 높은 주소에서 낮은 주소로 할당
        * MIPS에서 해당 번지 읽을 때는 0x8000_0001_0000_0000으로 접근
 


