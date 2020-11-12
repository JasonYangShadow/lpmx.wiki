[HOME](https://github.com/JasonYangShadow/lpmx/wiki)  |  [Biocontainer Compatibility Report](https://github.com/JasonYangShadow/lpmx/wiki/Biocontainer-Compatibility-Report)  |  [Package Installation Benchmark](https://github.com/JasonYangShadow/lpmx/wiki/Package-Installation-Benchmark)

We installed common software/packages in the same environment(VirtualBox Instance) and compare the installation time with Docker, Singularity, uDocker, and Podman to demonstrate the performance overhead issue in LPMX.

The result shows that LPMX has performance overhead issue because of file operation related system calls reimplementation and layer searching procedure. And performance overhead becomes even worse when the layer count increases.

![data](figures/experiment_data.png)
![performance](figures/performance.png)