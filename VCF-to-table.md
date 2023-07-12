<img src="https://img.shields.io/badge/Python-276DC3?for-the-badge&logo=python&logoColor=white"/>

---

VCF 파일 포멧을 table 형태로 저장해주는 script 입니다~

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

2. `/src/vcf2table/vcf2table.py`를 이용하기.
```
python3 /src/vcf2table/vcf2table.py --file <Input file path>
```


<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 arguments들은 필수 입니다.  
    `--file` :  Path to the input file.  


- 아래 arguments들은 optional 입니다.   
    `--delim-in`: Delimiter of the input file. Default = "tab". Choices = ["tab", "comma", "whitespace", "formatted"]. Default = tab.  
    `--compression-in` : Currently, only supports gzip compression. Specify from the following: ['gzip']. Default='NA'.   

    `--outf`: Name of output file. Default = "vcf2table.\<Input file name\>"  
    `--outd` : Directory where the output will be saved. Default = Current working directory.  
    `--delim-out` : Delimiter of the output file. Default = "NA", then identical delimiter as the input file. Choices = ["tab", "comma", "whitespace", "formatted"].  
    `--compression-out`: Currently, only supports gzip compression. Specify from the following: ['gzip']. Default='NA'.  


## Example

`/examples/vcf2table/run_example.sh` 에 있는 예제를 참고하세요.
