<img src="https://img.shields.io/badge/Python-276DC3?for-the-badge&logo=python&logoColor=white"/>

# THIS IS DEPRECATED. DO NOT USE. (AS OF 2023.12.14)

- rsID annotation 외에 gene annotation까지 진행해서 너무 오래 걸린다는 단점.

- R script로 간소화 가능.

---

- src 업데이트 있음. --> --infer-col 변경. --> wiki 업데이트 하기.


---

GWAS summary statistics를 다루다 보면 SNP의 chromosome, base position, reference allele, alternative allele에 대한 정보는 있지만 rsID가 없는 경우가 흔히 있습니다.  
또 GWAS 분석 전, genotype data를 QC를 하다보면 rsID mapping이 필요한 때가 필요합니다.  

rsID를 mapping을 할 때, 흔히 ANNOVAR software를 사용하게 되는데요. 하지만 ANNOVAR를 돌리기 위해서는 준비과정이 필요하고, alternative allele과 reference allele이 flip 된 경우까지 고려해서 mapping을 해야합니다. 이 과정들을 보다 쉽게 하기 위해서 script를 작성해 보았습니다.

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

2. `/src/annovar/run_annovar.py`를 이용하여 table 만들기.
```
python3 /src/annovar/run_annovar.py --file <Input file path>
```
&nbsp;

**Input data 관련.**  
Input file에는 chromosome, base position, reference allele, 그리고 alternative allele에 대한 column이 필수로 필요합니다. 만약 해당 정보들이 unique identifier (CHR:POS:REF:ALT)와 비슷한 형식으로 되어있다면, `--infer-chr-pos-ref-alt`를 활용해 주세요!

&nbsp;

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 arguments들은 필수 입니다.  
    `--file` :  Path to the input file.  

    만약 chromosome, base position, reference allele, alternative allele column이 있다?  
    `--chr-col`: Name of the chromosome column in the input file. Default = 'CHR'.  
    `--pos-col`: Name of the base position column in the input file. Default = 'POS'.  
    `--ref-col`: Name of the reference allele column in the input file. Default = 'REF'.  
    `--alt-col`: Name of the alternative allele column in the input file. Default = 'ALT'.  

    만약 unique identifier에서 chromosome, base position, reference allele, alternative allele를 infer 해야한다?  
    `--infer-chr-pos-ref-alt`: Specify column name, data format, and separator to infer chr and pos from specified column. For example, column named 'variant' have variant name '2:179816990:C:T' where chromosome and position can be inferred as 2 and 179816990, respectively. Then, specify as follows: `--infer-chr-pos-ref-alt variant CHR:POS:REF:ALT :`  


- 아래 arguments들은 optional 입니다.  
    `--delim-in`: Delimiter of the input file. Default = "tab". Choices = ["tab", "comma", "whitespace", "formatted"]. Default = tab.  
    `--compression-in` : Specify compression type from the following ['zip', 'gzip', 'bz2', 'zstd', 'tar']. Default='infer'.  

    `--outf`: Name of output file. Default = "geneannot.\<Input file name\>"  
    `--outd` : Directory where the output will be saved. Default = Current working directory.  
    `--delim-out` : Delimiter of the output file. Default = "NA", then identical delimiter as the input file. Choices = ["tab", "comma", "whitespace", "formatted"].  
    `--out-compression`: Specify compression type from the following ['NA', 'zip', 'gzip', 'bz2', 'zstd', 'tar']. Default='NA'.  

    `--do-not-save-annotated-input`: (flag) Specify to avoid saving annotated input file. Default = False.  
    `--save-unannotated-snp`: (flag) Specify to save un-annotated SNP list as chr:pos:ref:alt format with following file name: "unannotated_variant.list". Default = False.  
    `--save-flipped-snp`: (flag) Specify to save flipped SNP list with columns chr:pos:ref:alt and chr:pos:ref:alt_new and with following file name: "flipped_variant.list". Default = False.  
    `--save-mapping-file`: (flag) Specify to save the SNP mapping file that can be used to map GWAS summary statistics from identical cohort. Columns are ["chr_pos_ref_alt", "chr_pos_ref_alt_new", "rsid"] and tab-delimited. Saved with the following file name: "mapping.file". Default = False.  
    `--delete-intermediate-files`: (flag) Specify to delete all the intermediate files generated during annotation. Default = False.  

---

## Example

`/example/annovar/run_example.sh` 에 있는 예제를 참고하세요.

