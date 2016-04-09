##### 由于新公司用的oracle、创建oracle新的实例的时候报了一个错误、EnterpriseManager配置失败、导致创建数据库失败如下图

![错误图片展示](http://7xss6i.com1.z0.glb.clouddn.com/20160409134019.png)

##### 解决方法

打开oracle的NetManager修改监听程序的主机名称、原来是127.0.0.1、改成本地机器的主机名称、

![错误图片展示](http://7xss6i.com1.z0.glb.clouddn.com/20160409144420.png)

修改后、重新该步骤、即可成功

![错误图片展示](http://7xss6i.com1.z0.glb.clouddn.com/20160409142828.png)

具体原理还不是很清楚、为什么127.0.0.1不行