## 配置管理

#### named.conf管理

**配置修改**

![image-20190123204528230](/Users/guoliluo/Library/Application Support/typora-user-images/image-20190123204528230.png)

![image-20190125182010814](/Users/guoliluo/Library/Application Support/typora-user-images/image-20190125182010814.png)

* 重载: 重新读取当前主机组的named.conf配置
* 保存: 保存当前修改, 程序会自动删除配置前后的空行
* 部署: 保存成功后，open_dnsdb会通知open-dnsdb-conf-updater来获取最新配置，如果更新失败会发邮件给  etc/beta/common.conf --> mail --> alert_list 配置的人员

**查看更新结果**

可以在 配置管理 --> 主机管理里查看主机组配置和主机配置是否一致

![image-20190125182520896](/Users/guoliluo/Library/Application Support/typora-user-images/image-20190125182520896.png)



可以在 **操作日志** 菜单页面查看部署日志

![image-20190125184516809](/Users/guoliluo/Library/Application Support/typora-user-images/image-20190125184516809.png)

如果部署失败允许重试任务



**zone管理**

![image-20190123204327065](/Users/guoliluo/Library/Application Support/typora-user-images/image-20190123204327065.png)

