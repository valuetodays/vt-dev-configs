
#### 文件说明
- 如下两个文件复制自org.apache.maven.plugins:maven-checkstyle-plugin:3.1.2的依赖com.puppycrawl.tools:checkstyle:8.29中，
版本不是最新，仅供参考
  * google_checks.xml
  * sun_checks.xml
- my_checks.xml 我个人使用的检查文件

- 可参考：<https://github.com/apereo/cas/blob/master/style/checkstyle-rules.xml>
#### 其它

[x] 代码中不要出现
xxx == null 或者 null == xxx
或 xxx != null 或者 null != xxx
[ ] 不要使用isXxx来定义boolean/Boolean的成员属性。

[ ] 不要出现SimpleDateFormat
[x] 不要出现new Random()  RegexpSinglelineJava conflicts with // CHECKSTYLE:OFF
[ ] 禁用一些类
[x] 禁用一些关键字，如System.out/err.print..
[ ] 代码中不要出现new File()，使用nio的Path/Files
