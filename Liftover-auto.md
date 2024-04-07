<img src="https://img.shields.io/badge/R-276DC3?for-the-badge&logo=r&logoColor=white"/>

## Updates
- 2024.04.07: LiftOver now in R

## Description
Genomic data는 reference genome build에 따라서 genomic position이 달라지게 됩니다.

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/genome_build.png "Reference genome build")  
*https://en.wikipedia.org/wiki/Reference_genome*

Build에 따라 SNP position이 달라지게 되기 때문에 분석에 사용하는 데이터의 reference genome build를 align 해주는 것은 매우 중요합니다.  
본 repository는 Liftover (Kuhn, 2013)라는 tool을 사용하여 하나의 genome build에서 다른 genome build로 SNP position을 변경하는 script입니다.  
Liftover를 사용하기 전에 따로 *bed*파일을 만들고, 또 Liftover가 끝난 후, SNP matching을 해주어야 하는데, 이러한 부분들을 자동화 해보았습니다.  

## To-do


## General use

```
Required packages
- 

```

```
Rscript /src/liftover_auto/liftover_auto.R \
    --file-in <input file> \
    --delim whitespace \
    --snp-col SNP \
    --chr-col CHR \
    --pos-col POS \
    --build-from 37 \
    --build-to 38
```

## Important notes


## Input
\<input file\>: Any file with the following three neccessary columns.

- Unique variant identifier: variant identifier (any unique name for the variant)
- Chromosome: chromosome number
- Position: variant base position

```
SNP CHR POS
chr1:4234 1 4234
chr2:4223 2 4223
chr2:5738471 2 5738471
```

## Arguments
**Compulsory**  
- `--file-in`: [character] Input file path.
- `--delim`: [character] Delimiter of the input file. Choices = tab, whitespace, comma.
- `--snp-col`: [character] Variant identifier column in the input file.
- `--chr-col`: [character] Chromosome column in the input file.
- `--pos-col`: [character] Base position column in the input file.
- `--build-from`: [integer] Genome build of the input file. Choices = 36, 37, 38.
- `--build-to`: [integer] Genome build of the output file. Choices = 37, 38.

**Optional**  
- `--out-pref`: [character] Output file prefix. Default = file name of hte input file.
- `--out-dir`: [character] Output directory. Default = current working directory.
- `--thread`: [integer] Number of threads to use.
- `--do-not-save-lifted-merged`: [flag] Specify to avoid merging and saving the lifted information to the input file. Default = FALSE.
- `--save-mapping-file`: [flag] Specify to save the mapping file. Default = FALSE.

## Output
