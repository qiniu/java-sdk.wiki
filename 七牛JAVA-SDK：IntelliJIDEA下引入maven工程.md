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