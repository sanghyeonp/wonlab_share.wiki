<img src="https://img.shields.io/badge/R-276DC3?for-the-badge&logo=r&logoColor=white"/>

---

본 script는 원랩 서버에 정리되어있는 UK Biobank phenotype table에서 필요한 fields만 추출할 수 있는 script 입니다.  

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

2. `/src/ukb/ukb_field_extract.R`를 이용하기.
```
Rscript ukb_field_extract.R --field <UKB field ID(s)>
```
&nbsp;

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 argument는 필수 입니다.  
`--field` :  Extract 하고 싶은 UK Biobank field ID를 specify 하면 됩니다. 여러개 가능. `예) --field 129 130`  

- 아래 arguments들은 **optional arguments** 입니다.  
`--retain-all-instances` : (flag) 하나의 field에 여러 instances가 있는 경우가 있는데, 모든 instance를 다 extract 하고 싶으면 사용하시면 됩니다.  
`--drop-na` : (flag) Extract 된 fields의 phenotype data 중 missing이 있는 individual을 다 제외하고 싶을 때 사용하시면 됩니다.  

- 아래 arguments들은 결과 저장과 관련된 **optional arguments** 입니다.  
`--outf` : Name of the output files. Default='UKB_phenotype_extract.tsv'.  
`--outd` : Path to output directory. Default=Current working directory.  
`--delim-out` : Specify the delimiter for the output file. Options = [tab, comma, whitespace]. Default = tab.  

---

## Example

`/example/ukb/` 에 있는 예제를 참고하세요.

