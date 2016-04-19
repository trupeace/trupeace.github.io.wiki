
# S8400 개발 후 회고
1. 대부분의 개발인력이 충분한 능력이 있음에도 코드 수정시의 여파(새로운 버그 발생, 검증되지 않은 코드에 대한 상사의 문책)를 염려해 refactoring등을 꺼려함
    - Test 환경 구축이 필요
1. 코드가 수정되어도 만약의 사태를 대비한다는 명목으로 기존 코드를 남겨놓음
    - VCS(git, perforce) 생활화 필요

# Test 환경

## Test 환경 구축시 주의할 점
1. Test 환경과 개발 환경은 동시에 구축해야 함.
1. x86에서 compile & test 가능하여야 함.
1. 가능하면 정적 분석까지 포함

## TDD(Test-Driven Development)를 위하여 
1. Unity 또는 CppUnit 등 사용
1. Platform-Dependent와 Platform-Independent 분리 필요
1. Platform-Dependent의 경우 Emul-function 개발해야함
    - 예: driver 제작시 HW access는 cvmx_read_csr(addr), cvmx_write_csr(addr,val)로만 이루어지며 해당 function에 대한 x86용 emulation function 제공
1. Core or Common function의 경우 관련 인원 전체가 TDD환경을 이해하고 사용해야 함.
    - S8400의 경우 초기 개발은 본인이 하여 SSO, Common Library에 대한 빌드 환경(x86 & Octeon)을 구축하였으나 나중에 타 인력이 관련 모듈을 수정하며 빌드환경 전체가 무효화되어 버림(1~2회정도는 따라가지만 장기간 혹은 대량의 코드 수정후 변경은 혼자하기 벅참)
1. TDD 환경 구축후 Jenkins 등을 통하여 자동 빌드 & Test가 되도록 해야 함.
    - 현재 S8400은 보드 시험만 자동화
    - 보드 시험은 시간이 오래 걸리므로 코드 변경이 자주 발생하는 경우 어려움-> x86용 test case를 구축하고 버그 발생 및 수정시 해당 버그를 시험할 수 있는 test case 작성을 강제해야함.

