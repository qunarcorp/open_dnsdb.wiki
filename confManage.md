## 配置管理

### 主机管理

**功能** 分组管理bind服务器

#### 新增主机组

![image-20190129105846351](./img/conf-host1.png)

**说明**

* 主机组名称必须以 **Master** 或者 **Slave** 结尾，只有 Master组需要和dnsdb进行zone同步
* 所有主机的主机名和ip都必须唯一
* 只有配置到主机管理中的bind服务器才能进行zone和配置更新

#### 主机组配置

同一主机组的named.conf配置相同, [通过命令行导入](./startUpdater#namedconf导入)

导入后**刷新页面**，可以看的编辑配置按钮可用。

**reload管理** Reload关闭后修改dns记录及配置将不会生效。这个功能主要用于新功能上线之后的测试。

![image-20190129111620677](/Users/guoliluo/qunar/open/open_dnsdb.wiki/img/conf-host2.png)

**编辑配置**

配置保存成功，open-dnsdb会通知bind服务器上的open-dnsdb-zone-updater来拉取最新配置。如果配置更新成功, 主机的配置md5值会和主机组的相同。

![image-20190129120636543](./img/conf-named2.png)

还可以通过查看 **操作日志** 来看配置同步的具体信息：

![image-20190129112435396](./img/conf-named.png)

可能的结果:

 * **进行中** 同步过程没有完成
 * **重试** 部分或全部主机配置同步失败，可以进行重试
 * **成功** 同步成功，主机的md5和主机组相同

### zone管理

将已有的zone导入open-dnsdb管理: [命令行导入](./startUpdater#导入要管理的zone) 

**新建zone**

![image-20190129112435396](./img/conf-zone2.png)

1. 默认添加zone头文件，模版: etc/template/zone_header, ```$ORIGIN zone_name.``` 中 ```zone_name```会被真正的zone名替换
2. zone的类型: 支持 普通 反解
3. zone添加到的主机组, 一般是一对Master和Slave
4. 点击主机组名称，编辑对应zone配置
5. 检查配置(open-dnsdb主机上需要有named-checkconf命令)，语法检查没有问题可以保存zone
6. 添加成功后可以在 **配置管理 --> header编辑** 中看到新加的zone。默认不显示反解zone。

**反解zone**

如果新加一个网段```192.168.10.0/24```到open-dnsdb，网段将用到之后的域名解析中，需要新加该网段的反解zone:

* zone名 ```10.168.192.IN-ADDR.ARPA```
* zone文件 ```192.168.10.zone```

如果要自动根据普通zone生成反解zone的话，请按照上面的要求定义反解zone。