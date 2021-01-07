[HOME](https://github.com/JasonYangShadow/lpmx/wiki)  |  [Biocontainer Compatibility Report](https://github.com/JasonYangShadow/lpmx/wiki/Biocontainer-Compatibility-Report)  |  [Package Installation Benchmark](https://github.com/JasonYangShadow/lpmx/wiki/Package-Installation-Benchmark) | [GPGPU Access](https://github.com/JasonYangShadow/lpmx/wiki/GPGPU) | [Containerize Canu Assembler](https://github.com/JasonYangShadow/lpmx/wiki/canu-assembler) | [Composability Feature](https://github.com/JasonYangShadow/lpmx/wiki/composability)

We installed common software/packages in the same environment(VirtualBox Instance) and compare the installation time with Docker, Singularity, uDocker, and Podman to demonstrate the performance overhead issue in LPMX.

The result shows that LPMX has performance overhead issue because of file operation related system calls reimplementation and layer searching procedure. And performance overhead becomes even worse when the layer count increases.

<iframe width="800" height="600" src="https://docs.google.com/spreadsheets/d/e/2PACX-1vRseSt8EFlGVcVECXwoRWM_mQ7FtHKEoYhLc5wMh9AXEIlBN-0TW_aetbjm41RXI_QGrLLLySzwYMhD/pubhtml?widget=true&amp;headers=false"></iframe>

