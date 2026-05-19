# checkstyle使用

## 是什么

官网：<https://checkstyle.org>

balabala

## idea中安装与使用

## 标准

checkstyle版本为8.41

### 安装

#### 在线安装

Ctrl+Alt+S进入Settings，点Plugins、Markerplace，输入checkstyle-idea，点Install，重启即可

#### 离线安装（能在线安装就不要离线安装）

下载文件时注意要与idea版本匹配（IntelliJ IDEA Ultimate、IntelliJ IDEA Community）。

下载地址：<https://plugins.jetbrains.com/plugin/1065-checkstyle-idea/versions>


Ctrl+Alt+S进入Settings，点Plugins，Installed右面的齿轮，选择Install Plugin from Disk，选择刚刚下载的文件，重启即可

### 使用

- 配置自定义的checkstyle.xml
  - Ctrl+Alt+S进入Settings，依次点Tools，Checkstyle
  - 配置如下：
  ```text
  Checkstyle version: 8.40
  Scan Scope: Only Java sources(including tests)
  ```
  - 点击Configuration File右侧的“+”，在新窗口中选择
    * Description中可以输入datatist-checks
    * Use a local Checkstyle file
      - File中选择附件
    * 一直点Next直到结束
- 检测代码
  - 点击菜单View、Tool Windows、CheckStyle
  - 在Rules下拉框中选择一个规则
  - 在左侧的按钮组中找到“Check Current File”/“Check Module”/“Check Current File”/“Check Project”/“Check All Modified Files”，先点击“Check Project”，等待几分钟，会出现结果
  - 根据结果调整代码

## 命令行使用

使用命令行的原因是，可以与git hooks集成。（在代码被提交前就检测出问题比较好）目前采用集成到maven中

## idea配置checkstyle规则

![](import_checkstyle_configuration_in_idea.png "")。

导入时选择docs/standard/checkstyle/checks-datatist.xml文件即可。

参考：<https://datamify.com/java/how-to-format-your-java-code-with-checkstyle/>

## 相关配置

- AvoidStarImport中最多是的java.util.\*，删除后发现idea还是会自动使用\*，可通过如下进行修改
  - Ctrl+Alt+S进入Settings，依次点击Editor, Code Style, Java
  - 将“Class count to use import with '\*':”右边的值改成999 (使用同一个包下的多少个类时替换成\*，改为999或更大就可以了)
  - 将“Names count to use static import with '\*':”右边的值改成999


## 参考
- https://google.github.io/styleguide/javaguide.html
- https://checkstyle.org
- https://checkstyle.sourceforge.io/config.html#Checker
- https://gist.github.com/ownwell/c32878440216f1866842

