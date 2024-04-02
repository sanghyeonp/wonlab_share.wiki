<img src="https://img.shields.io/badge/Python-276DC3?for-the-badge&logo=python&logoColor=white"/>

---
# - 2024.02.12: 업데이트 예정입니다.

---

Allele frequency (AF)를 reference에서 mapping 할 수 있는 script 입니다.

1000 Genome phase 3 에서 제공하는 global AF, East-asian AF, European AF, American AF, African AF, South-asian AF에 대해서 mapping을 할 수 있습니다. 

Allele frequency는 input file에서 specify한 A1 column에 align되어 mapping 됩니다.

Alternative allele, minor allele, and effect allele에 대해서 헷갈린다면 [여기](https://github.com/sanghyeonp/wonlab_share/blob/master/study_notes/GWAS/allele-terminology-and-hormonizing.md)를 참고해주세요!

현재 제한사항이 몇가지가 있습니다.  
- MAF를 1000 Genome phase 3 에서 제공하는 것만 mapping이 가능하다는 점 --> 추후에 GNOMAD reference도 업데이트 예정.
- Chromosome, base position 으로만 mapping이 가능한 점 --> 추후에 rsID로도 mapping 할 수 있게 업데이트 예정.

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

2. `/src/map_af/map_af.py`를 이용하기.
```
python3 /src/map_af/map_af.py --file <Input file path> \
                            --chr-col <Column name for chromosome> \
                            --pos-col <Column name for base position> \
                            --a1-col <Column name for effect allele> \
                            --ancestry <Specify ancestry>
```
&nbsp;

```
중요!
>> Input file의 SNP position은 GRCh37로 되어있어야 합니다.
```

&nbsp;

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 arguments들은 필수 입니다.  
    `--file` :  Path to the input file.  
    `--chr-col`: Name of the chromosome column in the input file.  
    `--pos-col`: Name of the base position column in the input file.  
    `--a1-col`: Name of the a1 column, which is effect allele, in the input file.  
    `--ancestry`: Specify ancestry (or ancestries if MAF from multiple ancestries are required.). Choices = ['GLOBAL', 'EAS', 'EUR', 'AMR', 'AFR', 'SAS']. EAS: East-asian; EUR: European; AMR: American; AFR: African; SAS: South-asian.  

- 아래 arguments들은 optional 입니다.  
    `--source`: Source to annotate MAF. 아직 1000 Genome phase 3 밖에 없습니다. Choices = ['1kgp3'].  
    `--delim-in`: Delimiter of the input file. Default = "tab". Choices = ["tab", "comma", "whitespace", "formatted"]. Default = tab.  
    `--compression-in` : Specify compression type from the following ['zip', 'gzip', 'bz2', 'zstd', 'tar']. Default='infer'.  

    `--chromosome-filter`: Specify which chromosomes to include. Default = 'autosome'. If 'all' is specified, then chromosome X, Y, MT are included. Choices = ['autosome', 'all'].  

    `--outf`: Name of output file. Default = "af.\<Input file name\>"  
    `--outd` : Directory where the output will be saved. Default = Current working directory.  
    `--delim-out` : Delimiter of the output file. Default = "NA", then identical delimiter as the input file. Choices = ["tab", "comma", "whitespace", "formatted"].  
    `--compression-out`: Specify compression type from the following ['NA', 'zip', 'gzip', 'bz2', 'zstd', 'tar']. Default='NA'.  


---

## Example

`/examples/map_af/run_example.sh` 에 있는 예제를 참고하세요.
