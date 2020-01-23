[HOME](https://github.com/JasonYangShadow/lpmx/wiki)  |  [Biocontainer Compatibility Report](https://github.com/JasonYangShadow/lpmx/wiki/Biocontainer-Compatibility-Report)  |  [Package Installation Benchmark](https://github.com/JasonYangShadow/lpmx/wiki/Package-Installation-Benchmark)

We tested containers compatibility available on [https://hub.docker.com/u/biocontainers](https://hub.docker.com/u/biocontainers) As LPMX itself is targeting at the enhancement of bioinformatics research.

We use this tool (https://github.com/JasonYangShadow/dockerhub_manage) to retrieve all images and associated tags info from DockerHub. Then test all containers manually.

Host OS Info

![image-20200123151011541](figures/os.png)

LPMX version: alpha-1.3 built in https://github.com/JasonYangShadow/lpmx/releases/tag/v1.3

| Container Name | Result | Notice |
| :------------: | :----: | :----: |
|biocontainers/samtools:v1.9-4-deb_cv1 | 🆗 |        |
|biocontainers/fastqc:v0.11.8dfsg-2-deb_cv1  | 🆗 |        |
|biocontainers/comet:v2016011_cv5  | ⭕😭 | Statically Linked |
|biocontainers/picard-tools:v2.18.25dfsg-2-deb_cv1| 🆗	|		|
|biocontainers/tabix:v1.9-11-deb_cv1| 🆗	|		|
|biocontainers/vcftools:v0.1.16-1-deb_cv1|	🆗	|	|