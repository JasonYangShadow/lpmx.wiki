[HOME](https://github.com/JasonYangShadow/lpmx/wiki)  |  [Biocontainer Compatibility Report](https://github.com/JasonYangShadow/lpmx/wiki/Biocontainer-Compatibility-Report)  |  [Package Installation Benchmark](https://github.com/JasonYangShadow/lpmx/wiki/Package-Installation-Benchmark) | [GPGPU Access](https://github.com/JasonYangShadow/lpmx/wiki/GPGPU) | [Containerize Canu Assembler](https://github.com/JasonYangShadow/lpmx/wiki/canu-assembler) | [Composability Feature](https://github.com/JasonYangShadow/lpmx/wiki/composability) | [Developer Notice](https://github.com/JasonYangShadow/lpmx/wiki/developer-notice) | [Incompatible Images](https://github.com/JasonYangShadow/lpmx/wiki/incompatible-images)

# Composability Feature

Composability feature is a unique feature provided by the LPMX tool that allows a process running inside containers to call other processes in the host or even in other containers. Based on this feature, LPMX can also provides dynamic process injection feature that dynamically injects processes into current container so that dependencies are fully decoupled from the current runtime. 

The following video shows a demo on this feature, the environment used in the demo is vagrant VirtualBox file available here: https://app.vagrantup.com/jasonyangshadow/boxes/composability

The video:

[![](http://img.youtube.com/vi/kf94-rmOFYA/0.jpg)](http://www.youtube.com/watch?v=kf94-rmOFYA "Composability Feature")