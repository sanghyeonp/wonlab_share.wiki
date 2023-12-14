<img src="https://img.shields.io/badge/R-276DC3?for-the-badge&logo=r&logoColor=white"/>

```
Update (2023.12.14)
    - R 코드를 이용해서 새로 작성을 해보았습니다.
    - 이전보다 rsID mapping하는 속도가 훨씬 빨라졌습니다.
```

---

GWAS summary statistics를 다루다 보면 SNP의 chromosome, base position, reference allele, alternative allele에 대한 정보는 있지만 rsID가 없는 경우가 흔히 있습니다.  
또 GWAS 분석 전, genotype data를 QC를 하다보면 rsID mapping이 필요한 때가 필요합니다.  

rsID를 mapping을 할 때, 흔히 ANNOVAR software를 사용하게 되는데요. 하지만 ANNOVAR를 돌리기 위해서는 준비과정이 필요하고, alternative allele과 reference allele이 flip 된 경우까지 고려해서 mapping을 해야합니다. 이 과정들을 보다 쉽게 하기 위해서 script를 작성해 보았습니다.


---

## How to use?
1. `git clone`을 활용해 관련 script를 다운로드 하기.
```
git clone https://github.com/sanghyeonp/wonlab_share.git
```

2. `./src/annovar/annovar_rsid_map.R`를 이용하여 rsID annotation 하기.
```
Rscript /src/annovar/annovar_rsid_map.R --gwas <Input GWAS path>
```

&nbsp;

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 arguments들은 필수 입니다.  
    `--gwas` :  Path to GWAS summary statistics.  

  

- 아래 arguments들은 optional 입니다.  
    `--delim-in`: Delimiter of the input file. Default = "tab". Choices = ["tab", "comma", "whitespace", "formatted"]. Default = tab.  
    
    `--chr-col`: Name of the chromosome column in the input file. Default = 'CHR'.  
    `--pos-col`: Name of the base position column in the input file. Default = 'POS'.  
    `--ref-col`: Name of the reference allele column in the input file. Default = 'REF'.  
    `--alt-col`: Name of the alternative allele column in the input file. Default = 'ALT'.

    `--genome-build`: Genome build of GWAS summary statistics. Default=19. Options = 19, 38.  
    `--dbgap-build`: dbGAP build for rsID annotation. Default=150. Options = 142, 144, 147, 150.

    `--nthread`: Number of threads to use. Default=1.

    `--rm-flip-col`: (flag) Specify to remove the 'flipped' column from the output. Default=FALSE.  
    `--no-gwas-annotation`: (flag) Specify to not save annotated GWAS summary statistics. Default=FALSE.  
    `--save-mapping-file`: (flag) Specify to save the rsID mapping file. Default=FALSE.  

    `--outf`: Name of the output file. Default='annovar_temp'
    
    
---

## Example

`/example/annovar/run_example.sh` 에 있는 예제를 참고하세요.

