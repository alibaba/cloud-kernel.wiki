<a name="uVVJk"></a>
### 开启cgroup writeback v1支持

Aliyun Linux Kernel在alk-release-12版本（内核版本4.19.36-12.al7.x86_64）开始支持cgroup writeback v1。即用户在使用cgroup v1接口时，也可以对buffer IO进行限速。

该功能默认关闭，用户需显式在cmdline里添加**cgwb_v1**字段方可开启。
```bash
sudo grubby --update-kernel="/boot/vmlinuz-4.19.36-12.al7.x86_64" --args="cgwb_v1"
sudo reboot
```

系统启动之后，读取/proc/cmdline，确保cmdline中带有cgwb_v1。

<a name="m9ZTz"></a>
### 限制约束
cgroup writeback需要内存子系统和IO子系统协作来完成了buffer IO的限速，但是cgroup v1接口各个控制子系统没有默认协同工作，因此需要通过一定的规则把memory子系统和blkio子系统链接起来，原则就是通过memory cgroup可以找到唯一对应的block cgroup。

- 同属于一个内存cgroup里的进程，不能属于不同的block cgroup，否则记账到根组；例如，当一个进程只attach到某个特定的blkcg时，则root memcg将对应root blkcg（除该进程以外的进程）和该blkcg（该进程），此时无法限流。

以下图为例：<br />1）css_set1中的进程都被attach到memcg_1和blkcg_1，这些进程生成的脏页对应的回刷IO会被记账到blkcg_1；<br />2）css_set2/css_set3/css_set4里的进程都分别被attach到memcg_2/ memcg_3/memcg_4和blkcg_2，这些进程生成的脏页对应的回刷IO被记账到blkcg_2；<br />3）如果在此基础上，又来一组进程css_set5，他们被attach到memcg_4和blkcg_1上，这时memcg_4中的进程找不到唯一的block cgroup，后续css_set4和css_set5里进程生成的脏页对应的回刷IO会被记账到根组。 <br />[![](https://github.com/alibaba-os-team/cloud-kernel-doc/raw/master/1558077653410-d2deb764-cb0b-4530-b955-fb528c446e70.png)](https://github.com/alibaba-os-team/cloud-kernel-doc/raw/master/1558077653410-d2deb764-cb0b-4530-b955-fb528c446e70.png)

- 以上规则同样适用于进程cgroup迁移过程中。若用户是docker使用场景，且需要在容器内对buffer IO进程限速，需要确保docker-containerd进程的memory cgroup和blkio cgroup运行在根组，否则迁移过程将导致memcg到blkcg的映射关系不唯一。
```bash
# ps aux | grep docker-containerd | grep -v grep | awk '{print $2}'
7155
# cat /proc/7155/cgroup
11:cpuset:/
10:hugetlb:/
9:pids:/
8:perf_event:/
7:net_cls,net_prio:/
6:devices:/system.slice/docker.service
5:cpu,cpuacct:/
4:memory:/
3:freezer:/
2:blkio:/
1:name=systemd:/system.slice/docker.service
```