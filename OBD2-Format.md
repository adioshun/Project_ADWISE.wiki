# 1. Reading Real-Time Data

> Resource : www.obdsol.com

```
## Connect to the Tester
ELM327 v1.3a
AT SP 0 ## Set/verify the Protocol 
AT DP 
010C ## Get Inofrmation 
```
010C  Get RPM = Real-time parameters are accessed through `Mode 01` +  `Parameter ID 0C`

# 2. Table of OBD-II PIDs
- [Wikipedia](https://en.wikipedia.org/wiki/OBD-II_PIDs)

# 3. Table of OBD-II PIDs (In korean)
- [OBD관련프로그래밍정보](http://delta75.tistory.com/504)