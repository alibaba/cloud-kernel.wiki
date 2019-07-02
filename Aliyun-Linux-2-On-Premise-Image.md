我们提供 Alibaba Cloud Linux 2 本地虚拟机镜像以供开发和测试用途。如需使用该虚拟机镜像，需要下列三个步骤：

- 1. 下载镜像
- 2. 准备 seed.img
- 3. 启动虚拟机

## Step 1: Download the Alibaba Cloud Linux 2 VM Image

Currently the image is available for QEMU/KVM virtualization platform only, the image format is `qcow2`, and `virtio` drivers are used in guest operating system.

| File | SHA256SUM |
|------|-----------|
| [seed.img](https://alinux2.oss-cn-hangzhou.aliyuncs.com/seed.img) | 7fd5c245c2daef9454b98b251215f5f667d415d5759389f12d0de77d15225586 |
| [aliyun_2_1903_64_20G_alibase_20190619.onprem.qcow2](https://alinux2.oss-cn-hangzhou.aliyuncs.com/aliyun_2_1903_64_20G_alibase_20190619.onprem.qcow2) | 1e0d7620fc34f928666ce945f2da9583b126a40638b20b79c7c17142aefcb638 |



# 1. 下载镜像

当前我们只支持 QEMU/KVM 虚拟化技术的 KVM 镜像，镜像格式为 `qcow2` 格式，虚拟机系统使用的驱动为 `virtio` 驱动。

| File | SHA256SUM |
|------|-----------|
| [seed.img](https://alinux2.oss-cn-hangzhou.aliyuncs.com/seed.img) | 7fd5c245c2daef9454b98b251215f5f667d415d5759389f12d0de77d15225586 |
| [aliyun_2_1903_64_20G_alibase_20190619.onprem.qcow2](https://alinux2.oss-cn-hangzhou.aliyuncs.com/aliyun_2_1903_64_20G_alibase_20190619.onprem.qcow2) | 1e0d7620fc34f928666ce945f2da9583b126a40638b20b79c7c17142aefcb638 |

# 2. 准备 seed.img

下载的镜像不支持直接登录，需要配置账号、网络、YUM 源等，我们使用 [cloud-init](https://cloudinit.readthedocs.io/en/latest/) 以初始化相关设置。下文将介绍如何使用 cloud-init 进行设置，建议提前阅读社区 cloud-init 文档以积累相关知识背景。

我们使用 NoCloud 数据源(Data Source)，该数据源允许我们在本地建立相关配置文件，并以虚拟磁盘的形式挂载到虚拟机中进行设置。

首先，需要在本地准备两个文件， `meta-data` 和 `user-data` :

meta-data 的内容为：

```yaml
#cloud-config
#vim:syntax=yaml

local-hostname: alinux-host
# FIXME: doesn't work for systemd-networkd
#network-interfaces: |
#  iface eth0 inet static
#  address 192.168.122.68
#  network 192.168.122.0
#  netmask 255.255.255.0
#  broadcast 192.168.122.255
#  gateway 192.168.122.1
```

user-data 的内容为：

```yaml
#cloud-config
#vim:syntax=yaml

# 添加一个名为 alinux 的账号，并且可以执行 sudo 命令
users:
  - default
  - name: alinux
    sudo: ['ALL=(ALL)   ALL']
    plain_text_passwd: aliyun
    lock_passwd: false

# 添加 Aliyun Linux 2 的 YUM 源
yum_repos:
    base:
        baseurl: https://mirrors.aliyun.com/alinux/$releasever/os/$basearch/
        enabled: true
        gpgcheck: true
        gpgkey: https://mirrors.aliyun.com/alinux/RPM-GPG-KEY-ALIYUN
        name: Aliyun Linux - $releasever - Base - mirrors.aliyun.com
    updates:
        baseurl: https://mirrors.aliyun.com/alinux/$releasever/updates/$basearch/
        enabled: true
        gpgcheck: true
        gpgkey: https://mirrors.aliyun.com/alinux/RPM-GPG-KEY-ALIYUN
        name: Aliyun Linux - $releasever - Updates - mirrors.aliyun.com
    extras:
        baseurl: https://mirrors.aliyun.com/alinux/$releasever/extras/$basearch/
        enabled: true
        gpgcheck: true
        gpgkey: https://mirrors.aliyun.com/alinux/RPM-GPG-KEY-ALIYUN
        name: Aliyun Linux - $releasever - Extras - mirrors.aliyun.com
    plus:
        baseurl: https://mirrors.aliyun.com/alinux/$releasever/plus/$basearch/
        enabled: true
        gpgcheck: true
        gpgkey: https://mirrors.aliyun.com/alinux/RPM-GPG-KEY-ALIYUN
        name: Aliyun Linux - $releasever - Plus - mirrors.aliyun.com

# FIXME: This is a workaround for network settings since the steps in
#        meta-data fail to work. Blame cloud-init or systemd-networkd :)
write_files:
  - path: /etc/systemd/network/20-eth0.network
    permissions: 0644
    owner: root
    content: |
      [Match]
      Name=eth0

      [Network]
      Address=192.168.122.68/24
      Gateway=192.168.122.1

# FIXME: this is also a workaround for network settings.
runcmd:
  - ifdown eth0
  - systemctl restart systemd-networkd
```

两个文件的内容可以根据需要自行调整。

接下来，我们使用 `cloud-utils` 包提供的 `cloud-localds` 工具，制作一个本地镜像(seed.img)。

先安装 `cloud-utils` 软件包：

```bash
yum install -y cloud-utils
```

然后在 `meta-data` `user-data` 文件所处同一层目录下，执行下列命令：

```bash
cloud-localds seed.img user-data meta-data
```

这样就生成了一个 seed 镜像。注意该镜像只包含 cloud-init 启动所需的配置文件，不包含任何虚拟机系统文件本身。

您也可以直接下载我们预先提供的 seed 镜像文件，点击[此处](https://alinux2.oss-cn-hangzhou.aliyuncs.com/seed.img)下载。注意，该镜像文件固化了主机名、用户和网络地址，可能不适用于所有场景，请确保您对 seed 镜像有足够的了解。

# 3. 启动虚拟机

我们假设您已经在自己的宿主机系统上创建了一个 KVM 虚拟机，并指定系统镜像为第一步下载的 qcow2 镜像。鉴于宿主机系统的多样性，本文暂不赘述 KVM 虚拟机创建过程。下文将介绍如何将生成的 seed 镜像添加到原有的虚拟机配置中，并启动虚拟机。

如果您使用图形界面创建或启动 KVM 虚拟机，建议您添加一个虚拟磁盘文件，将 seed 镜像包含到虚拟机配置中，并启动虚拟机；

如果您使用命令行，且使用 Libvirt XML 配置，您需要在 XML 中添加下列配置：

```xml
        <disk type='file' device='disk'>
            <driver name='qemu' type='raw'/>
            <source file='/path/to/your/seed.img'/> <!-- 填写 seed 镜像的绝对路径 -->
            <target dev='vdb' bus='virtio'/>
        </disk>
```

如果您直接通过 qemu-kvm 命令行启动，您需要追加下列选项：

```bash
-drive file=/path/to/your/seed.img,if=none,id=drive-virtio-disk1,format=raw,cache=none,aio=native \
-device virtio-blk-pci,scsi=off,x-data-plane=on,config-wce=off,bus=pci.0,addr=0x6,drive=drive-virtio-disk1,id=virtio-disk1
```

之后，通过常规步骤启动虚拟机即可。


