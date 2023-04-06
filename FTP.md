



---

# Get file list existing in the remote directory

HOST  
USERNAME (보통 annoymous)  
REMOTE_DIR  

```
$ ftp HOST

Name (share.sph.umich.edu:sanghyeon): USERNAME

ftp> cd REMOTE_DIR

ftp> dir * filelist.txt
output to local-file: filelist.txt?

# 위 prompt 나오면, y
```

---
# Download from ftp with wget

Example host file location: ftp://share.sph.umich.edu/UKBB_SAIGE_HRC/PheCode_250.2_SAIGE_MACge20.txt.vcf.gz  

```
wget <HOST FILE LOCATION> -P <LOCAL DIRECTORY TO DOWNLOAD>
```