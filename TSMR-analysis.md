


# TSMR - single exposure and single outcome pair

**Script 위치**: `/data1/sanghyeon/wonlab_contribute/combined/src/tsmr/run_tsmr_single_pair.R`

**Script 사용 예제 위치**: `/data1/sanghyeon/wonlab_contribute/combined/src/tsmr/example_run_tsmr_single_pair_GW/`


Exposure 하나와 outcome 하나 간의 two-sample MR 분석할 수 있는 script 입니다.

Exposure 불러오기 -> Clumping -> Outcome 불러오기 -> Harmonization -> TSMR -> Steiger test -> Pleiotropy test -> Hetereogeneity test 순으로 진행됩니다.

결과는 exposure trait과 cohort 이름의 directory에 저장이 됩니다.

저장되는 결과들은 아래와 같습니다.
- harmonized.*.csv : Harmonized IV table
- heterogeneity_test.*.csv : Heterogeneity test 결과
- mr_egger_intercept_test.*.csv : Pleiotropy test 결과
- steiger_test.*.csv : Steiger test 결과
- tsmr.*.csv : TSMR 결과

**예제: HbA1c -> BMI에 대한 TSMR.**

*자세한 예제 script와 해당 script의 결과는 `Script 사용 예제 위치`를 참고해주세요.*

기본적으로는 exposure와 outcome에 대한 GWAS summary statistics 정보들을 입력하여야 합니다.

`delimiter` 정보는 아래와 같이,
- tab-delimited는 `tab`
- whitespace-delimited는 `whitespace`
- comma-delimited는 `comma`

로 specify 해주시면 됩니다.

그리고 clumping option을 명시해주어야 하며, `F_thres` 는 F-statistics를 계산하여 추가로 IV filtering 하는 옵션입니다.

(F-statistics로 IV를 filter 하고 싶지 않다면, 0으로 지정해주세요.)

```
#!/bin/bash

# Exposure: HbA1c
exp_gwas=/data1/sanghyeon/Projects/SGLT2_CMC/gwas/ukb/annovar/Glycated_haemoglobin_HbA1c/annovarmapped.Glycated_haemoglobin_HbA1c.imp.gz
exp_delim=tab
exp_name=HbA1c
exp_cohort="UKB Sinnott"
exp_type=quantitative
exp_snp=rsID_annov
exp_chr="#CHROM"
exp_pos=POS
exp_ea=ALT
exp_oa=REF
exp_eaf=MAF
exp_beta=Effect
exp_se=StdErr
exp_p="P-value"
exp_ncase=0
exp_ncontrol=0
exp_n=363228

# Outcome: BMI
op_gwas=/data1/sanghyeon/Projects/SGLT2_CMC/gwas/GIANT/Bmi.giant-ukbb.meta-analysis.combined.23May2018.HapMap2_only.txt
op_delim=whitespace
op_name=BMI
op_cohort="GIANT Pulit"
op_type=quantitative
op_snp=rsID
op_chr=CHR
op_pos=POS
op_ea=Tested_Allele
op_oa=Other_Allele
op_eaf=Freq_Tested_Allele
op_beta=BETA
op_se=SE
op_p=P
op_ncase=0
op_ncontrol=0
op_n=806834

### Clumping options
clump_r2=0.1
clump_window=500
clump_p=5e-8

F_thres=10

##############################################################
script=/data1/sanghyeon/wonlab_contribute/combined/src/tsmr/run_tsmr_single_pair.R

Rscript ${script} --exp-gwas ${exp_gwas} \
                --exp-delim ${exp_delim} \
                --exp-name ${exp_name} \
                --exp-cohort "${exp_cohort}" \
                --exp-type ${exp_type} \
                --exp-snp ${exp_snp} \
                --exp-chr ${exp_chr} \
                --exp-pos ${exp_pos} \
                --exp-ea ${exp_ea} \
                --exp-oa ${exp_oa} \
                --exp-eaf ${exp_eaf} \
                --exp-beta ${exp_beta} \
                --exp-se ${exp_se} \
                --exp-p ${exp_p} \
                --exp-ncase ${op_ncase} \
                --exp-ncontrol ${op_ncontrol} \
                --exp-n ${exp_n} \
                --op-gwas ${op_gwas} \
                --op-delim ${op_delim} \
                --op-name ${op_name} \
                --op-cohort "${op_cohort}" \
                --op-type ${op_type} \
                --op-snp ${op_snp} \
                --op-chr ${op_chr} \
                --op-pos ${op_pos} \
                --op-ea ${op_ea} \
                --op-oa ${op_oa} \
                --op-eaf ${op_eaf} \
                --op-beta ${op_beta} \
                --op-se ${op_se} \
                --op-p ${op_p} \
                --op-ncase ${op_ncase} \
                --op-ncontrol ${op_ncontrol} \
                --op-n ${op_n} \
                --clump-r2 ${clump_r2} \
                --clump-window ${clump_window} \
                --clump-p ${clump_p} \
                --F-thres ${F_thres}

```



# TSMR - multiple exposure-outcome pair (parallelized)

**Script 위치**: `/data1/sanghyeon/wonlab_contribute/combined/src/tsmr/run_tsmr_multiple_pairs.R`

**Script 사용 예제 위치**: `/data1/sanghyeon/wonlab_contribute/combined/src/tsmr/example_run_tsmr_multiple_pairs_GW/`

여러 exposure 및 outcome pair에 대해서 TSMR을 돌릴 수 있는 script 입니다.

`--n-core` 를 이용하여 multi-threading이 가능합니다.

`TSMR - single exposure and single outcome pair`와 동일하지만, exposure와 outcome GWAS summary statistics에 대한 정보를 따로 파일에 list 하여 입력하는게 다른점 입니다.

그리고 모든 pair에 대한 결과를 모아서 따로 아래 결과 파일 이름으로 저장해줍니다.
- harmonized.combined.csv
- tsmr.combined.csv
- heterogeneity.combined.csv
- steiger_test.combined.csv
- mr_egger_intercept_test.combined.csv

**예제: HbA1c -> BMI 와 HbA1c -> CAD에 대한 TSMR 모두 보고 싶을 때**

아래와 같이 exposure_list 파일을 만들어 줍니다.

```
trait	cohort	type	gwas	delim	snp_col	chr_col	pos_col	ea_col	oa_col	eaf_col	beta_col	se_col	p_col	ncase	ncontrol	ntotal
HbA1c	UKB Sinnott	quantitative	/data1/sanghyeon/Projects/SGLT2_CMC/gwas/ukb/annovar/Glycated_haemoglobin_HbA1c/annovarmapped.Glycated_haemoglobin_HbA1c.imp.gz	tab	rsID_annov	#CHROM	POS	ALT	REF	MAF	Effect	StdErr	P-value	0	0	363228
```

아래와 같이 outcome_list 파일을 만들어 줍니다.

```
trait	cohort	type	gwas	delim	snp_col	chr_col	pos_col	ea_col	oa_col	eaf_col	beta_col	se_col	p_col	ncase	ncontrol	ntotal
BMI	UKB+GIANT Pulit	quantitative	/data1/sanghyeon/Projects/SGLT2_CMC/gwas/GIANT/Bmi.giant-ukbb.meta-analysis.combined.23May2018.HapMap2_only.txt	whitespace	rsID	CHR	POS	Tested_Allele	Other_Allele	Freq_Tested_Allele	BETA	SE	P	0	0	806834
CAD	CARDIoGRAMplusC4D 	binary	/data2/SummStats/CARDioGRAM_CAD/cad.add.160614.website.txt	tab	markername	chr	bp_hg19	effect_allele	noneffect_allele	effect_allele_freq	beta	se_dgc	p_dgc	60801	123504	184305
```


TSMR 돌릴 script를 아래와 같이 작성합니다.

```
#!/bin/bash

exposure_list_file=exposure_list.tsv
exposure_list_delim=tab

outcome_list_file=outcome_list.tsv
outcome_list_delim=tab

n_cores=2

clump_r2=0.1
clump_window=500
clump_p=5e-8

F_thres=10

##############################################################
script=/data1/sanghyeon/wonlab_contribute/combined/src/tsmr/run_tsmr_multiple_pairs.R

Rscript ${script} --exposure-list-file ${exposure_list_file} \
                --exposure-list-delim ${exposure_list_delim} \
                --outcome-list-file ${outcome_list_file} \
                --outcome-list-delim ${outcome_list_delim} \
                --n-cores ${n_cores} \
                --clump-r2 ${clump_r2} \
                --clump-window ${clump_window} \
                --clump-p ${clump_p} \
                --F-thres ${F_thres}

```