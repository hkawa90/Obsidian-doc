[Radeon™ Software for Linux® 23.40.2 Release Notes](https://www.amd.com/en/resources/support-articles/release-notes/RN-AMDGPU-UNIFIED-LINUX-23-40-2.html)から
DLして[Radeon™ Software for Linux® Installation — amdgpu graphics and compute stack unknown-build documentation](https://amdgpu-install.readthedocs.io/en/latest/)に従ってインストール
```
sudo apt-get install ./amdgpu-install-VERSION.deb
sudo apt-get update

amdgpu-install -y --accept-eula --usecase=workstation
```

次のエラーがあって断念
```
Unsupported OS: /etc/os-release ID 'neon'
```

[Guide | Install AMD OpenCL on: Pop!OS & some Ubuntu Derivates | Linux, amdgpu, amdgpu-pro, rocm, rocr - Archive / Cycles Development - Developer Forum](https://devtalk.blender.org/t/guide-install-amd-opencl-on-pop-os-some-ubuntu-derivates-linux-amdgpu-amdgpu-pro-rocm-rocr/13458)

```
vi /usr/bin/amdgpu-install
```