<img src="https://img.shields.io/badge/Python-276DC3?for-the-badge&logo=python&logoColor=white"/>

---

**(2023.11.21) BioMart R package를 사용하세요!!!**

---

GWAS downstream 분석을 하다가 보면은 (e.g., gene prioritization) gene에 대한 annotation이 필요할 때가 있습니다.  
여기서 annotation이라 함은 gene의 transcription start site (TSS) 정보, gene의 strand information 등의 정보를 mapping하는 것을 의미합니다.  
이 script로는 Ensembl gene ID로 정의 되어있는 gene들의 chromosome, TSS, strand, gene symbol information을 mapping할 수 있습니다.

Single gene query mode가 있고, Ensembl ID list가 있는 파일을 만들어 여러 gene에 대한 annotation을 얻을 수 있습니다.

---

### **To-do**
- verbose output

### **Version control**
*Version 1:*


---

## How to use?
1. `git clone`을 활용해 관련 script를 다운로드 하기.
```
git clone https://github.com/sanghyeonp/wonlab_share.git
```

2. `/src/gene_annotation/Ensembl_gene_annotation.py`를 이용하여 table 만들기.
```
python3 /src/gene_annotation/Ensembl_gene_annotation.py --file <Input file path> \
                            --gene-id-col <Column name having Ensembl gene ID>
```
&nbsp;

<ins>**아래는 현재 구현되어있는 arguments에 대한 설명입니다.**</ins>

**Single gene query mode**

`--single-gene` : (flag) 하나의 gene에 대한 query 결과를 얻고 싶을 때 specify 하면 됩니다.  
`--ensembl-id` : Query 하고자 하는 하나의 gene에 대한 Ensembl ID를 specify 하면 됩니다.

**Multiple genes query mode**

`--file` :  Path to the input file.  
`--gene-id-col` :  Column name of Ensembl gene ID in the input file.  

아래 arguments들은 optional 입니다.  
`--delim-in`: Delimiter of the input file. Default = "tab". Choices = ["tab", "comma", "whitespace", "formatted"]. Default = tab.  
`--compression-in` : Specify compression type from the following ['zip', 'gzip', 'bz2', 'zstd', 'tar']. Default='infer'.  
`--skip-rows` : Specify the number of first lines in the input file to skip. Default = 0.  
`--genome-build`: Specify genome build. Choices = [37, 38]. Default=37.  
`--gene-symbol-only`: (flag) Gene symbol만 mapping 하고 싶을 때, 사용하시면 됩니다.  

`--outf`: Name of output file. Default = geneannot.\<Input file name>  
`--outd` : Directory where the output will be saved. Default = Current working directory.  
`--delim-out` : Delimiter of the output file. Default = "NA", then identical delimiter as the input file. Choices = ["tab", "comma", "whitespace", "formatted"].  

---

## Output

```
Gene	Probe_Ensembl	gene_symbol	chr_gene	TSS	strand
TAS1R3	ENSG00000169962	TAS1R3	1	1266694	+
GCG	ENSG00000115263	GCG	2	162999392	-
GLP2R	ENSG00000065325	GLP2R	17	9725523	+
TCF7L2	ENSG00000148737	TCF7L2	10	114710009	+
```

Notes: Missing value들은 . 으로 되어있습니다. TSS column에서 missing value는 -9로 coding 되어있습니다.


## Example

`/example/gene_annotation/run_example_Ensembl_annotation.sh` 에 있는 예제를 참고하세요.

