
dbGAP에서 data 다운로드 받는 법에 대해서 step-by-step으로 정리를 해보았습니다.

---

# Step 1. NCBI SRA toolkit 다운로드 하기

dbGAP에서 `*.krt` 파일을 만들고, 이걸 NCBI SRA tookit의 `prefetch`라는 명령어로 다운로드 할 수 있기 때문에, NCBI SRA tookit을 먼저 다운로드 및 설치를 하여야 합니다.

NCBI SRA toolkit에 대한 설명: https://github.com/ncbi/sra-tools/wiki

최신 버전의 tookit은 여기서 다운로드 할 수 있습니다. https://github.com/ncbi/sra-tools/wiki/02.-Installing-SRA-Toolkit

저희 서버는 CentOS 기반이니, CentOS 용으로 다운로드를 해줍니다.

```
wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-centos_linux64.tar.gz
```

# Step 2. NCBI SRA toolkit unzip 및 테스트 해보기

먼저 아래 명령어로 다운로드 받은 파일을 unzip 해줍니다.
```
tar -xvf sratoolkit.current-centos_linux64.tar.gz
```

그러면 `sratoolkit.3.0.5-centos_linux64` directory가 만들어지는데, 해당 directory내의 `bin` directory에 모든 필요한 명령어가 있습니다.

그래서 SRA tookit의 명령어를 사용하려면, `./sratoolkit.3.0.5-centos_linux64/bin/<명령어>` 으로 사용해주면 되겠습니다.

unzip을 했으면 test를 해봅니다.

```
# ./sratoolkit.3.0.5-centos_linux64/bin/fastq-dump --stdout -X 2 SRR390728

# 2023.12.19에 다운로드 받았을 때, fastq-dump는 없고 fastq-dump.3가 있어서, 이걸 사용해야 할 듯 합니다.
./sratoolkit.3.0.5-centos_linux64/bin/fastq-dump.3 --stdout -X 2 SRR390728
```



위 command를 실행하였을 때, 아래와 같이 output이 나오면 성공.
```
Read 2 spots for SRR390728
Written 2 spots for SRR390728
@SRR390728.1 1 length=72
CATTCTTCACGTAGTTCTCGAGCCTTGGTTTTCAGCGATGGAGAATGACTTTGACAAGCTGAGAGAAGNTNC
+SRR390728.1 1 length=72
;;;;;;;;;;;;;;;;;;;;;;;;;;;9;;665142;;;;;;;;;;;;;;;;;;;;;;;;;;;;;96&&&&(
@SRR390728.2 2 length=72
AAGTAGGTCTCGTCTGTGTTTTCTACGAGCTTGTGTTCCAGCTGACCCACTCCCTGGGTGGGGGGACTGGGT
+SRR390728.2 2 length=72
;;;;;;;;;;;;;;;;;4;;;;3;393.1+4&&5&&;;;;;;;;;;;;;;;;;;;;;<9;<;;;;;464262
```

# Step 3. NCBI SRA tookit configuration 세팅하기

여기가 조금 복잡하여 그림 포함하여 설명을 적어보았습니다.

## Step 3.1. Configuration 열기
아래 명령어를 이용해 configuration setting 화면을 엽니다.

```
./sratoolkit.3.0.5-centos_linux64/bin/vdb-config -i
```

그러면 아래와 같은 화면이 terminal에 나타날거에요.

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/dbgap_download/sra_config_1.png "1")

이동은 tab을 눌러서 이동할 수 있고, 그냥 마우스 클릭으로도 이동할 수 있습니다.

그리고 선택은 space bar를 눌르면 가능합니다.

## Step 3.2. MAIN 탭 세팅

MAIN 탭에 `Enable Remote Access`와 `Prefer SRA Lite files with simplified base Quality scores`를 선택해 줍니다.

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/dbgap_download/sra_config_2.png "2")

## Step 3.3. CACHE 탭 세팅

여기에서는 dbGAP 데이터를 다운로드를 받을 때 만들어지는 cache 파일을 어디에 저장할 것인지 세팅합니다.

그래서 그냥 cache가 저장될 directory를 만들고, 그 위치를 입력해주면 되겠습니다.

CACHE 탭으로 이동해서 `enable local file-caching`을 선택해줍니다.

그리고 `location of user-repository`를 선택해줍니다. 그러면 아래와 같은 창이 뜨는데..

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/dbgap_download/sra_config_3.png "3")

여기서 `Goto`를 선택해서 사전에 만들어둔 cache 저장할 directory path를 복붙해주면 됩니다.

그리고 `OK` 선택.

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/dbgap_download/sra_config_4.png "4")

그러면 아래와 같이 path가 지정된 것을 확인할 수 있습니다.

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/dbgap_download/sra_config_5.png "5")

## Step 3.4. GCP 탭 세팅

이제 GCP 탭으로 이동해서, `report cloud instance identity`를 선택해줍니다.

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/dbgap_download/sra_config_6.png "6")

마지막으로 상단에 `save` 선택 후, `exit` 누르면 세팅 끝~

# Step 4. dbGAP repository key 받기

다운로드 받을 때 사용될 repository key를 dbGAP에서 다운로드 받아줍니다.

아래 그림처럼 주황색 버튼 클릭하면 `*.ngc` 라는 파일이 다운로드 받아집니다. 이걸 서버에 옮기도록 합니다.

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/dbgap_download/sra_config_7.png "7")

# Step 5. dbGAP cart 파일 만들기

dbGAP에서 다운로드 할 파일을 선택해서 `*.krt` 라는 파일을 만들어줘야 합니다.

쉽게 생각하면 슈퍼가서 장바구니에 구매할 것들을 담는거와 같이 다운로드 받을 파일을 선택하여 `*.krt`라는 파일에 담아주는 것 입니다.

먼저 dbGAP에서 아래처럼 `Request Files`를 선택합니다.

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/dbgap_download/sra_config_8.png "8")

그리고 `dbGAP File Selector`를 선택해줍니다.

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/dbgap_download/sra_config_9.png "9")

마지막으로 맨 아래 list 되어있는 파일들 중, 다운로드 받을 것을 선택하고 `Cart file` 이라는 버튼을 클릭해줍니다. 이때, file size를 체크해두세요.

![Alt text](https://github.com/sanghyeonp/wonlab_share/raw/master/img/dbgap_download/sra_config_10.png "10")

그러면 `*.krt` 파일이 다운로드 받아질 것이고, 이것도 서버에 옮기도록 합니다.

# Step 6. 드디어 다운로드 시작

이제 다운로드를 시작할 수 있습니다.

먼저 bash script를 하나 만들고, 아래의 명령어를 script에 작성하고 돌려주면 됩니다~

예로 ngc 파일 이름이 `XX.ngc` 그리고 krt 파일 이름이 `cart1.krt` 라고 했을 때,

```
# 아래 명령어로 다운로드 시작됩니다.
./sratoolkit.3.0.5-centos_linux64/bin/prefetch --ngc XX.ngc cart1.krt
```

만약 Step 5. 에서 cart에 담은 파일들이 20Gb가 넘는다면, 아래와 같이 따로 `--max-size`를 설정해주어야합니다. (default는 20Gb 입니다.)

그래서 만약 cart에 담은게 25Gb 이면,
```
./sratoolkit.3.0.5-centos_linux64/bin/prefetch --max-size 30g --ngc XX.ngc cart1.krt
```
이런식으로 실행하면 되겠습니다.

다운로드된 파일은 current working directory에 저장이 됩니다~
