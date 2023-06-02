<img src="https://img.shields.io/badge/Python-276DC3?for-the-badge&logo=python&logoColor=white"/>

---

GWAS 분석을 하다보면 두 SNP이 서로 independent한지 genomic distance와 linkage disequilibrium (LD)를 고려하여 확인하곤 합니다.

이를 위해, LDlink (https://ldlink.nci.nih.gov/?tab=home)의 `LDpair`라는 tool을 사용할 수 있습니다.

`LDpair`는 하나의 pair를 비교하기에는 쉽지만, 만약 비교해야하는 SNP pair가 많다면, 활용하기 어려울 수 있습니다.

API를 이용해 R에서 loop를 돌려 여러 SNP pair를 `LDpair`로 분석할 수 있지만, 매번 해당 서버에 접속하는 과정이 있어, 시간이 비교적 오래 걸립니다.

그래서 이 repository는 PLINK를 활용하여 multi-processing으로 여러 SNP pair의 LD를 확인할 수 있는 script를 제공합니다.

LD를 compute할 때, 현재 사용 가능한 reference는 아래와 같습니다.
- 1000 Genome phase 3
    - European
    - East-asian
- UK Biobank (=> 사용 권장하지는 않음. Bfile이 너무 커서 computationally heavy)
    - European
    - Asian
    - Black
    - Chinese

---

### **To-do**


### **Version control**
*Version 1:*
- 
---

# Single SNP-pair LD computation
## How to use?
1. `git clone`을 활용해 관련 script를 다운로드 하기.
```
git clone https://github.com/sanghyeonp/wonlab_share.git
```

2. `/src/compute_ld/compute_ld_single.py`를 이용하기.
```
python3 /src/compute_ld/compute_ld_single.py --snp1 <First SNP> \
                                    --snp2 <Second SNP> \
                                    --variant-identifier <SNP format> \
                                    --reference <Reference genome selection> \
                                    --ancestry <Ancestry selection>
```
&nbsp;

```
계산된 R2를 저장해주지는 않고, terminal에서 print해주기만 합니다!
```

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 arguments들은 필수 입니다.  
    `--snp1` :  SNP 1. Either in rsID format or chr:pos format.  
    `--snp2` :  SNP 2. Either in rsID format or chr:pos format.  
    `--variant-identifier`: Type of variant identifier. Choices = ["rsid", "chr:pos"].  
    `--reference`: Type of reference. Choices = ["1kg", "ukb"].  
    `--ancestry`: Ancestry of the input file. Choices from 1kg = ["European", "East-asian"]. Choices from ukb = ["European"].  


---

# Multi SNP-pair LD computation
## How to use?
1. `git clone`을 활용해 관련 script를 다운로드 하기.
```
git clone https://github.com/sanghyeonp/wonlab_share.git
```

2. `/src/compute_ld/compute_ld.py`를 이용하기.
```
python3 /src/compute_ld/compute_ld.py --file-in <Input file path> \
                                    --variant-identifier <SNP format> \
                                    --reference <Reference genome selection> \
                                    --ancestry <Ancestry selection>
```
&nbsp;

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 arguments들은 필수 입니다.  
    `--file-in` :  Path to the input file.  
    ```
    Input 파일은 SNP pair에 대한 column을 가지고 있어야 합니다.
    예제) SNPs in rsID format
    SNP1 SNP2
    rs1 rs3
    rs2 rs3

    예제) SNPs in chr:pos format
    SNP1 SNP2
    1:132 1:101
    1:133 1:123
    ```
    `--variant-identifier`: Type of variant identifier. Choices = ["rsid", "chr:pos"].  
    `--reference`: Type of reference. Choices = ["1kg", "ukb"].  
    `--ancestry`: Ancestry of the input file. Choices from 1kg = ["European", "East-asian"]. Choices from ukb = ["European"].  

- 아래 arguments들은 optional 입니다.  
    `--delim-in`: Delimiter of the input file. Default = "tab". Choices = ["tab", "comma", "whitespace", "formatted"]. Default = tab.  

    `--threads`: Number of threads to use. Default = 1.  
    `--all-possible-pairs`: (flag) Specify to compute LD for all possible pairs from SNP1 and SNP2 list. Default = False.  

    `--outf`: Name of output file. Default = "r2.\<Input file name\>"  
    `--outd` : Directory where the output will be saved. Default = Current working directory.  
    `--delim-out` : Delimiter of the output file. Default = "NA", then identical delimiter as the input file. Choices = ["tab", "comma", "whitespace", "formatted"].  


---
## Example

`/examples/compute_ld` 에 있는 예제를 참고하세요.

---
## Contributors

---
## Reference
