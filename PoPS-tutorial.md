# 아래 링크를 따라가면 깔끔한 README로 보실 수 있습니다.

https://github.com/sanghyeonp/wonlab_share/wiki/PoPS-tutorial

아래 tutorial 내용은 서버에 PoPS tutorial 관련한 내용입니다.

Tutorial directory: `/data1/sanghyeon/tutorials/PoPs_tut/tutorial`

# Data

PGC Schizophrenia를 활용해 봄 (scz2022)

Summary statistics 위치: `/data1/sanghyeon/Projects/psych_gwasbysub/src/03_modify_EasyQC_out/CLEANED.scz2022.2.txt`

```
- GWAS summary statistics는 GRCh37 genome build로 진행하시면 됩니다..
```

# Step 0: Munge features

이거는 feature 마다 한번만 돌려서 만들어놓고, 분석 할때 만들어진 걸 계속 사용하면 됨.

만들어진 munged feature는 아래 directory에 있습니다.

`/data1/sanghyeon/tutorials/PoPs_tut/munge_feature/munged_feature/`

## Data

1. `--gene_annot_path`에 들어가는 data
    - `example/data/utils/gene_annot_jun10.txt`
    - ENSGID로 되어있는 gene 마다 정보.

```
ENSGID  NAME    CHR     START   END     TSS
ENSG00000186092 OR4F5   1       69091   70008   69091
ENSG00000235249 OR4F29  1       367640  368634  367640
ENSG00000185097 OR4F16  1       621059  622053  622053
ENSG00000187634 SAMD11  1       860260  879955  860260
ENSG00000188976 NOC2L   1       879584  894689  894689
ENSG00000187961 KLHL17  1       895967  901095  895967
```

2. `feature_dir`에 들어가는 data
    - `example/data/features_raw/`
    - Raw feature data가 있는 directory path를 지정해주어야 함.
    - Raw feature는 ENSGID로 되어있는 gene 마다, 관련 feature의 raw value가 matrix 형태로 있어야 함.

```
ENSGID  GTEx.1  GTEx.2  GTEx.3  GTEx.4  GTEx.5  GTEx.6  GTEx.7  GTEx.8  GTEx.9  GTEx.10 GTEx.11 GTEx.12 GTEx.13 GTEx.14 GTEx.15 GTEx.16 GTEx.17 GTEx.18 GTEx.19 GTEx.20 GTEx.21 GTEx.22 GTEx.23 GTEx.24  GTEx.25 GTEx.26 GTEx.27 GTEx.28 GTEx.29 GTEx.30 GTEx.31 GTEx.32 GTEx.33 GTEx.34 GTEx.35 GTEx.36 GTEx.37 GTEx.38 GTEx.39 GTEx.40 GTEx.41 GTEx.42 GTEx.43 GTEx.44 GTEx.45 GTEx.46 GTEx.47 GTEx.48  GTEx.49 GTEx.50 GTEx.51 GTEx.52 GTEx.53
ENSG00000186092 -0.36641912175749697    -0.3632604135862009     -0.3706086066768333     -0.363739941011987      -0.3629725349582623     -0.3736401583742172     -0.36421913197092454    -0.3441794287751921      -0.3466457919840332     -0.3398136268175156     -0.3473345750113183     -0.34644885339402487    -0.3484153808581012     -0.3502777693425819     -0.34477227923413717    -0.3444759274279914      -0.33821792915850524    -0.33871705929216683    -0.34496976573956384    -0.3452658737727857     -0.3612426877344491     -0.37599984675986536    -0.37467935009100173    -0.3503756349515516      -0.35718885798333       -0.3696586248391205     -0.36613256297490626    -0.3696586248391205     -0.35418054638038604    -0.3715573313664644     -0.34723622512317653    -0.35135344775372046     -0.36316446758371385    -0.3484153808581012     -0.3386172679225593     -0.3609539473263959     -0.3462518508215955     -0.36527217558164266    -0.35612299434760125    -0.3555408749011711      -0.31150292986071576    -0.3249790070527009     -0.3417028367240099     -0.3569951944269179     -0.358446275404189      -0.35931538886662123    -0.35242728358523007    -0.3625885068632042      -0.24687111093578923    -0.35076694376211504    -0.36565470198729116    -0.341007522904815      -0.3342090576912362
ENSG00000235249 -0.36641912175749697    -0.3632604135862009     -0.3706086066768333     -0.363739941011987      -0.3629725349582623     -0.3736401583742172     -0.36421913197092454    -0.3441794287751921      -0.3466457919840332     -0.3398136268175156     -0.3473345750113183     -0.34644885339402487    -0.3484153808581012     -0.3502777693425819     -0.34477227923413717    -0.3444759274279914      -0.33821792915850524    -0.33871705929216683    -0.34496976573956384    -0.3452658737727857     -0.3612426877344491     -0.37599984675986536    -0.37467935009100173    -0.3503756349515516      -0.35718885798333       -0.3696586248391205     -0.36613256297490626    -0.3696586248391205     -0.35418054638038604    -0.3715573313664644     -0.34723622512317653    -0.35135344775372046     -0.36316446758371385    -0.3484153808581012     -0.3386172679225593     -0.3609539473263959     -0.3462518508215955     -0.36527217558164266    -0.35612299434760125    -0.3555408749011711      -0.31150292986071576    -0.3249790070527009     -0.3417028367240099     -0.3569951944269179     -0.358446275404189      -0.35931538886662123    -0.35242728358523007    -0.3625885068632042      -0.24687111093578923    -0.35076694376211504    -0.36565470198729116    -0.341007522904815      -0.3342090576912362
```

---

# Step 1: Generate MAGMA scores

MAGMA를 따로 돌려서 최종적으로 `*.genes.out`과 `*.genes.raw` 파일이 필요로 함.

MAGMA를 two-step으로 돌려야 함.

## Step 1.1.: Make MAGMA `*.genes.annot` file by running `--annotate`

`*.genes.annot` 파일을 만들기 위해서는 `*.snp.loc` 파일과 `*.gene.loc` 파일이 input으로 들어가야 함.

### => `*.snp.loc` 파일 만들기. <=
Summary statistics에서 SNP list를 뽑아서 `*.snp.loc` 파일을 만들어주어야 함.

`*.snp.loc` 파일은 SNP, Chromosome, Base position 순서로 되어있어야 하며, tab-delimited 되어야하고, header는 없어야 함. 아래는 `*.snp.loc` 파일 head.
```
rs62513865      8       101592213
rs79643588      8       106973048
rs17396518      8       108690829
rs983166        8       108681675
rs28842593      8       103044620
``` 

아래 코드는 `*.snp.loc` 파일을 GWAS summary statistics에서 만드는 코드.

$3, $1, $2 가 GWAS summary statistics에서 SNP, Chromosome, Base position에 해당하는 column 순서 번호.

*Script 이름:* `02_make_snploc.sh` 
```
sumstat=/data1/sanghyeon/Projects/psych_gwasbysub/src/03_modify_EasyQC_out/CLEANED.scz2022.2.txt
outf=scz.snp.loc

# Extract SNP, Chromosome, and base position columns
awk -F '\t' '{ print $3,$1,$2 }' OFS='\t' ${sumstat} > ${outf}
```

### => `*.gene.loc` 파일 관련하여. <=

MAGMA에서 제공하는 `*.gene.loc` 파일을 활용하면 나중에 `pops.py` 돌릴 때, 에러 남.  
찾아보니, Finucane lab에서 제공하는 gene_annot 파일을 reformatting 해서 `gene.loc` 파일을 만들어서 활용하면 된다고 함.  
참고: https://github.com/FinucaneLab/pops/issues/9  

`*.gene.loc` 파일 만드는 과정은 아래 directory 참고하기.

`/data1/sanghyeon/tutorials/PoPs_tut/tutorial/generate_gene_loc`

**최종적으로 사용하는 `*.gene.loc` 파일 위치:** `/data1/sanghyeon/tutorials/PoPs_tut/tutorial/generate_gene_loc/gene_annot_jun10.gene.loc`

### => MAGMA`--annotate` 돌리기. <=

그리고 MAGMA에서 `--annotate` function을 돌리기.

*참고: `/data1/sanghyeon/wonlab_contribute/combined/examples/magma/02_gene_annot.sh`*

*Script 이름:* `03_MAGMA_gene_annot.sh` 
```
magma=/data1/sanghyeon/wonlab_contribute/combined/software/MAGMA/magma
geneloc_file=/data1/sanghyeon/tutorials/PoPs_tut/tutorial/generate_gene_loc/gene_annot_jun10.gene.loc

snploc_file=scz.snp.loc
outf=scz

${magma} --annotate \
        --snp-loc ${snploc_file} \
        --gene-loc ${geneloc_file} \
        --out ${outf}
```

이걸 돌리면 다음 Step 1.2에서 사용하게 될 `*.genes.annot` 파일이 나오게 됨.

## Step 1.2.: MAGMA gene-based analysis

Step 1.1 에서 얻은 `*.genes.annot`과 `*.pval` 파일을 input으로 gene-based analysis 돌려서 `*.genes.out`과 `*.genes.raw` 파일 만들기.

### => `*.pval` 파일 만들기. <=

아래 script를 활용해서 `*.pval` 파일 만들기.

*Script 이름:* `04_make_pval.sh` 
```
sumstat=/data1/sanghyeon/Projects/psych_gwasbysub/src/03_modify_EasyQC_out/CLEANED.scz2022.2.txt
outf=scz.pval

# Extract SNP, P-value, and sample size column
awk -F '\t' '{ print $3,$11,$12 }' OFS='\t' ${sumstat} > ${outf}

# Rename column PVAL to P
sed -i '1s/PVAL/P/' ${outf}
```

`*.pval` 파일 format은 아래와 같음. 

SNP, P, sample size 순으로 column이 있어야 하며, header가 필요하고, tab-delimited 되어야 함.

SNP과 P-value column 이름은 SNP 그리고 P 로 specify 해야함.
```
SNP     P       Neff
rs6678176       0.188   58749.13
rs78286437      0.911   58749.13
rs76909621      0.4898  58749.13
```

### => MAGMA gene-based analysis를 돌려서 `*.genes.out`과 `*.genes.raw` 파일 만들기. <=

*Script 이름:* `05_step1_MAGMA_gene_based_analysis.sh` 
```
magma=/data1/sanghyeon/wonlab_contribute/combined/software/MAGMA/magma
reference=/data1/sanghyeon/wonlab_contribute/combined/software/MAGMA/reference/g1000_eur

pval_file=scz.pval
annot_file=scz.genes.annot
n_col=Neff
outf=scz_genebased

${magma} --bfile ${reference} \
        --pval ${pval_file} ncol=${n_col} \
        --gene-annot ${annot_file} \
        --gene-model snp-wise=mean \
        --out ${outf}
```

# Step 2: Run PoPS

`--num_feature_chunks` : Step 0에서 feature munging 했을 때, 만들어지는 munged feature chunk 갯수를 지정해주어야 함. Tutorial에서는 제공해주는 munged feature (`../pops/example/data/features_munged`)가 2개여서 2라고 지정해줌. Finucane 교수님 연구실에서 제공하는 full feature munge한거는 84 chunks로 나뉘어져 있어서, 84라고 지정해주어야 함.

아래는 example feature로 PoPS 돌리는 코드.

*Script 이름:* `06_step2_run_pops_example_feature.sh` 
```
gene_annot_path=/data1/sanghyeon/tutorials/PoPs_tut/pops/example/data/utils/gene_annot_jun10.txt
munged_feature=/data1/sanghyeon/tutorials/PoPs_tut/tutorial/features_munged/pops_features

# Specify directory name where PoPS output will be saved.
dir_out=./out

n_feature_chunks=2
magma_out_prefix=scz_genebased
outf_prefix=scz

mkdir -d ${dir_out}
python3 /data1/sanghyeon/tutorials/PoPs_tut/pops/pops.py \
            --gene_annot_path ${gene_annot_path} \
            --feature_mat_prefix ${munged_feature} \
            --num_feature_chunks ${n_feature_chunks} \
            --magma_prefix ${magma_out_prefix} \
            --out_prefix "${dir_out}/${outf_prefix}" \
            --verbose
```

아래는 full feature로 PoPS 돌리는 코드.

*Script 이름:* `07_step2_run_pops_full_feature.sh` 

```
gene_annot_path=/data1/sanghyeon/tutorials/PoPs_tut/pops/example/data/utils/gene_annot_jun10.txt
munged_feature=../munge_feature/munged_feature/pops_features

# Specify directory name where PoPS output will be saved.
dir_out=./out_full_feature

n_feature_chunks=84
magma_out_prefix=scz_genebased
outf_prefix=scz_full_feature


mkdir -p ${dir_out}
python3 /data1/sanghyeon/tutorials/PoPs_tut/pops/pops.py \
            --gene_annot_path ${gene_annot_path} \
            --feature_mat_prefix ${munged_feature} \
            --num_feature_chunks ${n_feature_chunks} \
            --magma_prefix ${magma_out_prefix} \
            --out_prefix "${dir_out}/${outf_prefix}" \
            --verbose

```

# Step 3: Result interpretation

참고: https://github.com/FinucaneLab/pops/issues/4

`*.preds` 결과에 `PoPS_Score` column을 보면 됨.

GWAS summary statistics에서 lead SNP을 구하고, lead SNP에서 500 kb 내에 있는 gene list를 뽑기.

해당 gene들에 대한 PoP score를 `*.preds`에서 확인.

가장 PoP score가 높은 gene select.

그러면 GWAS locus 마다 gene 하나 prioritize 할 수 있음.

하지만 `*.preds` 파일 자체가 lead SNP 영역마다 gene 하나에 대한 정보를 바로 알려주지는 않음.

Lead SNP에 대한 정보가 있는 파일이 있다면, 해당 파일과 `*.preds` 파일을 이용해서 mapping을 해주어야 함.

Mapping 할 수 있는 script는 아래 path에 만들어 놓음.

Mapping script: `/data1/sanghyeon/wonlab_contribute/combined/src/parse_pops_out/parse_pops_result.py`

Input 파일로는 PoPS 결과가 들어있는 directory path와 lead SNP 정보가 있는 파일 path를 specify 해야함.

Lead SNP 정보가 들어있는 파일은 필수로 SNP, Chromosome, 그리고 Position에 대한 정보가 있어야 함.

아래는 example feature로 PoPS 결과를 lead SNP에 mapping 한 것.

*Script 이름:* `09_parse_pops_result_example_feature.sh` 
```
src=/data1/sanghyeon/wonlab_contribute/combined/src/parse_pops_out/parse_pops_result.py

dir_pops_result=./out_example_feature

file_leadsnp=./leadSNPs_scz.txt
delim=tab
snp_col=rsID
chr_col=chr
pos_col=pos
window=500000

outf=scz

python3 ${src} --dir-pops-out ${dir_pops_result} \
                --file-leadsnp ${file_leadsnp} \
                --delim-in ${delim} \
                --snp-col ${snp_col} \
                --chr-col ${chr_col} \
                --pos-col ${pos_col} \
                --window ${window} \
                --out-prefix ${outf}
```

아래는 full feature PoPS 결과를 lead SNP에 mapping 한 것.

*Script 이름:* `10_parse_pops_result_full_feature.sh` 
```
src=/data1/sanghyeon/wonlab_contribute/combined/src/parse_pops_out/parse_pops_result.py

dir_pops_result=./out_full_feature

file_leadsnp=./leadSNPs_scz.txt
delim=tab
snp_col=rsID
chr_col=chr
pos_col=pos
window=500000

outf=scz

python3 ${src} --dir-pops-out ${dir_pops_result} \
                --file-leadsnp ${file_leadsnp} \
                --delim-in ${delim} \
                --snp-col ${snp_col} \
                --chr-col ${chr_col} \
                --pos-col ${pos_col} \
                --window ${window} \
                --out-prefix ${outf}
```

이렇게 parsing을 하면 아래처럼 결과가 정리되어 나옴.

```
rsID,chr,pos,overlap_gene_N,overlap_gene_name,overlap_gene_ENSGID,PoPS_score,Max_PoPS_score,Prioritized,Prioritized_gene_name,Prioritized_gene_ENSGID
rs2126180,1,61105668,1,NFIA,ENSG00000162599,0.6266253586853934,0.6266253586853934,True,NFIA,ENSG00000162599
rs10737496,1,163745389,2,RGS5;NUF2,ENSG00000143248;ENSG00000143228,-0.0352080312670188;-0.013449271026242,-0.013449271026242,False,.,.
rs4619651,2,97416153,16,TMEM127;CIAO1;SNRNP200;ITPRIPL1;NCAPH;ARID5A;KANSL3;LMAN2L;CNNM4;CNNM3;ANKRD23;ANKRD39;SEMA4C;FAM178B;FAHD2B;ANKRD36,ENSG00000135956;ENSG00000144021;ENSG00000144028;ENSG00000198885;ENSG00000121152;ENSG00000196843;ENSG00000114982;ENSG00000114988;ENSG00000158158;ENSG00000168763;ENSG00000163126;ENSG00000213337;ENSG00000168758;ENSG00000168754;ENSG00000144199;ENSG00000135976,0.2746566940045407;0.317903780272183;0.4716109178630367;0.2486458036421608;-0.0021195411021039;0.2943847416655192;0.2757607305228139;-0.1754734079949418;0.2410519267506482;0.1926265628302041;0.0325119519550336;0.1287117726877427;0.304335729217488;0.3499325379415365;-0.0614140622724704;0.1763086671463954,0.4716109178630367,True,SNRNP200,ENSG00000144028
```
