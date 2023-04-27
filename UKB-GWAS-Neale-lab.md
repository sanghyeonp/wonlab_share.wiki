<img src="https://img.shields.io/badge/R-276DC3?for-the-badge&logo=r&logoColor=white"/>

---

본 script는 UKB Neale lab에서 제공하는 GWAS summary statistics를 reformatting 할 수 있는 script 입니다.  
해당 script를 만들게 된 계기는 두가지가 있습니다.  
1. UKB Neale lab GWAS summary statistics를 다운로드 받으면 아래 column들이 있습니다.

    ```
    variant	minor_allele	minor_AF	low_confidence_variant	n_complete_samples	AC	ytx	beta	se	tstat	pval
    ```

    기본적으로 많이 사용되는 정보인 chromosome, base position, effect allele (A1), reference allele (A2), effect allele frequency (EAF), rsID 등이 없습니다.  
    그래서 해당 정보들을 직접 mapping해서 가져와야 합니다.  

    <details>
    <summary> Effect allele과 minor allele의 차이 </summary>

        UKB GWAS summary statistics에는 기본적으로 minor allele frequency (MAF)에 대한 정보가 있습니다. 하지만 MAF가 항상 effect allele (A1)의 frequency를 의미하지는 않습니다.  

        Effect allele: the allele of a genetic variant that is associated with the trait or disease being studied  
        Minor allele: the less common allele at a given genetic variant  

        그래서 `minor_allele` 이라는 column을 따로 제공해주는 것 입니다. GWAS downstream 분석에서는 EAF 정보가 필요한 경우가 있을 수 있고, EAF가 MAF라고 가정하고 분석을 진행하게 되면 잘 못 분석하게 되는 경우가 생길 수 있습니다.  

        그래서 이런 부분을 고려하여 EAF 및 MAF 정보를 얻을 수 있도록 script 작성 하였습니다.  

        자세한 정보는 아래 article을 참고해주세요.  
        https://academic.oup.com/ije/article/49/5/1734/5900777

    </details>


2. 모든 UKB Neale lab GWAS summary statistics에 동일한 방법으로 reformatting을 진행하고 싶었습니다.

---
## Sources

Neale lab site: http://www.nealelab.is/uk-biobank  
Neale lab UKB GWAS summary statistics manifest: https://docs.google.com/spreadsheets/d/1kvPoupSzsSFBNSztMzl04xMoSC3Kcx3CrjVf4yBmESU/edit?ts=5b5f17db#gid=227859291  


---

### **To-do**

### **Version control**
*Version 1:*

---

## How to use?
1. `git clone`을 활용해 관련 script를 다운로드 하기.
```
git clone https://github.com/sanghyeonp/wonlab_share.git
```

2. `/src/gwas_sumstat/gwas_sumstat_ukb_neale.R`를 이용하기.
```
Rscript gwas_sumstat_ukb_neale.R --gwas <Neale lab GWAS summary statistics> \
                                --retain-col <Column names to retain>
```
&nbsp;

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 argument는 필수 입니다.  
`--gwas` : Path to the GWAS summary statistics.  
`--retain-col` : Name of the columns to retain. Options [RSID, CHR, POS, ALT, REF, EAF, MAF, BETA, SE, PVAL, N, INFO, Z]. GWAS summary statistics에 있는 option 외의 column들은 해당 column의 이름을 specify 하면 됩니다.  

- 아래 arguments들은 **optional arguments** 입니다.  
`--rename-col` : `--retain-col`에서 specify한 column들의 변경할 이름을 specify 하면 됩니다. `--retain-col`에서 specify한 column의 수 및 순서에 맞춰주세요.  
`--maf-filter` : MAF filter 할 threshold를 specify 하실 수 있습니다. Default = 0.  
`--keep-no-rsid` : (flag) 해당 argument를 사용하면 rsID가 mapping 되지 않은 SNP들을 제외 시키지 않습니다. Default = FALSE.  
`--keep-duplicates` : (flag) 해당 argument를 사용하면 duplicated된 SNP들을 제외 시키지 않습니다. Default = FALSE.  
`--keep-na` : (flag) 해당 argument를 사용하면 missing value가 있는 SNP들을 제외 시키지 않습니다. Default = FALSE.  

- 아래 arguments들은 결과 저장과 관련된 **optional arguments** 입니다.  
`--outf` : Name of the output files. Default='UKB_phenotype_extract.tsv'.  
`--outd` : Path to output directory. Default=Current working directory.  
`--delim-out` : Specify the delimiter for the output file. Options = [tab, comma, whitespace]. Default = tab.  

---

## Example

`/example/gwas_sumstat/` 에 있는 예제를 참고하세요.

