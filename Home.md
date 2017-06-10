### LKL 使用前置需求
1. LKL 要求 ldd 的版本至少在 2.14 ，目前我测试下来，如果不想折腾建议直接安装 CentOS7 ， Debian8 和 Ubuntu16;
2. 安装包只使用 64bit 的系统;
3. 默认的端口转发只转发了 9000-9999 的端口，如果你不想费心修改，请把 ssr 等应用的端口设在这个范围;
4. 只适用 openvz .

### 安装 LKL 一键包命令
```
wget --no-check-certificate https://github.com/91yun/uml/raw/master/lkl/install.sh && bash install.sh
```

### 如何判断是否安装成功
```
ping 10.0.0.2
```
如果 10.0.0.2 能 ping 通说明成功， ping 不通说明失败

### 如果修改转发端口
1. 修改 `/root/lkl/run.sh` ，查找 `9000:9999` ，改成你想要的端口段
2. 修改 `/root/lkl/haproxy.cfg` 查找 `9000-9999` ，改成你想要的端口段
3. 重启 vps