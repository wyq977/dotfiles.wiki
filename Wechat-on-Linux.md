*A real deal breaker for Linux users with WeChat accounts*

```
System Information
  Operating System              Pop!_OS 22.04 LTS
  Kernel                        Linux 5.18.10-76051810-generic x86_64
  Model                         LENOVO 82JU
  Motherboard                   LENOVO LNVNB161216
  BIOS                          LENOVO GKCN23WW

$ nvidia-smi 
Mon Jul 25 09:44:39 2022       
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 515.48.07    Driver Version: 515.48.07    CUDA Version: 11.7     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  NVIDIA GeForce ...  Off  | 00000000:01:00.0  On |                  N/A |
| N/A   36C    P8    15W /  N/A |    655MiB /  6144MiB |     36%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
```


## Web App

See: https://github.com/lovechoudoufu/wechat_for_linux

No video chat and what not but it has the least installs and basically just a website.


## Wine approach


Installing:

[zq1997/deepin-wine: 【deepin源移植】Debian/Ubuntu上最快的QQ/微信安装方式](https://github.com/zq1997/deepin-wine)

Bugs/Fix

1. 关于Ubuntu 微信无法显示图片的问题
    因为deepin包是32位的用的是i386[架构](https://so.csdn.net/so/search?q=%E6%9E%B6%E6%9E%84&spm=1001.2101.3001.7020)
    ```bash
    sudo apt-get install libjpeg62-dev:i386
    ```
    
    [微信图片无法打开 · Issue #183 · zq1997/deepin-wine](https://github.com/zq1997/deepin-wine/issues/183)

2. [FIXED !?] Freeze and quit

![Screenshot from 2022-07-23 16-42-40](https://user-images.githubusercontent.com/27303600/180610180-09618893-a256-43af-b876-37cb49cbb0b3.png)

It works after I followed the [cleaning/uninstallation section](https://github.com/zq1997/deepin-wine#%E5%8D%B8%E8%BD%BD%E6%B8%85%E7%90%86)...


## Docker


Installing as per Docker guide suggested, some weird bugs running the one-liner for DoChat.

```bash
# check apt list
$ cat /etc/apt/sources.list.d/nvidia-docker.list
deb https://nvidia.github.io/libnvidia-container/stable/ubuntu22.04/$(ARCH) /
#deb https://nvidia.github.io/libnvidia-container/experimental/ubuntu22.04/$(ARCH) /
deb https://nvidia.github.io/nvidia-container-runtime/stable/ubuntu22.04/$(ARCH) /
#deb https://nvidia.github.io/nvidia-container-runtime/experimental/ubuntu22.04/$(ARCH) /
deb https://nvidia.github.io/nvidia-docker/ubuntu22.04/$(ARCH) /

# changing the prior in apt.

$ cat /etc/apt/preferences.d/nvidia-docker-pin-1002 
Package: *
Pin: origin nvidia.github.io
Pin-Priority: 1002

# install necessary tools
sudo apt-get install -y libnvidia-container-tools libnvidia-container1 nvidia-container-toolkit
sudo systemctl restart docker

# test with smi
docker run --rm --gpus all nvidia/cuda:11.0-base-ubuntu20.04 nvidia-smi
```

### Bug/Fix


This warning after install [3.3.0.115 docker: Error response from daemon: could not select device driver "" with capabilities: `[[gpu]]`. · Issue #173 · huan/docker-wechat](https://github.com/huan/docker-wechat/issues/173)

* Audio call does not work, no mic input in my testing
* DPI chaning in DoChat does not work except for 125%
* `chmod` for the folder for DoChat: [mkdir: 无法创建目录 “/home/user/.wine/drive_c/users/user/Application Data/Tencent”: 权限不够 · Issue #165 · huan/docker-wechat](https://github.com/huan/docker-wechat/issues/165)
* Changing the folder in dochat.sh: `/home/user/ -> /home/$USER`




### Ref

[cgroup issue with nvidia container runtime on Debian testing · Issue #1447 · NVIDIA/nvidia-docker](https://github.com/NVIDIA/nvidia-docker/issues/1447)

[After upgrading Pop!_OS to 21.10, Tensorman can no longer access the GPU · Issue #34 · pop-os/tensorman](https://github.com/pop-os/tensorman/issues/34)

[Can not use nvidia-docker. docker: Error response from daemon: OCI runtime create failed: container_linux.go:349: ... · Issue #1225 · NVIDIA/nvidia-docker](https://github.com/NVIDIA/nvidia-docker/issues/1225)



[Error: nvidia-docker2 : Depends: nvidia-container-runtime (>= 3.4.0) · Issue #1388 · NVIDIA/nvidia-docker](https://github.com/NVIDIA/nvidia-docker/issues/1388#issuecomment-703814454)

[Migration Notice | nvidia-docker](https://nvidia.github.io/nvidia-docker/): use `ubuntu22.04` for distribution

[GPU process issue · Issue #142 · huan/docker-wechat](https://github.com/huan/docker-wechat/issues/142): Maybe disable warnings in wine.

