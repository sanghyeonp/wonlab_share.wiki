<img src="https://img.shields.io/badge/Python-276DC3?for-the-badge&logo=python&logoColor=white"/>

---

# SNPs in LD

GWAS 분석을 하다보면 두 SNP이 서로 independent한지 genomic distance와 linkage disequilibrium (LD)를 고려하여 확인하곤 합니다.

이를 위해, LDlink (https://ldlink.nci.nih.gov/?tab=home)의 `LDpair`라는 tool을 사용할 수 있습니다.

`LDpair`는 하나의 pair를 비교하기에는 쉽지만, 만약 비교해야하는 SNP pair가 많다면, 활용하기 어려울 수 있습니다.

API를 이용해 R에서 loop를 통해 여러 SNP pair를 `LDpair`로 분석할 수 있지만, 매번 해당 서버에 접속하는 과정이 있어, 시간이 비교적 오래 걸립니다.

그래서 이 repository는 PLINK를 활용하여 multi-thread를 사용해 여러 SNP pair의 LD를 확인할 수 있는 script를 제공합니다.


---

### **To-do**


### **Version control**
*Version 1:*
- 
---

## How to use?
1. `git clone`을 활용해 관련 script를 다운로드 하기.
```
git clone https://github.com/sanghyeonp/SNPinLD.git
```

2. `snpinld.py`를 이용하여 LD관계 진행하기.
```
python3 snpinld.py ??
```
&nbsp;

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 arguments들은 필수 입니다.  
??

- 아래 arguments들은 input file과 관련된 **optional arguments** 입니다.  
??

---

## Additional explanation

- GWAS Catalog 설명  
GWAS Catalog에 report된 SNP들은 2023.01.31에 https://www.ebi.ac.uk/gwas/docs/file-downloads 에서 `All associations v1.0`를 다운로드 받았습니다.  
GRCh38은 총 227,119 reported SNP 그리고 GRCh37은 총 223,593 reported SNP이 있습니다.  
아래와 같이 preprocessing을 진행하였습니다.  
    - Autosome filtering (Chr 1 - 22)
    - SNP이 NAN인 것 제외
    - SNP P-value가 없는 것 제외
    - SNP P-value < 1e-5 filtering
    - 하나의 genomic position에 multiple SNP report 된 것들 제외
    - Duplicate SNP은 corresponding effect estimate, p-value, PubMed ID, trait을 모아서 각각 ,로 이어붙임.
    - Liftover를 이용해서 GRCh37인 데이터 만들기  


---

## Example

`/example` 에 있는 예제를 참고하세요.

---
## Contributors

---
## Reference
