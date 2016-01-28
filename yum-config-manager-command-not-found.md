出现这个问题、解决分如下几个步骤、本人是不存在的情况、只是记录一个解决问题的思路

* 可以先查看本地是否存在```yum-config-manager```、查询命令如下```sudo yum search yum-config-manager```
* 不存在、安装```yum-utils```、因为```yum-config-manager```在```yum-utils```包里面
* 重新查询```sudo yum search yum-config-manager```、或者直接敲```yum-config-manager```、如果出现响应的提示、则表示成功



