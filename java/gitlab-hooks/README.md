用法：将文件pre-commit（注意，该文件没有扩展名）复制到项目的./git/hooks目录下，每次调用git commit 时会检查代码：
- 是否有编译错误
- 是否符合checkstyle规范
- 是否能通过单元测试

若不符合会提示错误，需要改正后再重复提交。

#### 文件说明
- README.md 本说明文档
- pre-commit gitlab的hooks，用于在commit之前做一些操作

#### 问题
Q1: 为什么需要手工复制到./git/hooks目录下？
A1：暂时先本地自测，等自测通过后再配置到gitlab服务端。


2020/6/1
