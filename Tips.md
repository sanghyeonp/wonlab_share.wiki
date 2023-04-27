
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

# 논문 검색

## Sort Google Scholar results by citation per year
논문 검색할 때 Google Scholar를 많이 활용하실거라 생각합니다.  
하지만 keyword(s)를 검색을 하면 relevance나 date으로 밖에 sorting할 수가 없는데요.  
아래 GitHub repository를 이용하면 쉽게 citation per year로 impact가 높은 literature를 찾을 수 있습니다.  

https://github.com/WittmannF/sort-google-scholar