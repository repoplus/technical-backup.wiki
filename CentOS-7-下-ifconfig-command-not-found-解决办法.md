出现问题：

```-bash: ifconfig: command not found```

大概上网看了一下、出现这种问题可能有两种情况！

* 没有配置环境变量
* ifconfig不存在

好了、那就按照这个思路来看

## 查看ifconfig是否存在

查看 /sbin/ifconfig是否存在

1：如果ifconfig命令存在，查看环境变量设置、输入```#echo $PATH```查看。如果环境变量中没有包含ifconfig命令的路径、临时修改环境变量：在shell中输入```$export PATH = $PATH:/sbin```、然后再输入ifconfig命令即可，但是这只是临时更改了shell中的PATH，如果关闭shell，则修改消失，下次还需要重复如上操作。永久修改PATH变量使之包含/sbin路径：打开/etc/profile文件，在其中输入export PATH=$PATH:/sbin，保存并重启即可，这样一来，PATH路径永久修改成功，以后任何时候只输入ifconfig命令即可

## 如果ifconfig不存在

如果ifconfig命令不存在、执行如下命令

```
yum upgrade
yum install net-tools
```
