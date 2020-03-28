### 破解方法

> 通过Java Agent代理的方案进行破解的

首先关注`读书成诗`微信公众号，然后按照提示进行下载jetbrains-agent.jar，
1. 把它放在系统合适的位置（英文）
2. 启动IDE，如果上来就需要注册，选择：试用（Evaluate for free）进入IDE
3. 击你要注册的IDE菜单："Configure" 或 "Help" -> "Edit Custom VM Options ..."如果提示是否要创建文件，请点"Yes"。
4. 在打开的vmoptions编辑窗口末行添加：-javaagent:/++yourpath++/jetbrains-agent.jar一定要自己确认好路径(不要使用中文路径)，填错会导致IDE打不开！！！最好使用绝对路径。
5. 点击IDE菜单 "Help" -> "Register..." 或 "Configure" -> "Manage License..."支持两种注册方式：License server 和 Activation code:
    - 选择License server方式，地址填入：http://jetbrains-license-server （应该会自动填上）或者点击按钮："Discover Server"来自动填充地址。
    - 选择Activation code方式离线激活，请使用：ACTIVATION_CODE.txt 内的注册码激活
        如果激活窗口一直弹出（error 1653219），请去hosts文件里移除jetbrains相关的项目
        如果你需要自定义License name，请访问：https://zhile.io/custom-license.html

### MAC常用快捷方式
- 快速查找

快捷键 |描述
---|---
cmd+O | 查类
cmd+shift+O | 查文件
cmd+option+O | 查符号
cmd+shift+f | 全局查找

- 快速跳转

快捷键 |描述
---|---
cmd+L | 跳转行/列
cmd+option+` | 跳转下一个Project idea
cmd+shift+option+` | 跳转到上一个Project idea
cmd+E | 跳转最近打开的文件
cmd+shift+back | 跳转上一次修改的位置
cmd+alt+← | 跳转到上一次浏览的位置
cmd+alt+→ | 撤销到上一次浏览的位置

- 快速重构

快捷键 | 描述
---|---
fn+shift+f6 | 全局重命名
cmd+alt+m | 抽取为方法

- 快捷Debug

快捷键 | 描述
---|---
fn+F7 | 单步运行 进入方法体
fn+F8 | 单步运行 不进入方法体
fn+F9 | 运行到下一个断点
fn+F2 | 修改变量值

- 快捷操作

快捷键 | 描述
---|---
cmd+back | 删除行
cmd+D | 复制行
cmd+N | 快捷生成代码
cmd+option+L | 格式化代码
ctrl+O | 覆盖父方法
ctrl+I | 实现父类方法
cmd+7 | 查看类属性列表
cmd+shift+U | 大小写转换