
# Server

## R-server

### - R-studio에서 CPU restrict 하기.
`RhpcBLASctl` package의 `blas_set_num_threads` function을 이용하면 됩니다.  
`blas_set_num_threads`에 cpu를 몇개 사용할 건지 specify 해주면 됩니다.  

```
# CPU 2개만 사용해!
library(RhpcBLASctl)
blas_set_num_threads(2)
```