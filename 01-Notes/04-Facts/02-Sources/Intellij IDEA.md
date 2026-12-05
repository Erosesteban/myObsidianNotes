---
tags:
  - Facts
创建时间: 2026-05-18
---
# 核心作用
JetBrains 出品的Java开发专用IDE，兼顾后端（Java、Kotlin）开发，集成代码编写、调试、编译、版本控制、项目管理于一体，比VS Code更适配Java项目，高效提升后端开发效率。
# 核心内容
## 新建项目内容
[[26-05-18-3如何用IDEA运行第一行代码？]]
左侧为项目结构区，右侧为文本编辑区。
### 左侧结构区：
`.idea`包括IDEA自己的项目配置文件目录（IDEA 自己的项目配置文件目录）；
`src`是源代码目录，所有java代码(`.java`文件)必须放在里面；
`.gitignore`文件告诉 Git（版本控制工具）哪些文件或文件夹不要提交到代码仓库；
`HelloWorld.iml`文件为IDEA 的模块配置文件（Module）（项目依赖、SDK 版本、模块类型（Java 模块）等信息）
`External Libraries`文件夹显示项目用到的所有外部依赖库，这里面会包含配置的 **JDK 核心库**（比如 `rt.jar`），里面有 `java.lang.String`、`System.out` 这些基础类，以后 Maven/Gradle 或 Spring Boot 时，这里会出现更多第三方库（比如 Spring、MyBatis 等）
`Scratches and Consoles`是临时文件 / 控制台相关的工具，里面可以创建临时的代码片段（Scratches），用来测试小功能，不会影响正式项目代码，也包含 IDEA 的控制台输出、日志等信息。
`out` 是 IDEA 默认的**编译输出根目录**，你所有项目的编译结果都存在这里，和 `src` 源代码目录是一一对应的关系。
`out/production` 是 IDEA 用来区分不同类型编译结果的目录，主要包含两类：
- `production`：存放**正式代码**（src 下的代码）编译后的结果。
- （后续写测试用例时会出现）`test`：存放测试代码编译后的结果。
## IDEA基础设置
[[26-05-18-4如何对IDEA进行基础设置？]]
IDEA所有设置在file->settings
按左侧一级菜单**从上到下**逐条罗列，标注**作用 + 常用配置**:
### 1. Appearance & Behavior

控制 IDEA 整体外观、系统交互和行为逻辑。

#### 1.1 Appearance

- **作用**：控制 IDE 全局视觉表现。
- **常用配置**：
    
    - 切换主题（Dracula / One Dark / Xcode Dark）
    - UI 缩放、字体大小、图标风格
    - 菜单栏 / 工具栏显示模式
    

#### 1.2 Menus and Toolbars

- **作用**：自定义顶部菜单栏和工具栏按钮。
- **常用配置**：
    
    - 添加 / 删除常用功能的快捷按钮
    - 调整按钮顺序，提升效率
    

#### 1.3 System Settings

- **作用**：系统级行为配置，影响项目打开、保存、缓存等。
    
    - **Data Sharing**：控制 JetBrains 数据收集与隐私分享。
    - **Date Formats**：设置日志、时间戳的显示格式。
    - **HTTP Proxy**：配置 IDE 网络代理，解决插件 / 更新下载问题。
    - **Language and Region**：设置 IDE 语言（中文 / 英文）和地区。
    - **Passwords**：管理 IDE 存储的账号密码（Git、数据库等）。
    - **Process Elevation**：控制管理员权限提升相关行为。
    - **Server Certificates**：管理服务器 SSL 证书，解决 HTTPS 访问问题。
    - **Updates**：设置 IDE 自动更新频率和渠道。
    

#### 1.4 File Colors

- **作用**：给不同类型文件设置侧边栏高亮颜色，区分项目模块。

#### 1.5 Scopes

- **作用**：自定义代码作用域，用于搜索、检查、格式化的范围控制。

#### 1.6 Notifications

- **作用**：管理 IDE 弹窗通知（更新、插件消息、编译提醒等）。

#### 1.7 Data Editor and Viewer

- **作用**：数据库 / 数据文件的编辑器和查看器配置（表格样式、分页等）。

#### 1.8 Quick Lists

- **作用**：自定义快捷命令组，一键呼出常用操作序列。

#### 1.9 Required Plugins

- **作用**：配置项目依赖的强制插件列表，缺少时提示安装。

#### 1.10 Trusted Locations

- **作用**：标记受信任的项目目录，禁用危险代码执行警告。

#### 1.11 Path Variables

- **作用**：定义全局路径变量（如 `$MAVEN_REPO$`），简化配置文件。

#### 1.12 Presentation Assistant

- **作用**：演示模式下的快捷键提示、缩放设置，适合分享 / 教学。

---

### 2. Keymap

管理 IDE 所有功能的快捷键。

- **作用**：
    
    - 切换预设方案（VS Code / Eclipse / IDEA 默认）
    - 自定义修改 / 新增快捷键，解决冲突
    - 配置快捷命令组（Quick Lists）
    

---

### 3. Editor

代码编辑器核心配置，影响编码体验的核心部分。

#### 3.1 General

- **作用**：编辑器基础行为配置。
    
    - 行号显示、空格显示、代码折叠
    - 自动滚动、拖拽编辑、选中高亮
    - 自动保存、文件变更监听
    

#### 3.2 Code Editing

- **作用**：代码编辑相关细节配置。
    
    - 自动补全、自动导包、参数提示
    - 自动删除无用导入、格式化触发条件
    

#### 3.3 Font

- **作用**：设置代码字体、字号、行高。
- **推荐配置**：
    
    - 字体：JetBrains Mono / SF Mono
    - 字号：13-14，行高：1.5
    - 开启 `Ligatures`（连字）
    

#### 3.4 Color Scheme

- **作用**：代码配色方案管理。
- **常用配置**：
    
    - 切换主题（Dracula / One Dark / Solarized）
    - 自定义关键字、注释、字符串、高亮颜色
    

#### 3.5 Code Style

- **作用**：统一代码格式化规范。
- **常用配置**：
    
    - 缩进大小（Java 推荐 4，JS 推荐 2）
    - 空格 / 换行 / 括号风格
    - 导入排序规则
    

#### 3.6 Inspections

- **作用**：代码语法检查和静态分析配置。
- **常用配置**：
    
    - 开启 / 关闭警告 / 错误提示
    - 配置冗余代码检测、潜在 Bug 检查级别
    

#### 3.7 File and Code Templates

- **作用**：新建文件时的默认模板。
- **常用配置**：
    
    - Java 类模板（自动加作者、日期、注释）
    - 接口、枚举、HTML 等文件的默认结构
    

#### 3.8 File Encodings

- **作用**：全局文件编码设置。
- **必做配置**：
    
    - 全部设置为 `UTF-8`，解决中文乱码问题
    

#### 3.9 Live Templates

- **作用**：代码快捷模板（如 `fori`/`sout`/`psvm`）。
- **常用配置**：自定义一键生成的代码片段。

#### 3.10 File Types

- **作用**：文件扩展名关联配置，指定用什么编辑器打开。

#### 3.11 Copyright

- **作用**：自动为文件添加版权声明。

#### 3.12 Inlay Hints

- **作用**：显示变量类型、参数名称、返回值提示，提升代码可读性。

#### 3.13 Duplicates

- **作用**：配置重复代码检测规则。

#### 3.14 Emmet

- **作用**：前端 Emmet 语法快捷配置（HTML/CSS 快速生成）。

#### 3.15 Intentions

- **作用**：配置代码修复建议（Alt+Enter）的可用选项。

#### 3.16 Language Injections

- **作用**：在字符串中注入其他语言语法高亮（如 SQL/JSON）。

#### 3.17 Natural Languages

- **作用**：自然语言拼写检查配置。

#### 3.18 Reader Mode

- **作用**：代码阅读模式配置（简化界面、专注阅读）。

#### 3.19 TODO

- **作用**：配置 TODO/FIXME 等标记的高亮和筛选规则。

---

### 4. Plugins

管理 IDEA 插件的安装、卸载、更新、启用 / 禁用。

- **作用**：
    
    - 安装主题、AI 助手（通义灵码 / GitHub Copilot）、开发工具
    - 禁用不常用插件，减少内存占用、提升启动速度
    

---

### 5. Version Control

配置 Git/GitHub/GitLab 等版本控制工具。

#### 5.1 Changelists

- **作用**：变更列表管理，分组管理待提交代码。

#### 5.2 Commit

- **作用**：提交行为配置。
    
    - 提交前自动格式化、检查代码
    - 提交信息模板配置
    

#### 5.3 Confirmation

- **作用**：Git 操作确认提示（如提交、拉取、合并）。

#### 5.4 Directory Mappings

- **作用**：本地目录与远程仓库的映射配置。

#### 5.5 File Status Colors

- **作用**：文件变更状态的颜色配置（修改 / 新增 / 删除）。

#### 5.6 Git

- **作用**：Git 核心配置。
    
    - 设置 Git 可执行文件路径
    - 用户名 / 邮箱配置
    - 拉取合并规则、分支策略
    

#### 5.7 GitHub / GitLab

- **作用**：绑定账号，一键推送 / 拉取、仓库授权配置。

---

### 6. Build, Execution, Deployment

项目编译、运行、调试、打包、部署的核心配置。

#### 6.1 Build Tools

- **作用**：Maven/Gradle 等构建工具配置。
- **常用配置**：
    
    - Maven 仓库地址、本地仓库路径、阿里云镜像源
    - Gradle 版本、JVM 参数配置
    

#### 6.2 Compiler

- **作用**：编译相关配置。
    
    - 编译内存大小、并行编译
    - 自动编译、编译报错级别
    

#### 6.3 Debugger

- **作用**：调试行为配置。
    
    - 断点行为、悬浮调试值
    - 调试过滤、热重载开关
    

#### 6.4 Run/Debug Configurations

- **作用**：新建 / 修改运行程序配置。
    
    - 启动类、启动参数、环境变量
    - JVM 参数、程序工作目录
    

#### 6.5 Docker

- **作用**：Docker 集成配置，镜像构建、容器运行规则。

#### 6.6 Remote Jar Repositories

- **作用**：远程 Jar 包仓库配置，用于依赖下载。

---

### 7. Languages & Frameworks

不同编程语言和开发框架的专属配置。

- **Java**：编译版本、注解处理、Lombok 开关
- **Kotlin**：语法规范、编译目标版本
- **JavaScript/TypeScript**：语法校验、ES 版本、Vue/React 支持
- **Spring/Spring Boot**：配置文件补全、Bean 扫描提示
- **Lombok**：开启注解处理器、生成器配置
- **SQL Dialects**：数据库方言配置，SQL 语法提示
- **Markdown**：Markdown 预览、语法高亮配置

---

### 8. Tools

IDEA 内置辅助工具配置。

#### 8.1 Actions on Save

- **作用**：文件保存时自动执行的操作（格式化、优化导入等）。

#### 8.2 Database

- **作用**：数据库连接配置，支持 MySQL/Redis/PostgreSQL 等。

#### 8.3 Diagrams

- **作用**：类图、依赖图等图表工具配置。

#### 8.4 Diff & Merge

- **作用**：代码对比、冲突合并工具配置。

#### 8.5 External Tools

- **作用**：配置外部工具（如 Shell 脚本、命令行工具）。

#### 8.6 HTTP Client

- **作用**：接口调试工具配置，全局请求头、参数模板。

#### 8.7 Terminal

- **作用**：内置终端配置。
    
    - Shell 类型（bash/zsh/powershell）
    - 字体、暗黑配色、命令前缀
    

#### 8.8 Web Browsers and Preview

- **作用**：前端开发默认浏览器、预览工具配置。

---

### 9. Backup and Sync

配置 IDEA 配置的备份与同步。

- **作用**：
    
    - JetBrains 账号云端同步（快捷键、主题、代码风格）
    - 手动备份 / 导入配置，换机一键还原
    

---

### 10. Advanced Settings

IDEA 底层高级配置，不常用但可深度定制。

- **作用**：
    
    - 实验性功能开关
    - 日志级别、缓存策略调整
    - 界面细节微调（如滚动条行为）
    

---

### 11. Lingma（通义灵码）

AI 代码助手插件专属配置。

- **作用**：
    - 开启 / 关闭 AI 代码补全、对话功能
    - 设置中文 / 英文交互模式、代码生成风格
    - 隐私配置（是否提交上下文给 AI 服务）

## 快捷键
单行注释快捷键：crtl+/
多行注释快捷键:选中，ctrl+shift+/
# 避坑


# 关联
[[26-05-18-2如何安装IDEA并配置？]]
