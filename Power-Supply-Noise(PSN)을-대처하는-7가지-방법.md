[reference](http://www.realworldtech.com/steamroller-clocking/)


## 배경
PDN(Power Delivery Network)

Power Supply ---> Motherboard ---> Voltage Regulator ---> Core logic(Processor Socket, Package, die)
             12V              12V                     1V

## 문제점
- ideal하게는 1V가 항상 constant이어야 하나 
- dI/dt event발생시 voltage droop(first droop)발생
    + current draw의 급격히 변화.
    + 대량의 gate가 switch할 때(power gating하다가 active할 때 idle한 SIMD unit을 켜고 사용할 때)
- dI/dt events들이 PDN과 interact하여 추가적인 delayed voltage droop 발생(2nd, 3rd droop)
- 1st, 2nd, 3rd droop들이 동시에 발생하는 worst case에서 10-15% 정도 voltage를 drop함.
- Vmin을 유지하지 못하여 undetectable error 발생

## 해결책: PSN을 대처하는 7가지 방법
### 1. Vmin을 violate하지 않도록 static frequency를 감소.
-  10-15% droop에 대해 10-15% frequency 감소

### 2. static voltage supply를 증가
-  통상 20-30% 파워 낭비

### 3. decoupling capacitance
-  프로세서/패키지 비용 증가, on-die capacitor의 경우 어렵고 특허 이슈 있음
 >    intel: customized MIM capacitor
 >    IBM: 비싼 deep trench process 사용

### 4. 2를 확장하여 low activity기간 동안 동적으로 voltage 증가
-  low activity시 파워 증가, 큰 dI/dt경우에 적용이 어렵고 high activity period의 dI/dt는 적용이 어려움

### 5. 빠른 voltage regulator사용하여 2nd/3rd drrop을 제거
-  Haswell은 140MHz IVR사용
-  IVR의 비용 및 특허 문제, 1st droop 문제는 미해결

### 6. Microarchitecture 수준의 current draw throttling
>  Itanium은 dI/dt events동안(vector unit등) instruction issue수를 제약
>  IPC감소와 instruction scheduling 문제

### 7. Adaptive Clocking
-  1+4방식, 동적으로 voltage증가 대신 clock을 감소
-  AMD steamroller에 적용(ISSCC 2014 session 5.6)
    +  2 key components: voltage droop detector, adaptive clocking component
    +  response latency(현재 3cycle수준)가 작을 수록 threshold를 aggresive하게 적용하여 power saving 가능

