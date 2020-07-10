In this page, you will learn how to add MyOrm to your project.

## IDE

I use JetBrains IDEA as my ide:

|                                                              |
| ------------------------------------------------------------ |
| **IntelliJ IDEA 2020.2 EAP (Ultimate Edition)**<br/>Build #IU-202.5958.24, built on June 25, 2020<br/>**IntelliJ IDEA EAP User**<br/>Expiration date: July 25, 2020<br/>Runtime version: 11.0.7+10-b944.13 amd64<br/>VM: OpenJDK 64-Bit Server VM by JetBrains s.r.o.<br/>Windows 10 10.0<br/>GC: ParNew, ConcurrentMarkSweep<br/>Memory: 725M<br/>Cores: 8<br/> |

## Maven

MyOrm was built in maven, so you'd better use maven as your project management tool too. you can:

- Right click your project name in IDEA
- Click `Add Framework Support`
- Select `Maven` in the list and click ok

### Add MyOrm

Add this in your `pom.xm` in `dependencies`  label

```xml
<dependency>
	<groupId>com.wangtingzheng</groupId>
	<artifactId>MyOrm</artifactId>
	<version>1.0.6</version>
</dependency>
```

and refresh you project let IDEA download and load dependency.  ***Note***: The latest version package can be check [here](../packages)!!!

### Crack latest version

The version in this page may not be latest, please check [here](https://github.com/WangTingZheng/MyOrm/packages/) to find latest version.

***Attention:*** The dependency text in Github Package is incorrect! Do not use!