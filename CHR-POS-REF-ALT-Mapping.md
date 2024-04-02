<img src="https://img.shields.io/badge/Python-276DC3?for-the-badge&logo=python&logoColor=white"/>

---
# - 2024.02.12: 업데이트 예정입니다!

---

GWAS summary statistics를 다루다보면 rsID만 있고, 해당 rsID의 position 정보 (chromosome [CHR], base position [POS], reference allele [REF], and alternative allele [ALT])는 없는 경우가 있어, 해당 정보들을 mapping 할 수 있는 script 입니다.

해당 정보들은 NCBI에서 제공하는 모든 variant에 대한 vcf 파일을 활용하였습니다. (참고: `/data_common/data_common_readme.md`)

```
모든 variant에 대한 기준이 뭔데???
```

Genome build GRCh37, GRCh38 모두 mapping 가능합니다.


```
제한사항:
- HPC에서만 됨. => R 서버에서는 dask package의 read_parquet() 문제.
- 시간이 좀 오래 걸림.
    - SNP 1,000개 = 약 20분
    - SNP ~16,000,000개 = 약 1시간 30분
    - Summary statistics 마다 SNP의 수가 다르긴 하지만, 약 1시간 정도 잡아야 할 것 같습니다.
    - Bottleneck:
        - rsID 만으로는 어떤 chromosome인지 파악 불가능. 그래서 모든 chromosome 별로 다 확인해야함. => 지금은 X, Y, MT chromosome은 제외하고 autosome에 대해서만 default로 mapping하게 해놓음.
        - MAF를 가져올 정보를 얻을 수 있다면, MAF filtering으로 mapping할 때 비교 해야하는 SNP 수 줄일 수 있음.
        - 전체 데이터를 바로 `merge()` 하는 것 보다 GWAS summary statistics에 있는 SNP set에 대해서 filter하고 `merge()` 하는 것이 조금 더 빠른 것 확인. => R로 하는게 더 빠를려나?
```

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

2. `/src/map_snp_info/map_snp_info`를 이용하여 table 만들기.
```
python3 /src/map_snp_info/map_snp_info --file <Input file path> \
                                    --rsid-col <Column name with rsID> \
                                    --build <Genome build>
```
&nbsp;

&nbsp;

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 arguments들은 필수 입니다.  
    `--file` :  Path to the input file.  
    `--rsid-col`: Name of the rsID column in the input file.  
    `--build`: Genome build to map CHR, POS, REF, and ALT. Choices = [37, 38]   


- 아래 arguments들은 optional 입니다.  
    `--delim-in`: Delimiter of the input file. Default = "tab". Choices = ["tab", "comma", "whitespace", "formatted"]. Default = tab.  
    `--compression-in` : Specify compression type from the following ['zip', 'gzip', 'bz2', 'zstd', 'tar']. Default='infer'.  

    `--chromosome-filter`: Specify which chromosomes to include. Default = 'autosome'. If 'all' is specified, then chromosome X, Y, MT are included. Choices = ['autosome', 'all'].  

    `--outf`: Name of output file. Default = "abc.\<Input file name\>"  
    `--outd` : Directory where the output will be saved. Default = Current working directory.  
    `--delim-out` : Delimiter of the output file. Default = "NA", then identical delimiter as the input file. Choices = ["tab", "comma", "whitespace", "formatted"].  
    `--compression-out`: Specify compression type from the following ['NA', 'zip', 'gzip', 'bz2', 'zstd', 'tar']. Default='NA'.  


---

## Example

`/example/get_rsid_info/run_rsid_info.sh` 에 있는 예제를 참고하세요.
