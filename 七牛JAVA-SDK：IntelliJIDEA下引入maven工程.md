本文目标
- 介绍如何在IntelliJIDEA中引入maven工程，将七牛JAVA-SDK导入进来
- 测试一个上传demo示例

操作步骤
- 打开IntelliJIDEA（本示例使用版本：IntelliJIDEA2019.3.3ComunityEdition），点击Create New Project
![image](https://user-images.githubusercontent.com/10209135/88133334-5ecb1080-cc14-11ea-890a-61d12c3e933d.png)
- 选择Maven，选择JDK版本（推荐1.8），点击Next
![image](https://user-images.githubusercontent.com/10209135/88133408-920d9f80-cc14-11ea-83f3-383b6e0e585d.png)
- 输入一个项目名，点击Finish
![image](https://user-images.githubusercontent.com/10209135/88147245-88456580-cc2f-11ea-962f-08a05323beb5.png)
- 会来到IntelliJIDEA的界面，自动会打开pom.xml（若无，可手动打开）文件
![image](https://user-images.githubusercontent.com/10209135/88147388-b32fb980-cc2f-11ea-8fe1-4d6f54f635ae.png)
- 到https://github.com/qiniu/java-sdk 将maven依赖导入pom.xml
![image](https://user-images.githubusercontent.com/10209135/88147557-f68a2800-cc2f-11ea-8a40-ba8fbcadeee5.png)
- 点击Import Changes或者Enable Auto-Import来完成maven导入
![image](https://user-images.githubusercontent.com/10209135/88147798-48cb4900-cc30-11ea-82fa-c456dc33ce43.png)
- 完整pom.xml如下
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.example</groupId>
    <artifactId>java-sdk-demo01</artifactId>
    <version>1.0-SNAPSHOT</version>

    <dependencies>
        <dependency>
            <groupId>com.qiniu</groupId>
            <artifactId>qiniu-java-sdk</artifactId>
            <version>[7.2.0, 7.2.99]</version>
        </dependency>
    </dependencies>

</project>
```
- maven导入完成后，打开一下Project中External Libraries文件夹，可以看到4个.jar已经导入，就是成功了<br>
注意：如果您只成功导入了3个，请参考文章最后
![image](https://user-images.githubusercontent.com/10209135/88171480-f733b600-cc51-11ea-8607-6875b40c9471.png)
- 现在使用一个demo测试下上传效果，demo链接：https://github.com/qiniu/java-sdk/blob/master/examples/upload.java<br>
在src/main/java目录下创建一份文件UploadDemo.java，并将上面链接代码复制粘贴进文件中<br>
同时修改ACCESS_KEY、SECRET_KEY、bucketname、key、FilePath等参数<br>
其中ACCESS_KEY、SECRET_KEY可以从https://portal.qiniu.com/user/key 获取<br>
bucketname是空间名，若无需要创建<br>
key是上传后的文件名<br>
FilePath是本地文件路径<br>
![image](https://user-images.githubusercontent.com/10209135/88155722-08bd9380-cc3b-11ea-8ec5-9c19fe47215c.png)
- 在 public static void main 函数处，右击，点击Run 'UploadDemo.main()'，可以得到如下结果，表示上传成功
![image](https://user-images.githubusercontent.com/10209135/88171153-6f4dac00-cc51-11ea-8da0-060e9f4e8933.png)
- 如果您遇到了如下的报错
```
Exception in thread "main" java.lang.NoClassDefFoundError: okio/BufferedSource
	at okhttp3.internal.Util.<clinit>(Util.java:69)
	at okhttp3.internal.connection.RealConnectionPool.<clinit>(RealConnectionPool.java:48)
	at okhttp3.ConnectionPool.<init>(ConnectionPool.java:40)
	at com.qiniu.http.Client.<init>(Client.java:66)
	at com.qiniu.http.Client.<init>(Client.java:33)
	at com.qiniu.common.AutoZone.<init>(AutoZone.java:38)
	at com.qiniu.common.AutoZone.<init>(AutoZone.java:33)
	at com.qiniu.common.AutoZone.<clinit>(AutoZone.java:15)
	at com.qiniu.common.Zone$Builder.autoZone(Zone.java:397)
	at com.qiniu.common.Zone.autoZone(Zone.java:187)
	at UploadDemo.<init>(UploadDemo.java:36)
	at UploadDemo.main(UploadDemo.java:43)
Caused by: java.lang.ClassNotFoundException: okio.BufferedSource
	at java.net.URLClassLoader.findClass(URLClassLoader.java:381)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:424)
	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:349)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:357)
	... 12 more
```
可以检查一下Project中External Libraries文件夹下，是否缺少了okio的jar包<br>
如果是，将下面这段加入到pom.xml中，Import Changes下，再尝试<br>
```
        <dependency>
            <groupId>com.squareup.okio</groupId>
            <artifactId>okio</artifactId>
            <version>1.14.0</version>
        </dependency>
```
- 如果上面文章有问题，欢迎提ISSUE反馈，或者提七牛工单反馈 https://support.qiniu.com/tickets/new