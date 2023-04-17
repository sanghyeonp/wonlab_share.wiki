<img src="https://img.shields.io/badge/Python-276DC3?for-the-badge&logo=python&logoColor=white"/>

---

해당 script는 NCBI Entrez gene ID를 gene symbol로 mapping 할 때 사용할 수 있습니다.  
저는 MAGMA gene-based analysis 결과를 mapping 할 때 사용하였습니다.  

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

2. `/src/gene_annotation/NCBI_Entrez_ID_to_symbol.py`를 이용하여 table 만들기.
```
python3 /src/gene_annotation/Ensembl_gene_annotation.py --file <Input file path> \
                            --gene-id-col <Column name having NCBI Entrez gene ID>
```
&nbsp;

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

- 아래 arguments들은 필수 입니다.  
`--file` :  Path to the input file.  
`--gene-id-col` :  Column name of NCBI Entrez gene ID in the input file.  

- 아래 arguments들은 optional 입니다.  
`--delim-in`: Delimiter of the input file. Default = "tab". Choices = ["tab", "comma", "whitespace", "formatted"]. Default = tab.  
`--skip-rows` : Specify the number of first lines in the input file to skip. Default = 0.  

`--outf`: Name of output file. Default = geneannot.<Input file name>  
`--outd` : Directory where the output will be saved. Default = Current working directory.  

---

## Example

`/example/gene_annotation/run_example_NCBI_Entrez.sh` 에 있는 예제를 참고하세요.

