# CTF Writeup 导航

- 52 个 writeup 文件 · 668 道题 · 最后核对 2026-12-14
- 结构：方向（一级）→ 题型（二级）→ 典型/变形（三级）→ 细分题型（四级）→ 题目（五级）
- 每题固定：出处 / 题目例子 / 解题例子（部分题带过程）；用编辑器大纲跳转，`Ctrl+F` 搜题名或关键字

---

# Web

## SSTI 模板注入

### 典型

#### Jinja2 / Flask

##### 渲染如呼吸一样简单

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：Flask 调试页把 `{{ profile.name }}`、`{{ motd }}` 直接交给 Jinja2 渲染。

- **解题例子**：`subclasses` 找 `os._wrap_close` 执行 `popen("env")`。

- **过程**：
    1. 确认渲染点：`Hello, {{ profile.name }}` 与 `{{ motd }}` 都会回显。
    2. 用 `().__class__.__base__.__subclasses__()[155]` 定位 `os._wrap_close`。
    3. 通过 `__init__.__globals__.popen("env").read()` 读环境变量，取 `FLAG`。

##### 燕园论坛

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：论坛个性签名处注入模板表达式。

- **解题例子**：服务端渲染执行命令读 flag。

##### Web_python_template_injection

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：URL 里 `{{1+1}}` 回显 2。

- **解题例子**：`__subclasses__` 链调用 `os` 执行 `cat fl4g`。

##### [SCTF 2021]loginme

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：登录页年龄参数被模板渲染。

- **解题例子**：SSTI 读 admin 密码字段间接拿 flag。

##### 复读机（PCTF 2025）

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：复读功能把输入回显进模板。

- **解题例子**：确认 SSTI 后直接注入读 flag。

##### easy_ssti

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：注入点在 JWT 的 `user` 字段。

- **解题例子**：篡改后触发 SSTI 读环境变量。

##### IntraBadge

- **出处**：长城杯半决赛 · [个人队伍WP-长城杯半决赛-第三届.md][ccb3f]

- **题目例子**：头像 URL 处 SSRF 探 Redis。

- **解题例子**：Badge 预览触发 SSTI，Dashboard 带出 flag。

#### 过滤 / 绕过

##### 复读机（BaseCTF 2024）

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：Flask 回显。

- **解题例子**：引号与下划线拆分绕过过滤，借 `$OLDPWD` 切目录读 flag。

##### 留言板

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：Jinja2 过滤引号。

- **解题例子**：改用重定向写静态目录，再读根目录真实 `/flag.txt`。

##### ezSSTI

- **出处**：ISCTF 2024 复现 · [个人队伍WP-ISCTF-2024.md][is24r]

- **题目例子**：关键字黑名单。

- **解题例子**：用 `("%c"%95)*2` 拼 `__`、`|attr` 替代下标。

##### Jinja Mark

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：爆破四位幸运数字得源码。

- **解题例子**：`{}` 被拉黑改用 `<<>>` 分隔符并污染 json 属性。

#### Bottle

##### 难过的bottle

- **出处**：ISCTF 2025 复现 · [个人队伍WP-ISCTF-2025.md][is25r]

- **题目例子**：zip 在线解压后交 Bottle 渲染。

- **解题例子**：全角标识符绕黑名单实现 SSTI。

##### ez_bottle

- **出处**：LilCTF 2025 · [个人队伍WP-LilCTF-2025.md][lil25]

- **题目例子**：上传 zip 写入 payload。

- **解题例子**：Bottle `%` 行语句把 `/flag` 复制出来。

#### Session / 密钥

##### 固若金汤

- **出处**：FurryCTF 2025 热身 · [个人团队WP-FurryCTF-2025热身赛.md][furry25w]

- **题目例子**：`.git` 泄露源码 + 硬编码密钥伪造 session。

- **解题例子**：进后台触发 SSTI。

##### bblogin

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：登录名回显仅 10 字符。

- **解题例子**：`{{config}}` 泄 `SECRET_KEY`，再伪造 `token=admin`。

### 变形

#### 盲注 / 无回显

##### 旧能源管理系统

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：渲染异常被吞。

- **解题例子**：无回显 SSTI 盲注，逐字符外带 flag。

#### 过滤 / 绕过

##### 小睦の名片生成器

- **出处**：五象极限 2026 · [个人队伍WP-五象极限-2026.md][wxjx26]

- **题目例子**：名片生成器直接渲染用户输入，过滤 `globals/os/open` 等关键字。

- **解题例子**：用重叠写 `__ininitit__`、`__gloglobalsbals__`、`popopenpen` 绕过单次删除，读 `/flag`。

##### ezzz_ssti

- **出处**：五象极限 2026 · [个人队伍WP-五象极限-2026.md][wxjx26]

- **题目例子**：SSTI，关键词被过滤。

- **解题例子**：用 `cycler.next['__g''lobals__']['o''s']['po''pen'](...)` 字符串拼接绕过，读 `/flag`。

## SQL 注入

### 典型

#### union 联合查询

##### ez_sql

- **出处**：0xGame 2024 · [个人队伍WP-0xGame2024.md][0x24]

- **题目例子**：SQL 注入题：`ez_sql`（0xGame 2024）。

- **解题例子**：`id=1 union select 1,2,3,4,flag from flag` 直接回显。

##### NewsCenter

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：SQL 注入题：`NewsCenter`（攻防世界）。

- **解题例子**：搜索框注入，`order by` 判列后 union 查 `information_schema` 取 `fl4g`。

##### PKWSEC 员工名录

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：SQL 注入题：`PKWSEC 员工名录`（PKWCTF 2026）。

- **解题例子**：过滤关键词，插 `#` 拆分 `union/select` 绕过，查 `confidential_docs`。

#### 过滤 / WAF

##### inget

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：SQL 注入题：`inget`（攻防世界）。

- **解题例子**：`id` 参数 `' or true--+` 恒真绕过。

##### sql-1小栗子学姐的食谱

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：SQL 注入题：`sql-1小栗子学姐的食谱`（PKWCTF 2025）。

- **解题例子**：按“密码”关键词提示构造注入绕过验证。

#### 登录 / 弱口令

##### sql_in

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：SQL 注入题：`sql_in`（PCTF 2025）。

- **解题例子**：登录处万能语句 / 联合查询取管理员数据。

##### strange_login

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：先弱口令爆破。

- **解题例子**：再 `1' or '1'='1` 绕过登录。

#### 基础 / 其他

##### 上古遗迹档案馆

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：SQL 注入题：`上古遗迹档案馆`（SHCTF 第三届）。

- **解题例子**：逐级枚举库 `archive_db`、表 `secret_vault`、列 `secret_key`。

#### 盲注

##### [SWPUCTF 2021 新生赛]easy_sql

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：SQL 注入题：`[SWPUCTF 2021 新生赛]easy_sql`（NSSCTF）。

- **解题例子**：无直接回显，用报错/布尔盲注逐字符猜解。

### 变形

#### union 联合查询

##### 河湖小盗

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：后台防护过滤。

- **解题例子**：union 把 `flag_table` 回显到查询结果。

#### 堆叠 / 宽字节

##### 藏经禁制？玄机初探！

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：登录处试 `admin` + `1' or '1'='1` 系列万能密码。

- **解题例子**：末位空格或宽字节绕过过滤后 union 读 flag。

##### 老机房的遗留系统

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：封 `union select`、`information_schema` 与 `#`

- **解题例子**：用反引号、插入符、十六进制完成宽字节注入。

##### Sql Inject or RCE

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：`system` 被拉黑。

- **解题例子**：`delimiter //` 配 `handler ... open/read next` 直接读表。

##### [suctf 2019]EasySQL

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：单引号与宽字节失效。

- **解题例子**：改堆叠注入配合 `sql_mode` 直接查出 flag 表。

#### 盲注

##### 江洋大盗

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：WAF 过滤。

- **解题例子**：`1 and ascii(substr(...))` 布尔盲注二分逐字取 flag。

##### 丢标的报价

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：只回“存在/不存在”。

- **解题例子**：布尔盲注 + WAF 关键词绕过猜报价。

##### ez_sqli

- **出处**：JNUCTF 2026 · [个人队伍WP-JNUCTF-2026-Web安全挑战赛.md][jnu26]

- **题目例子**：过滤 `+` 与空格。

- **解题例子**：用 `#` 替代 `--+`、`%0a` 替代 `%20` 后盲注。

##### sql3-无声的攻防

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：SQL 注入题：`sql3-无声的攻防`（PKWCTF 2025）。

- **解题例子**：页面不回显，抓包后按布尔/时间差异盲注。

##### only one sql

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：只允许一条语句且禁 `select`

- **解题例子**：用时间盲注逐字符推断。

#### 过滤 / WAF

##### sql2-怎么才能绕过呢？

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：黑名单只过滤一次。

- **解题例子**：用 `#` 把 `--`、`or` 等关键字拆开。

##### RCE or Sql Inject

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：过滤 `se/@/;`

- **解题例子**：`%0a` 绕注释，借 mysql 客户端 `\! system` 执行命令。

#### 登录 / 弱口令

##### 登录和查询

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：第一关字典爆破 `admin123`

- **解题例子**：第二关 `order by` 判列后 union 注入。

## PHP 反序列化

### 典型

#### POP 链

##### 魔术链

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：源码给出 `Logger`、`Database`、`Admin` 三个类，`?data=` 直接反序列化。

- **解题例子**：触发后 `env` 读 flag。

- **过程**：
    1. 找链：`Logger::__destruct` 调 `file_put_contents`，`Database::__toString` 调 `$handler->query()`，`Admin::__call` 调 `system($command)`。
    2. 构造 `Logger.logFile = Admin`、`Logger.content = Database`、`Database.handler = Admin`、`Admin.command = "env"`。
    3. 反序列化触发 `__destruct → __toString → __call`，最终执行 `system("env")` 读 flag。

##### ez_ser

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：入门反序列化。

- **解题例子**：构造对象序列化串触发 POP 链读 flag。

##### ezserialize

- **出处**：ISCTF 2024 复现 · [个人队伍WP-ISCTF-2024.md][is24r]

- **题目例子**：构造对象序列化字符串传入。

- **解题例子**：触发魔术方法读 flag。

##### hello_ser

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：PHP 反序列化题：`hello_ser`（XSWCTF 2025 初赛）。

- **解题例子**：串 `__destruct/__call/__get/__set/__invoke/__toString` 构造 POP 链 `eval`。

##### 魔术大杂烩

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：六个类串成魔术方法链。

- **解题例子**：触发 `__set` 中 `eval` 执行命令。

#### 基础 / 其他

##### 来签个到吧

- **出处**：ISCTF 2025 复现 · [个人队伍WP-ISCTF-2025.md][is25r]

- **题目例子**：代码审计发现 `unserialize` 入口。

- **解题例子**：构造类 payload 写木马读 flag。

#### __wakeup / 正则绕过

##### unserialize3

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：PHP 反序列化题：`unserialize3`（攻防世界）。

- **解题例子**：属性数改为 2 绕过 `__wakeup` 的 `exit` 输出 flag。

### 变形

#### 源码泄露 / 多阶段

##### 七狗收费小说

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：`dirsearch` 发现 `.git`

- **解题例子**：GitHack 还原源码后打反序列化。

##### hellogate

- **出处**：全国大学生信息安全竞赛 · [个人队伍WP-全国大学生信息安全竞赛-第十九届.md][ciscn19]

- **题目例子**：首页 jpg 尾部藏 PHP 源码。

- **解题例子**：POST `data` 反序列化 A→B→C 链 `file_get_contents` 读 flag。

#### phar / session

##### 茉莉蜜茶

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：Cookie 为 `Session\User` 对象。

- **解题例子**：`admin` 被 WAF，用 `\61\64\6d\69\6e` 大写 hex 转义绕过。

##### include_upload

- **出处**：ISCTF 2025 复现 · [个人队伍WP-ISCTF-2025.md][is25r]

- **题目例子**：PHP 反序列化题：`include_upload`（ISCTF 2025 复现）。

- **解题例子**：后缀受限，把 phar 以 gz/bzip2 压缩后经 `include` 触发 phar 反序列化。

#### POP 链

##### 原来我们是正规军

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：`?file=index.php` 读源码。

- **解题例子**：MD5 碰撞 + 魔术方法 POP 链任意文件读取。

##### ezpop

- **出处**：ISCTF 2025 复现 · [个人队伍WP-ISCTF-2025.md][is25r]

- **题目例子**：`begin→toString→invoke→get` POP 链。

- **解题例子**：`passthru` + md5 弱碰撞绕黑名单。

##### 天命人

- **出处**：ISCTF 2024 复现 · [个人队伍WP-ISCTF-2024.md][is24r]

- **题目例子**：POP 链中 `0e` 弱比较绕过判断。

- **解题例子**：改序列化长度使 `throw` 分支不触发。

##### Really EZ POP

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：PHP 5.6 环境。

- **解题例子**：私有成员用反射改值后序列化提交。

##### [SWPUCTF 2021 新生赛]ez_unserialize

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：按类结构构造序列化 payload 触发魔术方法。

- **解题例子**：使其读取 flag 文件后随响应返回。

#### __wakeup / 正则绕过

##### Path to Hero

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：`wakeup/get/toString/call` 链。

- **解题例子**：数组绕 md5、拼接绕正则并注意命令长度。

##### 第十九章_revenge

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：`__wakeup→__invoke→__destruct` 链。

- **解题例子**：绕过 `name === "system"` 黑名单。

##### unserialize

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：构造 POP 链并修改序列化属性个数绕过 `__wakeup`

- **解题例子**：改参数任意文件读取。

##### Web_php_unserialize

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`O:+4` 绕过 `preg_match`

- **解题例子**：属性数 +1 绕过 `__wakeup`。

#### 基础 / 其他

##### ezezeval

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：未禁 `file_put_contents`

- **解题例子**：上传 `.htaccess` 后访问不存在路由触发 404 包含执行。

##### unseping

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：构造 `ease` 类 payload。

- **解题例子**：`c\at`、`${IFS}`、`printf` 拼接绕 WAF 执行命令。

##### Ultimative PHP

- **出处**：FortID 2026 · [个人队伍WP-FortIDCTF-2026.md][fort26]

- **题目例子**：点号键名绕参数保护、数组绕哈希比较、md5/sha256 前缀碰撞 + 路径穿越。

- **解题例子**：反序列化读 `/tmp/flag`。

## Python 反序列化

### 典型

#### pickle

##### 日志系统

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：构造恶意 `exp.pkl` 作为日志导入。

- **解题例子**：`pickle.loads` 执行命令并回显。

##### 这又又是什么函数

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：前端提交到不存在的 `/unpickel`

- **解题例子**：改脚本打 `/deser`，pickle 重写视图函数读 flag。

## 原型污染 / 属性注入

### 典型

#### JS / Node

##### 合乎周礼

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：原型污染题：`合乎周礼`（MoeCTF 2026）。

- **解题例子**：向 `/api/profile` 提交 `__proto__` 内 `isAdmin` 等属性污染原型。

#### Python

##### 这是什么函数（复现）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：扫到 `/src` 泄露源码。

- **解题例子**：`/pollute` 路由做 Python 原型链污染使 `cat==dog`。

##### Lucky Number

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：`/m4G1c` 的 merge 污染 `heaven` 类 `__kwdefaults__`

- **解题例子**：把 `lucky_number` 设为 5346。

### 变形

#### JS / Node

##### 礼崩乐坏

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：原型污染题：`礼崩乐坏`（MoeCTF 2026）。

- **解题例子**：用 `profile.profile.constructor.prototype` 为键做原型链污染绕审核。

##### ez_python（Node）

- **出处**：PolarisCTF 2026 · [个人队伍WP-PolarisCTF-2026招新赛.md][polaris26]

- **题目例子**：污染 `Object.prototype` 注入 `NODE_OPTIONS`

- **解题例子**：借 `--experimental-loader` 加载 data URI 读 `/flag`。

#### Python

##### pollute the key

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`__builtins__` 被 WAF。

- **解题例子**：改污染 `__class__.__init__.__globals__.SECRET_KEY`，伪造 admin JWT 后 pickle 反序列化 RCE。

##### Who am I

- **出处**：ISCTF 2025 复现 · [个人队伍WP-ISCTF-2025.md][is25r]

- **题目例子**：抓包把 `type=1` 改成 0 进管理员模式。

- **解题例子**：再用 `pydash.set_` 污染 `globals` 对象属性。

##### ez_python（Flask）

- **出处**：PolarisCTF 2026 · [个人队伍WP-PolarisCTF-2026招新赛.md][polaris26]

- **题目例子**：merge 未校验键名。

- **解题例子**：POST 嵌套 JSON 改写 `config.filename` 为 `/flag` 再 `/read`。

## 命令执行 / RCE

### 典型

#### 基础命令注入

##### Ping??

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：输入直接拼进 `ping`

- **解题例子**：用分隔符拼接额外命令读 flag。

##### RCEisamazingwithspace

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：命令执行禁用空格。

- **解题例子**：用 `$IFS` 拼接参数执行 `cat` 读取 flag。

##### [LitCTF 2023]PHP是世界上最好的语言！！

- **出处**：NSSCTF · [个人WP-NSSCTF-2026中.md][nss26b]

- **题目例子**：输入被当作 PHP 代码执行但参数被禁。

- **解题例子**：用 `getallheaders`、`scandir` 等无参函数读根目录 flag。

##### [SWPUCTF 2021 新生赛]caidao

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：命令执行题：`[SWPUCTF 2021 新生赛]caidao`（NSSCTF）。

- **解题例子**：POST `wllm` 传 `system('cat /f*')`。

##### ez-ping

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：命令执行题：`ez-ping`（SHCTF 第三届）。

- **解题例子**：`localhost&&more /fla?` 直接读 flag。

#### 无回显 / 外带

##### 你听不到我的声音

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：`shell_exec` 无回显。

- **解题例子**：用重定向写 txt、dnslog 与 webhook 把 flag 外带。

#### 过滤 / 绕过

##### command_execution

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：ping 功能未过滤分隔符。

- **解题例子**：`;cat /home/flag.txt`。

##### ezrce（ISCTF 2024 复现）

- **出处**：ISCTF 2024 复现 · [个人队伍WP-ISCTF-2024.md][is24r]

- **题目例子**：命令执行点有过滤。

- **解题例子**：改用 PHP 内置函数替代被禁命令。

#### 无参数 / 代码执行

##### 喵喵喵´•ﻌ•`

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：直接 `eval($_GET['DT'])`

- **解题例子**：传 `system('cat /f*')`。

##### Where is the flag

- **出处**：ISCTF 2023 复现 · [个人队伍WP-ISCTF-2023.md][is23r]

- **题目例子**：一句话木马直接 eval。

- **解题例子**：`system('env')` 从 `GZCTF_FLAG` 取 flag。

#### Webshell / 运维

##### 玉魄玄关·破妄

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：站点 getshell 后用蚁剑连虚拟终端。

- **解题例子**：在 `env` 环境变量 `FLAG` 中读到 flag。

### 变形

#### 过滤 / 绕过

##### ez_64

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：只允许 `/? . fla64` 六类字符。

- **解题例子**：用 `/?/???64 ./fla?.???` 通配符绕过。

##### 星墟禁制·天机问路

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：ping 未过滤。

- **解题例子**：`;` 拼接 `ls` 与 `printenv`，flag 在环境变量。

##### 1z_php（ISCTF 2024 复现）

- **出处**：ISCTF 2024 复现 · [个人队伍WP-ISCTF-2024.md][is24r]

- **题目例子**：禁用 `cat/tac` 等。

- **解题例子**：改用 `sort /f*` 通配符读 flag。

##### Fuzz!

- **出处**：ISCTF 2023 复现 · [个人队伍WP-ISCTF-2023.md][is23r]

- **题目例子**：`curl` 拼接 + 字符黑名单。

- **解题例子**：用 `{f}{i}{l}{e}` 花括号拆分关键字。

##### Easyrce（PKWCTF 2025）

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：过滤 `cat/tac/head`

- **解题例子**：改用 `grep`、`awk` 或 base64 管道读 `/f14g`。

##### babyrce

- **出处**：NSSCTF · [个人WP-NSSCTF-2026中.md][nss26b]

- **题目例子**：命令执行题：`babyrce`（NSSCTF）。

- **解题例子**：空格被过滤，用 `${IFS}`，并把 payload 放进 Cookie 传参。

#### 无参数 / 代码执行

##### ezrce（ISCTF 2025 复现）

- **出处**：ISCTF 2025 复现 · [个人队伍WP-ISCTF-2025.md][is25r]

- **题目例子**：只允许字母与括号。

- **解题例子**：用 `scandir/chdir/array_rand` 无参数 RCE 链逐层读目录。

##### Bypass

- **出处**：ISCTF 2025 复现 · [个人队伍WP-ISCTF-2025.md][is25r]

- **题目例子**：利用废弃 `create_function`

- **解题例子**：注入 `}system(...)` 闭合执行。

##### pphphp

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：数字字母符号全过滤。

- **解题例子**：`ini_set` 把 `pcre.backtrack_limit` 设为 0 使 WAF 失效后 eval。

##### php_with_md5

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：多重 md5 判断后 `eval`

- **解题例子**：依次用 `begin=0`、`0e` 幻数、数组、fastcoll 碰撞。

#### 基础命令注入

##### V我50

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：`/www.zip` 取源码。

- **解题例子**：`vme50` + 百万字符 + `!` 让 `preg_match` 回溯超限返回 false。

#### Webshell / 运维

##### Linux之旅

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：找到 SUID 的 `pingx`

- **解题例子**：`//127.0.0.1;a=f;b=lag;cat${IFS}/$a$b` 绕过滤。

#### 无回显 / 外带

##### easyrce（NSSCTF）

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：命令执行无回显。

- **解题例子**：改外带或落地文件读 flag。

## 文件上传

### 典型

#### 解析绕过

##### easy-upload2

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：上传图片马后按返回的 `uploads/` 路径直接访问。

- **解题例子**：服务端解析即得 flag。

#### 图片马 / 基础

##### upload

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：服务端不检查类型。

- **解题例子**：传 php 木马到 `uploads`，借 `scandir` 回显文件名后访问执行。

##### Only Picture Up

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：php 代码嵌进图片命名 `php.jpg` 上传。

- **解题例子**：再访问上传目录执行。

### 变形

#### 图片马 / 基础

##### easy-upload1

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：一句话木马改名 png 绕过前端。

- **解题例子**：BP 改包文件名成 `flag.php` 后访问 `upload` 目录。

##### 通幽关·灵纹诡影

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：上传点只查图片。

- **解题例子**：空白 jpg 拼接 `flag.php` 做图片马，蚁剑虚拟终端读 flag。

##### b@by n0t1ce b0ard

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：利用 CVE-2024-12233。

- **解题例子**：在 `registration.php` 上传 php 木马，按邮箱目录路径访问。

#### 解析绕过

##### mio上传

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：黑名单只禁 PHP。

- **解题例子**：上传 `.htaccess` 把 `.txt` 当 PHP 解析，再传 `shell.txt`。

##### PKWSEC头像更新

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：后缀与 `.htaccess` 均被拦。

- **解题例子**：传 `payload.txt` 后访问 `/uploads/payload.txt/x.php`，借 PHP-FPM 路径回溯执行。

##### easyupload2.0

- **出处**：NSSCTF · [个人WP-NSSCTF-2026中.md][nss26b]

- **题目例子**：文件上传题：`easyupload2.0`（NSSCTF）。

- **解题例子**：`.php` 被拦改 `.phtml` 并补图片文件头绕过检测后连接。

#### 条件竞争

##### 我刚一提交就发现了三个问题

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：上传即删的竞争窗口。

- **解题例子**：高并发上传 php 木马并请求 `/private` 抢执行。

#### phar / 软链接

##### flag？我就借走了

- **出处**：ISCTF 2025 复现 · [个人队伍WP-ISCTF-2025.md][is25r]

- **题目例子**：资源站自动解压 tar。

- **解题例子**：打包指向 `/flag` 的软链接上传后经 download 路由读出。

##### uploadandinject

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：`.index.php.swp` 还原源码发现 `putenv` 设 `LD_PRELOAD`

- **解题例子**：上传恶意 so 并令 `image_path` 指向它。

#### 上传基础

##### ez_upload

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：上传点支持路径穿越。

- **解题例子**：用 `....//` 覆盖 `templates/index.html` 写入 SSTI 实现 RCE。

## 文件包含 / 路径穿越

### 典型

#### filter 链 RCE

##### file_include

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`include` 参数可控。

- **解题例子**：`php://filter/convert.iconv` 读 `flag.php` 源码。

#### 路径穿越

##### 包含不明东西的食物？！

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：食物名拼进 `/var/www/html/backpack/`

- **解题例子**：构造 `../` 穿越读 `flag.txt`。

##### 古籍翻阅

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：文件包含题：`古籍翻阅`（MoeCTF 2026）。

- **解题例子**：`read?book=../../flag` 穿越目录直接读根目录 flag。

#### php://filter

##### [SWPUCTF 2021 新生赛]include

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：`include_once($file)` 可控。

- **解题例子**：`php://filter/convert.base64-encode` 读源码。

### 变形

#### php://filter

##### fileclude

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`file2` 用 `data://` 返回 `hello ctf` 过校验。

- **解题例子**：`file1` 用 `php://filter` 读 `flag.php`。

##### fileinclude

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`language` Cookie 拼进 include。

- **解题例子**：用 `php://filter/base64` 读 flag 源码。

##### 七狗免费小说

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：`?file=` 可控，但黑名单过滤 `http|https|env|\.\.|^\/|=\/|index|proc|input|data|convert|string|file`。

- **解题例子**：改用 `php://filter/zlib.deflate` 读 `flag.php` 源码。

- **过程**：
    1. F12 看源码，确认 `include` 点与完整黑名单。
    2. 用 `php://filter/zlib.deflate/resource=flag.php`，避开 `file` 关键字。
    3. 拿到 deflate 压缩后的 Base64，用 `base64.b64decode` + `zlib.decompress(data, -15)` 还原。

##### Happy2026

- **出处**：CTFShow 2026 · [个人WP-CS-2026元旦跨年欢乐赛.md][cs26]

- **题目例子**：`year=2026` 与 `new[2026]=0` 构造嵌套数组下标。

- **解题例子**：经 `php://filter` base64 读 `flag.php`。

##### ez_php

- **出处**：XSWCTF 2025 热身 · [个人队伍WP-XSWCTF-2025热身赛.md][xsw25w]

- **题目例子**：`extract($_GET)`

- **解题例子**：用 `data://text/plain;base64,...` 伪造两个文件内容满足比较。

#### data/input 伪协议

##### Web_php_include

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`page` 用 `data://` 写 PHP。

- **解题例子**：并利用大小写绕过 `php://` 过滤。

##### 昆仑星途

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：`include($_GET['file'].".php")`

- **解题例子**：用 `data://` 伪协议执行任意 PHP。

##### Aura 酱的礼物

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：`pen` 用 `data://` 满足等于 Aura。

- **解题例子**：`challenge` 用 `@` 绕过域名前缀后 include。

#### 日志投毒

##### 小虎鲸的文档库

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：仿冒站存在 LFI。

- **解题例子**：把 PHP payload 写进 User-Agent 再包含日志执行。

##### 滤个不停

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：大量过滤下把木马写进 UA 落入 Nginx 日志。

- **解题例子**：再 include 日志执行。

#### 路径穿越

##### Look at the picture（复现）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：`dirsearch` 扫到 `www.zip`

- **解题例子**：发现任意文件读取与黑名单，构造绕过 payload。

##### 打上门来！

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：文件读取参数未过滤。

- **解题例子**：直接 `../../flag` 穿越。

#### filter 链 RCE

##### ⭐千年樱

- **出处**：ISCTF 2024 复现 · [个人队伍WP-ISCTF-2024.md][is24r]

- **题目例子**：三阶段包含：Cookie 与 `data://` 过校验。

- **解题例子**：最后拼 iconv filter 链把 base64 还原成木马 RCE。

##### Just Readme (前置)

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：`file_get_contents` 后仍需执行 `/readflag`

- **解题例子**：用 CVE-2024-2961 的 `php://filter` 链把读文件升为 RCE。

#### LFI 基础

##### [justCTF 2020]gofs

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：Go 实现的文件服务器路径处理存在缺陷。

- **解题例子**：构造编码后的跨目录请求读取 flag。

## SSRF

### 典型

#### gopher / 内网

##### 熊出没

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：题目提示蜂蜜在 `54321` 端口，存在 SSRF，且需要绕过蜜罐。

- **解题例子**：用 gopher 协议构造 HTTP 请求打 `127.0.0.1:54321` 的 `secret-honey`。

- **过程**：
    1. 先确认可用的伪协议与内网访问能力。
    2. 构造 gopher 请求：`gopher://127.0.0.1:54321/_GET%20/secret-honey%20HTTP/1.1%0D%0AHost:%20127.0.0.1:54321%0D%0AConnection:%20close%0D%0A%0D%0A`。
    3. 响应体直接返回 `moectf{...}`。

#### WAF 绕过

##### 账单导出哈

- **出处**：ISCTF 2026 · [个人团队-ISCTF-2026.md][is26]

- **题目例子**：导出接口把账单同步到内网 receipt 地址。

- **解题例子**：WAF 拦 `127.0.0.1` 改用 `127.1` 绕过。

#### 云元数据

##### ssrfmeta

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：网址抓取探测内网 8080/8081/8082。

- **解题例子**：从云元数据取 AccessKey 再 assume-role 读 `/oss/flag`。

#### 通用

##### 小虎鲸的银行账户

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：反馈菜单可打 SSRF。

- **解题例子**：直接请求转账接口让小虎鲸打钱。

##### MediaDrive

- **出处**：长城杯半决赛 · [个人队伍WP-长城杯半决赛-第三届.md][ccb3f]

- **题目例子**：`preview.php` 的 `basePath` 与 `f` 拼接可穿越。

- **解题例子**：配合头像 SSRF 读 flag。

## JWT

### 典型

#### 算法混淆

##### 错位的签名

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：Apache APISIX 3.16.0 的 `jwt-auth` 插件，登录后可拿到 admin 公钥。

- **解题例子**：用 admin 公钥签 HS256 token 伪造管理员。

- **过程**：
    1. 用 `guest / guest123` 登录，确认网关版本为 APISIX 3.16.0。
    2. 对应 CVE-2026-39999：插件同时信任非对称公钥和 token 头里的 `alg`。
    3. 把 header 的 `alg` 从 `RS256` 改为 `HS256`，用 admin 公钥作为 HMAC 密钥重签。
    4. 把 payload 的 `key/role/sub` 改成 admin，带新 JWT 访问 `/flag`。

#### JWT + 命令注入

##### JS来了

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：审计 `api/crypto/app.js`

- **解题例子**：用测试业务硬编码口令登录，AES 加密 admin 用户名提权后打 NTP 命令注入。

#### 密钥泄露 / 爆破

##### Jwt_password_manager

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：源码泄露 `SECRET_KEY`

- **解题例子**：重新签发 `username=admin` 的 JWT 替换 token。

#### 字段注入

##### [陇剑杯 2021]jwt（问2）

- **出处**：NSSCTF · [个人WP-NSSCTF-2026下.md][nss26c]

- **题目例子**：Wireshark 流量中提取 Cookie 里的 JWT。

- **解题例子**：base64 解 payload 得 id 与 username。

### 变形

#### 密钥泄露 / 爆破

##### 别样的游戏交流论坛2

- **出处**：五象极限 2026 · [个人队伍WP-五象极限-2026.md][wxjx26]

- **题目例子**：登录后 Cookie 是 HS256 JWT，`role=player`。

- **解题例子**：hashcat 爆破出密钥 `123456`，改 `role=admin` 重签，访问 robots 指向的 `/admin/index.php`。

## 信息泄露 / 源码泄露 / 杂项入门

### 典型

#### 源码 / 备份 / Git

##### 查分系统

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：静态查分页把所有成绩写在 JS 数据里。

- **解题例子**：源码直接出现 flag。

##### Web 安全与渗透测试入门指北

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：查看网页源码。

- **解题例子**：HTML 注释里找到第一个 flag。

##### 签到题（PKWCTF 2026）

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：页面“本源”指 HTML 源码。

- **解题例子**：注释里的 Base64 解码即 flag。

##### backup

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：信息泄露题：`backup`（攻防世界）。

- **解题例子**：猜备份名，访问 `index.php.bak` 下载源码。

##### view_source

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：信息泄露题：`view_source`（攻防世界）。

- **解题例子**：右键被禁，`F12` 看源码。

##### gift_F12

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：提示按 F12。

- **解题例子**：开发者工具源码/注释中直接找到 flag。

##### 我Flag呢？

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：页面看似没有 flag。

- **解题例子**：查看源码后在 HTML 注释/前端脚本中发现。

##### Gitttttttt

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：站点暴露 `.git`

- **解题例子**：用工具下载并还原出含 flag 的隐藏文本。

##### [第五空间 2021]WebFTP

- **出处**：NSSCTF · [个人WP-NSSCTF-2026中.md][nss26b]

- **题目例子**：目录扫描发现 `.git`

- **解题例子**：用 GitHack 类工具还原源码找到 flag 或后台凭据。

##### git_leak

- **出处**：ISCTF 2026 · [个人团队-ISCTF-2026.md][is26]

- **题目例子**：拉取未删除的 `.git`

- **解题例子**：用 `git diff` 在历史版本注释中找到 flag。

##### Sensitive_information_leakage

- **出处**：JNUCTF 2026 · [个人队伍WP-JNUCTF-2026-Web安全挑战赛.md][jnu26]

- **题目例子**：HTML 注释找到 `index.php.txt` 下载源码。

- **解题例子**：按源码要求请求。

##### A Dark Room

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：文字游戏页面直接查看 HTML 源码注释。

- **解题例子**：注释写明 FLAG。

##### 一起吃豆豆

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：JS 小游戏源码用 `atob` 包裹 flag。

- **解题例子**：取 base64 段解码。

#### 杂项

##### 奶蛙的博客

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`page?id=1..124` 每页 `span.flag-fragment` 取一字符。

- **解题例子**：拼接为 `H4sI` 开头的 Base64(gzip)。

##### cookie

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：首页 Cookie 提示 `look-here=cookie.php`

- **解题例子**：访问即得 flag。

##### ics-06

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`index.php?id=` 逐个遍历。

- **解题例子**：试到 2333 回显 flag。

##### weak_auth

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：信息泄露题：`weak_auth`（攻防世界）。

- **解题例子**：无验证码，弱口令 `admin/123456` 登录。

##### [NCTF 2018]签到题

- **出处**：NSSCTF · [个人WP-NSSCTF-2026下.md][nss26c]

- **题目例子**：开发者工具 Network 查看首页响应。

- **解题例子**：flag 直接出现在 HTTP 响应报文。

#### 前端 / JS / 注释

##### 4048

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：数字合成小游戏不必刷分。

- **解题例子**：直接看 `game.js` 里十六进制字节数组解码。

##### disabled_button

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：提交按钮 `disabled`

- **解题例子**：F12 删除属性后点击。

##### 神秘的手镯

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：页面 JS 阻止粘贴超长密钥。

- **解题例子**：审 `shouzhuo.js` 删除监听器后粘贴提交。

##### 前端小游戏

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：信息泄露题：`前端小游戏`（QuestionCTF 2025）。

- **解题例子**：小游戏 JS 中 `score<0` 才发 flag 且由 `atob` 硬编码，解码或改包。

#### 目录 / 接口

##### robots

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：信息泄露题：`robots`（攻防世界）。

- **解题例子**：`robots.txt` 发现 `f1ag_1s_h3re.php`。

##### Training-WWW-Robots

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：信息泄露题：`Training-WWW-Robots`（攻防世界）。

- **解题例子**：`robots.txt` 中 `Disallow` 的 `/fl0g.php`。

##### multi-headach3

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：首页提示 ROBOTS。

- **解题例子**：`robots.txt` 得 `hidden.php`，BP 抓包绕过跳转读 flag。

##### flagReader

- **出处**：FurryCTF 2025 校联 · [个人团队WP-FurryCTF-2025校联新神赛.md][furry25x]

- **题目例子**：flag 被拆到 `/api/flag/char/1~480` 单字符路由。

- **解题例子**：脚本遍历拼接后做两次 base16 解码。

##### only_real

- **出处**：PolarisCTF 2026 · [个人队伍WP-PolarisCTF-2026招新赛.md][polaris26]

- **题目例子**：dirsearch 全字典扫出 `Dockerfile`、`flag.php`

- **解题例子**：直接访问真 flag。

##### 初识金曦玄轨

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：首页提示访问 `/golden_trail`

- **解题例子**：响应头 `x-jinxi-secret` 直接读到 flag。

### 变形

#### 源码 / 备份 / Git

##### 归途

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：从 Console、源码、请求头、Cookie、login 收集 7 个 Key 解码。

- **解题例子**：再扫 `robots`。

##### mio空间

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：dirsearch 扫到 `www.zip` 泄出源码与 `字典.txt`

- **解题例子**：爆破密码后登录后台。

##### 仓库中的圈套

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：`.git` 被 WAF。

- **解题例子**：URL 编码 + Unicode 变量名绕过，下载 `secret.php` 后借不可见字符还原变量名。

##### 签到题～

- **出处**：JNUCTF 2026 · [个人队伍WP-JNUCTF-2026-Web安全挑战赛.md][jnu26]

- **题目例子**：信息泄露题：`签到题～`（JNUCTF 2026）。

- **解题例子**：首页源码发现 `/checkin?token=get-flag` 注释提示，直接访问。

##### 神秘的手镯_revenge

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：源码删除但留有 `wanyanzhou.txt.bak`

- **解题例子**：访问备份取密钥后循环提交 500 次。

##### PHP2

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`index.phps` 泄露源码。

- **解题例子**：`%2561dmin` 使 `urldecode` 后等于 admin 绕 `===`。

#### 目录 / 接口

##### 元素属性

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：`robots.txt` 指向 `robotx.txt` 拿弱口令。

- **解题例子**：登录后改按钮 `disabled` 属性直接调文件接口。

##### PKW学院

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：遍历 `/api/v1` 接口列表。

- **解题例子**：`admin/env` 未鉴权，直接读 `APP_SECRET`。

##### 王的体检报告

- **出处**：ISCTF 2026 · [个人团队-ISCTF-2026.md][is26]

- **题目例子**：顺 `robots.txt` 找体检接口。

- **解题例子**：改 POST 带 UA 与 Referer 拿凭证访问预览路由。

##### baby_web

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：首页 302 跳 `1.php`

- **解题例子**：抓包发现响应头 `FLAG` 字段。

#### 杂项

##### 25时晓山瑞希生日会

- **出处**：ISCTF 2024 复现 · [个人队伍WP-ISCTF-2024.md][is24r]

- **题目例子**：信息泄露题：`25时晓山瑞希生日会`（ISCTF 2024 复现）。

- **解题例子**：伪造 `User-Agent`、`X-Forwarded-For` 与 `Date` 同时满足条件。

##### 奶蛙的服务器

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：SSH `repair` 账号改 `service.ini`、启动 PHP-FPM、`ssh -L` 转发。

- **解题例子**：`login.php` 硬编码 `chocolate9`。

## HTTP 协议 / 请求头 / 请求方法

### 典型

#### 请求头伪造

##### 一切的开始

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：Go 服务多步校验。

- **解题例子**：逐次补 GET `aaa`、POST `bbb`、Cookie、`X-Forwarded-For`、`Referer`、JSON `web=flag`。

##### from_http

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：按提示用 BP 逐步改写请求头。

- **解题例子**：直至服务端返回 flag。

##### xff_referer

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：HTTP 协议题：`xff_referer`（攻防世界）。

- **解题例子**：伪造 `X-Forwarded-For: 123.123.123.123`、`Referer: google`。

##### HTTP 是什么呀

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：逐项构造 GET/POST/Cookie/UA/Referer/XFF。

- **解题例子**：含 `we1c%00me` 截断参数。

##### probe

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：HTTP 协议题：`probe`（PKWCTF 2026）。

- **解题例子**：按提示依次改用 PUT、带 Cookie 身份与 `X-Pkw-Auth` 头访问 `/probe`。

##### 金曦破禁与七绝傀儡阵

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：HTTP 协议题：`金曦破禁与七绝傀儡阵`（MoeCTF 2025）。

- **解题例子**：七重关卡依次伪造 XFF/Client-IP、Cookie、Referer 并用 PUT 提交中文体。

##### 保卫玉米

- **出处**：极客大挑战 2026 · [个人队伍WP-极客大挑战-2026.md][geek26]

- **题目例子**：传 `name=cornguard`、POST `action=join`、UA 改为 `Corn Terminal`

- **解题例子**：再向 `/api/fire` 提交超大 damage。

#### 请求方法

##### get_post

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：先 GET `a=1`

- **解题例子**：再 POST `b=2`。

##### 问剑石！篡天改命！

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：前端仅 GET 提交天赋。

- **解题例子**：改发 POST JSON `{"manifestation":"none"}`。

#### HTTP 基础

##### Do_you_know_http

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：HTTP 协议题：`Do_you_know_http`（NSSCTF）。

- **解题例子**：按提示修改 User-Agent 伪装指定浏览器访问。

##### 你只能用本地地址和我联系哦～

- **出处**：JNUCTF 2026 · [个人队伍WP-JNUCTF-2026-Web安全挑战赛.md][jnu26]

- **题目例子**：HTTP 协议题：`你只能用本地地址和我联系哦～`（JNUCTF 2026）。

- **解题例子**：仅本地访问，添加 `X-Forwarded-For: 127.0.0.1` 后回显 flag。

##### 阿基里斯追乌龟

- **出处**：极客大挑战 第十六届 · [个人WP-极客大挑战-第十六届.md][geek16]

- **题目例子**：读 `index.js` 的 `encryptData`

- **解题例子**：构造 `achillesPos` 不小于 `tortoisePos` 的加密请求绕过精度判断。

## PHP 弱类型 / 语言特性

### 典型

#### md5 绕过

##### easyphp

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：PHP 弱类型题：`easyphp`（攻防世界）。

- **解题例子**：依次满足 `intval(a)>6000000` 且长度≤3、爆破 md5 后 6 位、json 嵌套数组绕过 `array_search`。

##### md5绕过欸

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：弱比较 md5 校验。

- **解题例子**：数组参数让 `md5()` 返回 null。

##### 为你写诗

- **出处**：JNUCTF 2026 · [个人队伍WP-JNUCTF-2026-Web安全挑战赛.md][jnu26]

- **题目例子**：`v1[]` 与 `v2[]` 使 md5 返回 null 判等。

- **解题例子**：`v3[]` 令 `strcmp` 返回 0。

##### easy_md5

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：要求两参数不同但 md5 相同。

- **解题例子**：用数组传参让 `md5()` 返回 null。

##### secret of php

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：审计整型转换条件与 md5 严格相等判断。

- **解题例子**：用数组或碰撞绕过。

##### SafePassword

- **出处**：CTFShow 2026 · [个人WP-CS-2026元旦跨年欢乐赛.md][cs26]

- **题目例子**：源码用 `==` 松散比较 md5 与错误码常量。

- **解题例子**：找 md5 前缀为 2025 的串。

#### 弱类型基础

##### simple_php

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`a="0"` 同时满足 `a==0` 与为真。

- **解题例子**：`b=1235a` 非数字却大于 1234。

##### 宇宙的中心是php

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：要求十进制不等于 47 而其他进制等于 47。

- **解题例子**：提交 `0x2f`。

#### intval / 比较

##### web2

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：PHP 弱类型题：`web2`（攻防世界）。

- **解题例子**：按 `strrev`、`ord+1`、`base64`、`str_rot13` 的逆序写解密脚本还原 flag。

##### jicao

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：按源码构造 POST `id` 与 GET `json`

- **解题例子**：利用解码结果弱比较通过校验。

### 变形

#### md5 绕过

##### 玩原神玩的

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：`len[]` 数组凑长度过 `sizeof`

- **解题例子**：`m[0]=100%`、`m[1]` 拼接 md5，再爆破 `ord^ii`。

##### 所以你说你懂 MD5?

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：已知 `md5(secret+data)`

- **解题例子**：用 hashpump 做长度扩展伪造新消息通过 session 校验。

##### 小蓝鲨的冒险

- **出处**：ISCTF 2024 复现 · [个人队伍WP-ISCTF-2024.md][is24r]

- **题目例子**：`parse_str` 覆写数组过 md5 弱比较。

- **解题例子**：`num` 用 `03750` 过 `intval`，再 case 穿透包含 flag。

##### 灵蛛探穴与阴阳双生符

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：`robots.txt` 指向 `flag.php`

- **解题例子**：用 QNKCDZO 与 240610708 的 md5 弱比较。

##### 小虎鲸大冒险

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：篡改 `ticket=0`、`depth=9999`

- **解题例子**：并爆破 md5 为 `0e` 开头的 `song` 值。

#### intval / 比较

##### 1z_php（BaseCTF 2024）

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：十六进制数字串过 `intval` 且无字母。

- **解题例子**：超长串与 `%0a` 绕 `preg_match`，`SplFileObject` 读 `flag.php`。

##### ez_php_jail

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：PHP 弱类型题：`ez_php_jail`（BaseCTF 2024）。

- **解题例子**：eval 前过滤 `a/c/s/\`/$`，把参数 `Jail_by.Happy` 改成数组 `Jail[by.Happy]` 让正则失效再执行 glob。

#### 弱类型基础

##### 神秘商店

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：Rust 商店用全角 `ａ` 绕过注册校验。

- **解题例子**：再让账户金额整数溢出凑够 50 购买 flag。

#### 正则 / 数组

##### Regular Expression

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：GET 参数正则且长度恰为 40。

- **解题例子**：POST 绕竖线过滤且长度大于 77。

## 代码审计 / 逻辑漏洞 / 越权

### 典型

#### 参数污染 / 错位

##### cwp

- **出处**：强网杯 第十届 · [个人团队WP-强网杯-第十届.md][qwb10]

- **题目例子**：bulk 接口两平行数组共用下标。

- **解题例子**：坏 op 使参数错配绕过清洗注入 UNION，再借 hook 重放冒充 staff 写马拿内网面板。

#### 业务逻辑

##### 当零来敲门

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：SSH 登入后用 requests 连发 1~500 接龙。

- **解题例子**：赶在机器人刷 0 前完成。

#### 逻辑基础

##### 关注塔菲谢谢喵~

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：Cookie `voter=guest_X` + `sid`

- **解题例子**：脚本 114514~114713 循环注册/登录/投票，200 票后返回 Base64 flag。

##### 我爱发明

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：激活验收后 20 秒内多线程抓 96 份档案。

- **解题例子**：拼通过片段求 SHA256 提交。

##### 一券难求

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：代码审计题：`一券难求`（PKWCTF 2026）。

- **解题例子**：满减下单处重复提交 `coupon_ids=1` 与 `+1` 让同一张券叠加使用。

##### 数学大师

- **出处**：BaseCTF 2024 · [个人队伍WP-BaseCTF-2024-新生赛.md][base24]

- **题目例子**：页面限时 5 秒四则运算。

- **解题例子**：requests 保持 session 连续提交 50 道答案。

##### [HUBUCTF 2022 新生赛]Calculate

- **出处**：NSSCTF · [个人WP-NSSCTF-2026下.md][nss26c]

- **题目例子**：正则抓取页面算式并 `eval` 求值。

- **解题例子**：保持 Session 3 秒内连答 20 题。

##### OOOOOOAuth

- **出处**：长城杯 第六届 · [个人WP-长城杯-第六届-初赛.md][ccb6]

- **题目例子**：复用合法 state 领新 code。

- **解题例子**：让 `/admin/visit` 机器人把 code 绑给 admin，再回调切换会话。

#### 越权 / 未授权

##### 隐藏留言

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：找到无鉴权 `/api/MGetMessages`

- **解题例子**：配合前端写死的 `message_ids` 读他人私密留言。

##### 教务系统

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：借 `/js/` 目录读到 `teacher.js`

- **解题例子**：用未鉴权 `resetPwd` 重置 T001 密码后越权查档案。

### 变形

#### 逻辑基础

##### 黑市走私（尝试）

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：题目称 flag 被禁止流通需向黑商询问。

- **解题例子**：WP 未给出思路与结果。

##### 代码审计

- **出处**：JNUCTF 2026 特训营 · [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t]

- **题目例子**：第一关 `preg_match('/^w*$/')` + `eval("var_dump($$a);")`；第二关用正则匹配 `id`。

- **解题例子**：传 `diaokong=GLOBAL` 读全局变量，再 `diaokong=flag` 得 `admin_index.php`；第二关构造 `id=diaokongXdkXddkzABCDhuabiii://ABCddkk` 过正则。

- **过程**：
    1. 第一关利用双 `$` 变量覆盖：`?diaokong=GLOBAL` 遍历全局变量。
    2. 继续 `?diaokong=flag` 得到新路由 `admin_index.php`。
    3. 第二关按正则片段拼 `id=diaokongXdkXddkzABCDhuabiii://ABCddkk`。

#### 多阶段 / 提权

##### easy_time

- **出处**：长城杯半决赛 · [个人队伍WP-长城杯半决赛-第三届.md][ccb3f]

- **题目例子**：弱口令爆破进上传后台。

- **解题例子**：构造含 `../` 的恶意压缩包落地文件，再用头像 SSRF 触发。

## Python 沙箱逃逸（pyjail）

### 典型

#### 基础逃逸

##### pyjail-沉鱼

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：表达式沙箱中用 `__subclasses__` 定位 `os._wrap_close`

- **解题例子**：`popen("env")`。

### 变形

#### 基础逃逸

##### 漏风的沙箱

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：AST 节点 + BANNED_MODULES/FUNCTIONS/METHODS 三重拦截。

- **解题例子**：把 `__import__` 赋给变量 `i` 再 `i('os')`。

##### pyjail-落雁

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：子类逃逸链但 `popen` 被拦。

- **解题例子**：改 `"po"+"pen"` 拼接绕过。

##### pyjail-闭月

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：常规 `__subclasses__` 链被限制。

- **解题例子**：变形调用链后仍用 `popen` 读 env。

##### pyjail-回眸

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：输入被 `replace` 破坏。

- **解题例子**：改写双写形式 `__cclasslass__` 链，在 globals 中看到 flag。

##### pyjail1-小栗子的监狱1

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：Python 沙箱逃逸（pyjail）题：`pyjail1-小栗子的监狱1`（PKWCTF 2025）。

- **解题例子**：黑名单沙箱，`subclasses[137]` 取 `os._wrap_close` 再读 globals 执行命令。

#### 过滤 / 黑名单

##### ez_ban_ja1l

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：字符串拼接绕过 `os/exec` 黑名单。

- **解题例子**：`getattr` 取 `__import__`。

##### 3z_ban_jail

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：Python 沙箱逃逸（pyjail）题：`3z_ban_jail`（MoeCTF 2026）。

- **解题例子**：用全角 `ｅｘｅｃ(ｉｎｐｕｔ())` 绕过正则。

##### e2_ban_jail

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：Python 沙箱逃逸（pyjail）题：`e2_ban_jail`（MoeCTF 2026）。

- **解题例子**：禁用数字，用 `chr(True+...)` 拼出 `exec(input())`。

##### pyjail-惊鸿

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：关键字与符号大面积过滤。

- **解题例子**：改用全角字符与八进制转义拼表达式。

##### pyjail2-小栗子的监狱2

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：过滤 `popen`

- **解题例子**：用 `chr(111)` 拼接出 os 与命令。

#### 数字 / 数学约束

##### Three

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：Python 沙箱逃逸（pyjail）题：`Three`（MoeCTF 2026）。

- **解题例子**：构造 `+exec(input()*1)*1` 让每组 `ord%3` 互异且长度整除 3。

##### equals

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：解 `sum(ord)=len²` 填充方程。

- **解题例子**：补 `chr(517)*491` 使等式成立。

#### 无回显

##### 这又是什么函数

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：eval 无回显且前后端参数格式不一致。

- **解题例子**：重写提交方式后用子类链在异常带出 flag。

##### PyChecker（尝试）

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：eval 可执行但无回显。

- **解题例子**：尝试 raise、改视图、外带与时间盲注均未成。

## Node.js / 沙箱

### 典型

#### safer-eval

##### [GKCTF 2020]ez三剑客-easynode

- **出处**：NSSCTF · [个人WP-NSSCTF-2026中.md][nss26b]

- **题目例子**：用 `2147483648` 绕过 delay 限制。

- **解题例子**：借字符串拼接与原型链逃逸 safer-eval 沙盒。

##### ez_python

- **出处**：PolarisCTF 2026 · [个人队伍WP-PolarisCTF-2026招新赛.md][polaris26]

- **题目例子**：原型污染注入 `NODE_OPTIONS`

- **解题例子**：`--experimental-loader` 加载 data URI 模块。

## 前端 / JavaScript

### 典型

#### 反调试

##### ATP代码实验

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：禁用右键 + 反调试死循环。

- **解题例子**：抓包发现 `POST /submit` 直接评测 C 代码，脚本提交参考答案。

#### JS 逆向

##### Break Here

- **出处**：ISCTF 2026 · [个人团队-ISCTF-2026.md][is26]

- **题目例子**：还原首页 obfuscator 混淆 JS。

- **解题例子**：取到两把密钥后解出 flag。

##### [LitCTF 2023]导弹迷踪

- **出处**：NSSCTF · [个人WP-NSSCTF-2026中.md][nss26b]

- **题目例子**：前端题：`[LitCTF 2023]导弹迷踪`（NSSCTF）。

- **解题例子**：六关小游戏的 flag 硬编码在 `game.js` 的 FINISH 分支，直接读源码。

#### 前端校验

##### 别笑，你也过不了第二关

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：前端题：`别笑，你也过不了第二关`（NewStar 2025）。

- **解题例子**：分析前端源码后 console 篡改 `score` 与关卡变量通关。

##### 搞点哦润吉吃吃橘

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：后端公式算 token。

- **解题例子**：普通 Number 精度丢失，改用 BigInt 计算。

##### Moe笑传之猜猜爆

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：猜数字答案在 `main.js` 随机生成。

- **解题例子**：控制台直接请求 `/flag` 或改值。

## 中间件 / CVE / 环境特性

### 典型

#### Shiro

##### web5-Shiro

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：登录包带 `rememberMe`

- **解题例子**：用默认 key `kPH+bIxk5D2deZiIxcaaaA==` 打 Shiro 反序列化。

#### ThinkPHP

##### easy_cms

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：ThinkPHP 5.0.22 `?s=` 兼容模式 RCE。

- **解题例子**：POST 传参加 `strip_tags` 把 `think\app` 拆开绕 WAF。

#### PHP-FPM / CVE

##### [GKCTF 2020]CheckIN

- **出处**：NSSCTF · [个人WP-NSSCTF-2026下.md][nss26c]

- **题目例子**：phpinfo 确认 `disable_functions`

- **解题例子**：用蚁剑插件借 PHP7 GC UAF 执行系统命令。

## XSS / XXE / CSS 注入 / OAuth

### 典型

#### XSS

##### 客服工作台

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：工单内容直出 HTML。

- **解题例子**：注入脚本由 HeadlessChrome 客服访问，同源 `fetch /agent` 外带口令。

#### XXE

##### 纸上谈兵

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：信息登记以 XML 提交。

- **解题例子**：构造 DOCTYPE 外部实体读 `file:///flag`。

##### 天机符阵

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：自定义 XML 实体解析。

- **解题例子**：`SYSTEM` 实体读 `flag.txt` 或 `php://filter` 编码回显。

#### CSS 注入

##### [安洵杯 2019]CSS Game

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：CSS 属性选择器逐字符匹配本地文件并触发外链请求。

- **解题例子**：实现无回显盲注。


---

# Pwn

## 入门 / 交互 / 签到

### 典型

#### 交互

##### Pwn入门指北

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：按指北补全 pwntools 脚本。

- **解题例子**：发送 int 最大值与 secret code 取 flag。

##### Lost Ruins Terminal

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：nc 连远程终端。

- **解题例子**：按指引完成 Linux/ELF 基础问答式认证。

##### pwn1（PKWCTF 2025）

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：连接 nc 服务交互取 flag。

- **解题例子**：题目仅记录连接命令与结果。

##### count

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：pwntools 连接算术答题服务。

- **解题例子**：解析十六进制加法并回送结果连续通关。

##### 勇者救公主（复现）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：nc 交互题只考 gdb 常用指令。

- **解题例子**：按提示逐条输入调试命令推进。

##### pwn's door

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：交互中输入指定数字 7038329 直接获得 shell。

- **解题例子**：再 `cat /flag`。

##### test_your_nc

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：入门题：`test_your_nc`（PCTF 2025）。

- **解题例子**：无漏洞，直接 nc 连上远程服务读 flag。

##### TEST NC

- **出处**：HGAME 2026 · [个人队伍WP-HGAME-2026.md][hgme26]

- **题目例子**：直接 nc 连上题目环境即拿到 shell。

- **解题例子**：`cat` 同目录 flag。

## 栈溢出 - ret2text / ret2win

### 典型

#### 基础后门

##### 走后门

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：`vuln` 读入长度可控。

- **解题例子**：覆盖返回地址跳到 backdoor 拿 shell。

##### EZtext

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：`read` 按自定长度读入。

- **解题例子**：溢出缓冲区覆盖返回地址跳后门。

##### pwnstack

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：覆盖 0xA0 偏移后的返回地址。

- **解题例子**：跳后门 `0x400762` 执行 `cat flag`。

##### forgot

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：邮箱输入处溢出。

- **解题例子**：覆盖返回地址到 `sub_80486CC` 执行 `system("cat ./flag")`。

##### 反应釜开关控制

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：程序先回显 shell 函数地址。

- **解题例子**：`gets` 溢出跳后门。

##### gift_pwn

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：`read` 读 0x64 溢出 16 字节缓冲区。

- **解题例子**：跳到 gift 后门。

##### babystack

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：可控栈溢出 + 后门函数。

- **解题例子**：填充后覆盖返回地址。

##### ezstack

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：栈溢出题：`ezstack`（NSSCTF）。

- **解题例子**：32 位 `read` 溢出 0x48 字节覆盖返回地址跳后门。

##### Voting Machine 1

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：栈溢出题：`Voting Machine 1`（NSSCTF）。

- **解题例子**：`gets` 写入 2 字节缓冲区造成大范围溢出，跳后门。

##### easyoverflow

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：偏移 0x30。

- **解题例子**：填充后覆盖返回地址到后门。

##### R3m4ke?

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：`gets` 溢出 0x20。

- **解题例子**：构造 payload 覆盖返回地址跳 backdoor。

##### 次元囚笼

- **出处**：极客大挑战 第十六届 · [个人WP-极客大挑战-第十六届.md][geek16]

- **题目例子**：`leave` 中 `strcpy` 溢出。

- **解题例子**：`love_me` 写 payload、`abandon_me` 触发，覆盖返回地址到后门。

##### ezzzzz_overflow

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：`scanf` 写入 32 字节缓冲区可溢出。

- **解题例子**：覆盖返回地址到 `0x4011BF`。

##### ezzzzzz_overflow

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：`scanf("%s")` 无长度限制。

- **解题例子**：覆盖返回地址到自带 backdoor。

### 变形

#### 参数检查 / 假后门

##### 三扇门

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`vuln` 的 `read(0, buf, 0x100)` 溢出 16 字节缓冲区，`win(a1,a2,a3)` 要求 273/546/819。

- **解题例子**：直接 ret 到 `win+0x42` 跳过 `cmp` 检查。

- **过程**：
    1. `checksec`：No canary、No PIE、NX enabled。
    2. 算偏移：`buf` 到返回地址 16 字节 + 8 字节 rbp。
    3. 不传参，直接返回到 `win+0x42`（`lea rdi, command` 处），跳过三处 `cmp`。

##### overFlow

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：题目给的 `0x401234` 是假后门。

- **解题例子**：改用真后门 `0x401200`。

#### 基础后门

##### 亦步亦趋

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：先覆盖相邻局部变量 `v2=0xdeadbeef` 过 level1。

- **解题例子**：再 `gets` 溢出 ret win。

##### omg电台出问题了

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：长度前缀 `memcpy` 覆盖栈上函数指针。

- **解题例子**：指向 `repair_complete`。

##### 校庆抽奖后台

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：程序打印 canary 与 `award_jackpot` 地址。

- **解题例子**：溢出覆盖返回地址跳后门。

##### Pwn 1: Easy

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：先答 64-bit/no 进入漏洞函数。

- **解题例子**：`read` 溢出后覆盖返回地址跳 backdoor。

##### Pwn 2: Dilemma

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：`read(0,buf,0x100)` 溢出。

- **解题例子**：直接覆盖返回地址到 `system("/bin/sh")` 后门。

##### pwn2

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：栈溢出题：`pwn2`（PKWCTF 2025）。

- **解题例子**：`gets` 溢出把局部变量 `v2` 覆盖成 `0xdeadbeef` 进入 win。

##### Light Forest

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：栈溢出题：`Light Forest`（PKWCTF 2026）。

- **解题例子**：定位栈溢出偏移后直接返回到程序内后门/系统调用链。

##### 小虎鲸餐厅3

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：输入 `0x100` 让 8 位无符号校验通过却按 int 长度读入。

- **解题例子**：溢出返回到 serve。

##### 危险的 gets（复现）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：`gets` 栈溢出。

- **解题例子**：64+8 垃圾数据覆盖返回地址跳 `0x4011BE`。

##### stackoverflow（QuestionCTF 2025）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：溢出 `tmp_buf1`

- **解题例子**：`pop rdi` 传 `/bin/sh` 调 `system`。

##### 网络波动

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：无 PIE 无 Canary。

- **解题例子**：先覆盖校验变量为 `kale` 并用 `\x00` 截断 `strstr`，再 `read` 溢出 ret2win。

##### Floater Calculator

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：记事本 `read` 长度由 `v5/v4` 商决定。

- **解题例子**：令 `v4` 极小使长度暴涨后溢出。

##### F1 player

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：栈溢出题：`F1 player`（XSWCTF 2026 初赛）。

- **解题例子**：反复训练刷高 `speed` 使 `read(speed/100)` 溢出小 buf。

##### roprop（XSWCTF 2026 热身）

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：程序 gift 先给 `/bin/sh` 地址。

- **解题例子**：再拼 `pop rdi;ret + system@plt`。

##### Sur prize

- **出处**：UniCTF 2026 · [个人团队WP-UniCTF-2026.md][unictf26]

- **题目例子**：`gets` 溢出但栈布局混乱。

- **解题例子**：用 `pop rbp` 与 `mov rbp→rdi` gadget 传参调 cat 后门。

##### Mission Cipher Text

- **出处**：极客大挑战 第十六届 · [个人WP-极客大挑战-第十六届.md][geek16]

- **题目例子**：输入 2 进入 `submit_feedback` 触发 `read` 溢出。

- **解题例子**：ret2 后门并把输出重定向到 stderr。

#### 多阶段 / 特殊

##### PWN_CTF

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：负数绕长度校验。

- **解题例子**：挑战三用 fmt 泄 canary 后栈溢出 ret2backdoor。

## ret2libc

### 典型

#### 基础

##### Hello-World01

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：先泄露 printf 地址算 libc 基址。

- **解题例子**：再溢出调 `system("/bin/sh")`。

##### 认识libc

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：64 位栈溢出无后门。

- **解题例子**：用 libc 的 `pop rdi;ret` 拼 ROP 调 `system`。

##### Pikachu

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：add/edit 存在栈溢出。

- **解题例子**：ROP 泄露 puts 实际地址算基址后 ret2libc。

##### LilCTF 签到

- **出处**：LilCTF 2025 · [个人队伍WP-LilCTF-2025.md][lil25]

- **题目例子**：`read` 溢出 112 字节缓冲区。

- **解题例子**：泄露 puts/read GOT 定位 libc 后 ret2libc。

##### [HNCTF 2022 WEEK2]ret2libc

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：ret2libc题：`[HNCTF 2022 WEEK2]ret2libc`（NSSCTF）。

- **解题例子**：无保护 64 位程序泄露 puts/read GOT 定位 libc 后 ROP。

#### 二次 / 多阶段

##### easy_ret2libc

- **出处**：鲲鹏杯 2026 · [个人队伍WP-鲲鹏杯-2026.md][kp26]

- **题目例子**：32 字节缓冲区溢出泄露 puts GOT 求 libc。

- **解题例子**：二次溢出调 system。

##### pwn-100

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：read 200 字节限制下的 64 位栈溢出。

- **解题例子**：泄露 puts 后二次 ROP。

##### 金丝雀的诱惑（复现）

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：两次 read 溢出。

- **解题例子**：先泄 canary 与 libc 基址，再二次溢出 ret2libc。

### 变形

#### 泄露受限

##### 保持沉默

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`vuln` 第一次进入时 `close(1)`，标准输出被关，常规泄露收不到回显。

- **解题例子**：先 ret 到 put 解锁 `dup2(2,1)`，再 `puts@got` 泄 libc。

- **过程**：
    1. 先 ret 到 `put(0xdeadbeef, 38183)`，让程序执行 `dup2(2, 1)` 重新解锁输出。
    2. 用 `puts@plt` 泄 `puts@got` / `read@got`，再用 LibcSearcher 匹配 libc。
    3. 二次溢出构造 ret2libc，调用 `system("/bin/sh")`。

##### [LitCTF 2023]狠狠的溢出涅~

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：read 长度校验用 `\x00` 截断骗过。

- **解题例子**：再打 ret2libc。

#### 二次 / 多阶段

##### 跳一跳？

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`vuln` 先 `readn(0, &global_buf, 512)`，再 `readn(0, v1, 32)`；`v1` 只有 16 字节。

- **解题例子**：`readn` 第一次把完整 ROP 链灌 `global_buf`，`leave_ret` 迁移。

- **过程**：
    1. 第一次输入把完整 ROP 链写进 `global_buf`。
    2. 第二次前 16 字节放 `p64(global_buf - 8) + p64(leave_ret)`。
    3. `leave; ret` 后 `rsp` 迁到 `global_buf`，继续执行 ROP。

##### easylibc

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：程序打印 `read@plt` 泄 PIE。

- **解题例子**：回 `_start` 二次溢出 leak 真实 read。

#### 基础

##### Withered Tree

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：printf 泄 canary。

- **解题例子**：`read` 溢出拼 ROP，NX 下走 ret2libc/system。

##### Silent Ruins

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：预期泄露 libc 后 ret2libc。

- **解题例子**：作者另有忘删后门可直通。

##### 小虎鲸餐厅2

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：用已泄露 `stdout@got` 算 libc_base。

- **解题例子**：短溢出下把 ROP 写到别处再栈迁移并注意对齐。

##### pwn1（攻防世界）

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：Full RELRO。

- **解题例子**：菜单 `read` 溢出，借 puts 泄 canary 与 puts/read 地址后 getshell。

##### roprop（XSWCTF 2025 初赛）

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：用 printf 泄露的 gift 地址减偏移得 PIE 基址。

- **解题例子**：再 `pop rdi + /bin/sh + system`。

##### [SWPUCTF 2025 秋季新生赛]__libc_csu_init()

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：`\x00` 让 strlen 提前结束绕过 0x50 限制。

- **解题例子**：泄 libc 后 ret2libc。

#### libc 版本

##### pwn-200

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`write` 泄 GOT。

- **解题例子**：LibcSearcher 无匹配后改用 DynELF 解析 system。

##### [BJDCTF 2020]babyrop

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：无后门无 system 无字符串。

- **解题例子**：泄露地址后按偏移猜远端 libc 版本。

## 格式化字符串

### 典型

#### 任意写 / GOT

##### 这怎么可以作为名字啊！

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：第一次 `printf("/bin/sh;%43$p")` 泄 libc。

- **解题例子**：第二次 `fmtstr_payload` 改 `puts@got` 为 system。

##### babyfmt

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：定位 backdoor 栈偏移 10。

- **解题例子**：`fmtstr_payload` 把 printf GOT 改写为 backdoor。

##### fmt&got（复现）

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：格式化字符串题：`fmt&got`（NewStar 2025）。

- **解题例子**：格式化字符串任意写覆写 GOT 为 system，再传命令串。

#### 任意读

##### fmt（MoeCTF 2025）

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：`printf` 直接输出用户输入。

- **解题例子**：用 `%p/%s` 按栈偏移泄露两个随机校验串。

##### 小虎鲸协会 空气

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：单行输入输出。

- **解题例子**：`%p` 确认偏移后循环 `%i$s` 直接把栈上 flag 打出。

##### ez_fmt

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：格式化字符串泄露 canary 与 PIE。

- **解题例子**：覆盖返回地址跳后门。

### 变形

#### 任意写 / GOT

##### rewrite

- **出处**：ISCTF 2026 · [个人团队-ISCTF-2026.md][is26]

- **题目例子**：菜单需恰好 30 字节、1/256 随机门。

- **解题例子**：fmt 泄 libc 并把 strlen 改 system 执行 note。

##### 外卖补贴

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：`preview` 处格式化任意写。

- **解题例子**：把 `publish_hook` 改成 win。

##### fmt_S

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：溢出 atk 改 flag 恢复循环。

- **解题例子**：fmt 泄 command 栈址并改写返回地址调 system。

##### fmt（QuestionCTF 2025）（复现）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：借 printf 无限格式化泄露 Canary 与 PIE。

- **解题例子**：先把 flag 变量改成 0x1234 再溢出。

##### baby_fmt

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：泄露 libc 与栈地址算 printf 返回地址。

- **解题例子**：用 `fmtstr_payload` 改 one_gadget。

##### ffmt

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：第二次输入仅 32 字节。

- **解题例子**：用 `write_size=long` 压缩 payload 改写 `fini_array`。

#### 非栈 fmt

##### show_me

- **出处**：ISCTF 2026 · [个人团队-ISCTF-2026.md][is26]

- **题目例子**：堆上格式化串泄露 PIE 与 libc。

- **解题例子**：再用 `%hn` 逐段改写返回地址。

##### checkin

- **出处**：NCTF 2026 · [个人团队WP-NCTF-2026.md][nctf26]

- **题目例子**：格式串在 `.bss` 而非栈。

- **解题例子**：借残留寄存器改写未来参数槽，两轮分别泄 libc、覆写 printf GOT。

#### 任意读

##### Mary_Morton

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：按第 23 个参数泄露 canary。

- **解题例子**：再栈溢出覆盖返回地址跳后门。

##### 弥达斯之触

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：格式化字符串题：`弥达斯之触`（QuestionCTF 2025）。

- **解题例子**：`printf(buf)` 用 `%7$s` 在 mprotect 置只读前泄露栈上 flag。

##### 刻在栈里的秘密（复现）

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：给出目标指针与栈顶。

- **解题例子**：按 144/8 加寄存器算偏移 24，`%p/%s` 泄露。

#### 组合 / 其他

##### fmt&canary（复现）

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：循环 fmt 用 `%11$p` 泄 canary、`%33$p` 泄 libc。

- **解题例子**：再拼 ret2libc。

##### ezfmt

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：格式化字符串题：`ezfmt`（PCTF 2025）。

- **解题例子**：两个输入点，先 fmt 泄 canary 与 libc，再覆盖 format 内容二次溢出 ROP。

##### [深育杯 2021]find_flag

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：第一处 fmt 按 `0x55` 开头猜 elf 基址、`00` 结尾猜 canary。

- **解题例子**：第二处溢出跳后门。

#### fmt 基础

##### speak（复现）

- **出处**：UniCTF 2026 · [个人团队WP-UniCTF-2026.md][unictf26]

- **题目例子**：保护全开的 fmt。

- **解题例子**：直接 `%92$s` 读环境变量 `FLAG`，属非预期捷径。

## canary 绕过

### 变形

#### 泄露

##### boom

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：`gets` 溢出受 canary 保护。

- **解题例子**：用 ctypes 调同版本 libc 按同一时间种子复算 canary。

##### boom_revenge

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：与 boom 同源保护布局。

- **解题例子**：沿用时间种子推算 canary 后跳后门。

##### guessing game（尝试）

- **出处**：XSWCTF 2025 决赛 · [个人队伍WP-XSWCTF-2025决赛.md][xsw25f]

- **题目例子**：`gets` 溢出但 canary 全随机且 `gets` 只调用一次。

- **解题例子**：尝试覆盖提示地址/ROP 未成功。

#### 爆破

##### ezprotection

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：先溢出泄漏 canary。

- **解题例子**：再爆破 PIE 低半字节并跳 `0x?27D`。

##### funcanary

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：fork 共享 canary。

- **解题例子**：利用只覆盖 `\x00` 不检出逐位爆破 8 字节后 ROP。

#### 自定义

##### 笼中鸟

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`init` 里 `global_canary = time(0) ^ rand()`，`srand(time)` 可预测。

- **解题例子**：泄露后 ctypes 同步容器时间重算。

- **过程**：
    1. 用 `read(0, s, 40)` 过读泄露 canary 低字节（注意 `\x00` 截断）。
    2. ctypes 调同版本 libc，按同一时间种子 `srand/rand` 复算出完整 canary。
    3. 带 canary 构造栈迁移/ROP（原文还利用 `s` 与 `v4` 偏移 0x48 的布局）。

##### Makewish bugmaker

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：`rand` 未播种使 key 恒为 707。

- **解题例子**：先泄 canary 再用 `vuln` 溢出令 rbp 为 0 并铺 backdoor 地址。

## PIE / ASLR / 信息泄露

### 典型

#### 泄露

##### where are my addr

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：程序主动泄露 main 地址。

- **解题例子**：算 PIE 基址后 `gets` 溢出跳后门。

##### ezpie

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：`printf("%p", main)` 泄露基址。

- **解题例子**：加后门偏移后溢出跳转。

##### encoder

- **出处**：XSWCTF 2025 决赛 · [个人队伍WP-XSWCTF-2025决赛.md][xsw25f]

- **题目例子**：用 upper/lower 数组做字符替换。

- **解题例子**：输入越界下标读相邻 flag 全局变量逐字节泄露。

#### 部分覆盖 / 爆破

##### shadow（尝试）

- **出处**：UniCTF 2026 · [个人团队WP-UniCTF-2026.md][unictf26]

- **题目例子**：PIE 且 GOT 不可写。

- **解题例子**：覆盖 rbp 低字节让 printf 打印 GOT 泄 libc，再二次溢出。

## 栈迁移 / pivot

### 典型

#### leave ret

##### ezpivot

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：输入 -1 转 `0xFFFFFFFF` 突破长度限制。

- **解题例子**：把 ROP 链写到 bss 高地址并 pivot。

##### [GKCTF 2021]Checkin

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：溢出仅 8 字节。

- **解题例子**：把 ROP 写入全局变量 `s1` 再 `leave;ret` 迁移。

##### nosystem

- **出处**：FurryCTF 2025 校联 · [个人团队WP-FurryCTF-2025校联新神赛.md][furry25x]

- **题目例子**：无 system 只留 syscall。

- **解题例子**：`pop r14/r15 + mov` 间接传参写 bss，栈迁移执行 ROP。

#### 二次 read

##### baby_rop

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：沙箱禁 execve 改 open/read/write。

- **解题例子**：用 `mov rsi,rdi` 与 `leave ret` 把栈迁到 bss 二次 ROP。

#### 32 位

##### SignIn（FurryCTF 2025 校联）

- **出处**：FurryCTF 2025 校联 · [个人团队WP-FurryCTF-2025校联新神赛.md][furry25x]

- **题目例子**：32 位三次溢出改 ebp 与返回地址。

- **解题例子**：先调 c 初始化 system 再迁栈到堆。

## SROP

### 典型

#### SROP

##### rootersctf_2019_srop

- **出处**：BUUCTF · [个人队伍WP-BUUCTF-2026.md][buu26]

- **题目例子**：SROP 模板题。

- **解题例子**：`pop rax=15` 触发 `rt_sigreturn`，第一帧 read、第二帧 execve。

##### 大道至简

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`vuln` 里 `xor rax,rax` 使 rax=0。

- **解题例子**：先 `pop_rax=15` 让第一次 read 触发 `rt_sigreturn`，第二帧 `rax=59`。

## ret2dlresolve / ret2csu

### 典型

#### ret2dlresolve

##### 偏移的路径

- **出处**：ISCTF 2026 · [个人团队-ISCTF-2026.md][is26]

- **题目例子**：先借调试绕过花指令摸清流程。

- **解题例子**：再 ret2dlresolve 泄 libc 并 open-read-write。

##### 便笺

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：用 poke 任意写改 `link_map` 的 STRTAB/SYMTAB/JMPREL 与 VERSYM。

- **解题例子**：令 `__stack_chk_fail` 首次解析成 system。

#### ret2csu

##### welpwn

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：拷贝遇 `0x00` 截断无法直接布局。

- **解题例子**：改用 `__libc_csu_init` gadget 完成 ret2libc。

## shellcode / ORW / 沙箱

### 典型

#### ORW/seccomp

##### ezpwn01

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：shellcode题：`ezpwn01`（MoeCTF 2026）。

- **解题例子**：用 pwntools `shellcraft` 生成 openat+sendfile shellcode 读 `/flag`。

#### 基础

##### ezshellcode

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：mmap 可写区后用输入控制 mprotect 改可执行。

- **解题例子**：再写 shellcode。

##### shellcode

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：`read` 后程序直接 `jmp rsi`

- **解题例子**：填 `shellcraft.sh()` 拿 shell。

##### shellcode的艺术(尝鲜版)

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：无栈溢出但存在 `jmp rsi`

- **解题例子**：把 shellcode 写入 buf 后跳转。

##### input_function（复现）

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：程序把输入读入可执行 `0x114514` 缓冲区。

- **解题例子**：构造跳转该地址的 shellcode。

##### repeater

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：先把 shellcode 写入全局数组 `byte_202040`

- **解题例子**：再栈溢出覆盖返回地址跳转执行。

##### gift

- **出处**：XSWCTF 2026 决赛 · [个人团队WP-XSWCTF-2026决赛.md][xsw26f]

- **题目例子**：`printf("gift: %p", buf)` 泄露栈地址，`read(0, buf, 0x200)` 溢出 256 字节缓冲区；NX 未启用、栈可执行。

- **解题例子**：在栈上写 `shellcraft.sh()`，填充到 0x100 后覆盖 rbp 和返回地址，跳回 `buf` 执行 shellcode。

- **过程**：
    1. `checksec`：No canary、No PIE、NX unknown、RWX/Executable stack。
    2. 从 `gift: 0x...` 读出 `buf` 的栈地址。
    3. `payload = asm(shellcraft.sh()).ljust(0x100, b'a') + p64(0xdeadbeef) + p64(stack_addr)`。

### 变形

#### 字节过滤

##### ezpwn02

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：shellcode题：`ezpwn02`（MoeCTF 2026）。

- **解题例子**：40 字节内构造不含 `00/0a/20` 与 `/flag` 的 openat-read-write shellcode（seccomp）。

##### 两次回响

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：mmap RWX 只读 9 字节。

- **解题例子**：`xor edx,edx; mov dl,0xff; syscall` 触发第二次 read，再落第二段完整 shellcode。

##### 边缘回声

- **出处**：ISCTF 2026 · [个人团队-ISCTF-2026.md][is26]

- **题目例子**：自定义 magic/opcode 协议触发 RWX 跳转。

- **解题例子**：禁止 `0x80` 以上字节，只用低字节指令拼 `execve("/bin/sh")`。

##### 同志，请你重复一遍

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：seccomp 只放行 open/write。

- **解题例子**：提交过滤后仍有效的 openat+sendfile shellcode。

#### 基础

##### StackOverFlow（XSWCTF 2026 热身）

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：无后门无 libc。

- **解题例子**：`gets` 溢出后跳 `jmp rax` 转入输入区写 execve shellcode。

#### ORW/seccomp

##### 塔菲的漂流瓶

- **出处**：五象极限 2026 · [个人队伍WP-五象极限-2026.md][wxjx26]

- **题目例子**：Full RELRO、No canary、No PIE；seccomp 禁 `execve/execveat`；`printf(format)` + bss 输入 + 0x18 栈溢出。

- **解题例子**：栈迁移泄露 libc_base → 返回 `vuln` 恢复栈 → 连续 ORW 读 `/flag`。

- **过程**：
    1. `printf(&format)` 配合 bss 输入构造栈迁移，泄 `puts@got` 算 libc_base。
    2. 返回 `vuln`，注意连续 ret 还原栈结构，保证 `rsi` 可用于 `read`。
    3. 用 open/read/write 的 ORW 链读 `/flag`。

##### SI

- **出处**：XSWCTF 2026 决赛 · [个人团队WP-XSWCTF-2026决赛.md][xsw26f]

- **题目例子**：`read(0, global, 0x48)` 写 bss，`vuln` 里 `read(0, buf, 0x20)` 小型栈溢出；seccomp 禁 `execve/execveat`。

- **解题例子**：先把泄 `puts@got` 的 ROP 写进 bss，用小型栈溢出 + `leave; ret` 迁移触发；算出 libc_base 后连续迁移执行 open/read/write 读 flag。

- **过程**：
    1. 用 `0x4048E0` 作为 ROP 存放区，先写泄 `puts@got` 的链。
    2. 覆盖 rbp 为 bss 地址附近，`leave; ret` 迁到 bss。
    3. 泄 `puts@got` 算 libc_base，再连续迁移执行 ORW 读同目录 flag。

## 整数溢出 / 变量覆盖 / 逻辑

### 典型

#### 整数溢出

##### 奇妙杂货铺

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：购买数量允许负数。

- **解题例子**：输入 -10000 使余额变为 100100 再买 Flag。

##### ！？数学基础？！

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：整数溢出题：`！？数学基础？！`（0xGame 2026）。

- **解题例子**：nc 后 eval 100 道四则运算。

##### easyeasyeasy

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：`scanf("%d")` 读整数取模当数组下标判空。

- **解题例子**：整数溢出令条件成立直接 `system("/bin/sh")`。

##### INTbug

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：计数器为 `short`

- **解题例子**：脚本连续输入 32768 次使 `v1` 变负。

##### zip-zip

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`n=221`、`e=7` 分解模数解 CDK 换 root。

- **解题例子**：再解压 zip 读 pwn 脚本。

#### 变量覆盖

##### int_overflow

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：`char` 型累加溢出满足判定。

- **解题例子**：再用 buf 溢出覆盖 command 调 backdoor。

### 变形

#### 整数溢出

##### 灯神的愿望

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：愿望数输入 -1 使 unsigned 变 4294967295。

- **解题例子**：超过阈值直接 win。

##### syslock

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：负数下标让写入落在栈上 `i` 自身。

- **解题例子**：再栈溢出接 `pop rdi/rsi/rdx/rax` 执行 execve。

##### key 的大冒险(1)

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：商店未校验金币与装备。

- **解题例子**：反复叠属性后输入 1 通关。

##### 神圣术

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：菜单题可直接按编号调用 syscall。

- **解题例子**：查 `/bin/sh` 地址换算十进制后 execve。

#### 长度校验

##### 百万英镑

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：`cheque_bytes` 返回值被截断绕过长度检查。

- **解题例子**：栈溢出 ret2text。

##### str_check

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：不超 24 字符的串加 `\0` 骗过长度检查。

- **解题例子**：再用 `memcpy` 写满 40 字节。

#### 变量覆盖

##### xdulaker

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：菜单 option2 写 buf。

- **解题例子**：两数组栈偏移重叠可覆盖校验串 `xdulaker`。

##### bird

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：源码 buf 声明 8*8 但实际到 `rbp-70h` 才溢出。

- **解题例子**：利用真实偏移覆盖返回地址。

## 堆

### 典型

#### UAF

##### UAF

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：`del` 后未清空指针形成 UAF。

- **解题例子**：借 index 0 堆块写入 sh 与 `system@plt` 后 show 触发。

##### heap?heap!（复现）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：菜单堆题 UAF。

- **解题例子**：先泄 libc 再用 libc gadget 利用。

### 变形

#### tcache

##### learnheap

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：堆菜单题，目标是 tcache double free 从 0 到 getshell。

- **解题例子**：double free 造 tcache 循环链表并毒化 `__free_hook` 为 system。

- **过程**：
    1. 用 UAF 泄露 libc_base。
    2. Double free 形成 tcache 循环链表。
    3. Tcache poisoning 把 `__free_hook` 写成 `system`。
    4. 释放含 `/bin/sh` 的堆块，触发 `__free_hook` getshell。

##### signin（XSWCTF 2026 热身）

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：堆题：`signin`（XSWCTF 2026 热身）。

- **解题例子**：UAF 泄 libc 后毒化 tcache 把 `__malloc_hook` 改写为 one_gadget。

#### _IO_FILE

##### EZIO

- **出处**：UniCTF 2026 · [个人团队WP-UniCTF-2026.md][unictf26]

- **题目例子**：栈溢出覆盖 FILE 指针。

- **解题例子**：伪造 `_IO_FILE` 与虚表把 `__finish` 改为 getshell。

#### 综合

##### VFS_Stack

- **出处**：NCTF 2026 · [个人团队WP-NCTF-2026.md][nctf26]

- **题目例子**：VFS 软链接漏赋 owner 获得伪造可写文件。

- **解题例子**：改 inode 造任意读写，泄 libc 后覆写 `strcmp@got`。

##### pkwterminal

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：堆题：`pkwterminal`（PKWCTF 2026）。

- **解题例子**：四处单字节漏洞串联：note 越界改 admin 标志、改函数指针 LSB 泄 PIE、解锁 Root task、最后栈溢出 ROP。

## 特殊 / 综合 / 运维

### 典型

#### 其他

##### 偏移的路径（花指令）

- **出处**：ISCTF 2026 · [个人团队-ISCTF-2026.md][is26]

- **题目例子**：花指令混淆、无输出无 backdoor。

- **解题例子**：先调试绕花指令再 ret2dlresolve。

##### 白驹过隙

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：异步线程 `usleep` 期间主线程把 `copy_length` 改成 `0x100` 触发 `memcpy` 栈溢出。

- **解题例子**：成功率极低需重跑。

##### ncncnc

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：分三段突破禁用 `ls/cat` 与空格。

- **解题例子**：用 base64 `h?nt` 与 `cat$IFS?lag`。

##### find it

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：通过 scanf 控制文件名与 fd 序号。

- **解题例子**：打开 `/flag` 后按 fd 读取。

##### ez_u64

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：`/dev/urandom` 泄 8 字节 `num`

- **解题例子**：pwntools `u64` 还原后输入即 getshell。

##### randomlock

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：按 seed 生成 `rand()%10000`

- **解题例子**：用 gdb 或 python 复算 seed。

##### dice_game

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：`read` 溢出把 `srand` 种子覆盖为固定值。

- **解题例子**：借本地 libc 同步预测连赢 50 局。

##### monkey

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：连接后进入 JS 交互解释器。

- **解题例子**：直接 `os.system("cat flag")`。

##### warmup

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：特殊题：`warmup`（攻防世界）。

- **解题例子**：无附件盲打，题目给后门地址，循环递增填充长度爆破偏移。

##### stack2

- **出处**：攻防世界 · [个人WP-攻防世界-2026上.md][xctf26]

- **题目例子**：计算器 change 功能数组越界任意改写栈。

- **解题例子**：绕过 canary 后构造 ret2libc。

##### a_strange_rop（尝试）

- **出处**：XSWCTF 2025 决赛 · [个人队伍WP-XSWCTF-2025决赛.md][xsw25f]

- **题目例子**：答对 9 组进入 win 但 system 参数无意义。

- **解题例子**：尝试改写 command 指针失败。

##### XS Club

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：printf 泄 libc。

- **解题例子**：借 open/read/strcmp 逐字节盲注 flag。

##### 简单的pwn（尝试）

- **出处**：UniCTF 2026 · [个人团队WP-UniCTF-2026.md][unictf26]

- **题目例子**：提供地址泄露与任意地址写。

- **解题例子**：目标劫持 exit 调用链为 one_gadget。

#### VM / VFS

##### ez_pwn（VM）

- **出处**：ISCTF 2026 · [个人团队-ISCTF-2026.md][is26]

- **题目例子**：逆向自定义 VM 的 S 盒、流密钥与置换。

- **解题例子**：从目标态倒推 16 字节密钥。

#### 竞争

##### No vuln（复现）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：特殊题：`No vuln`（QuestionCTF 2025）。

- **解题例子**：看似无漏洞，实际开多条连接并发触发条件竞争。

#### 命令注入 / 运维

##### inject

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：`snprintf` 拼 ping 命令形成注入。

- **解题例子**：换行拼接 `cat flag` 并以 `#` 注释。


---

# Reverse

## 入门 / 静态分析 / 字符串

### 典型

#### 字符串

##### signin（0xGame 2026）

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：入门题：`signin`（0xGame 2026）。

- **解题例子**：IDA 打开后 `Shift+F12` 字符串窗口直接看到 `.rdata` 里的 flag。

##### 逆向工程入门指北

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：用 IDA 打开 `chall1`

- **解题例子**：字符串窗口直接定位 `strcpy` 的 flag。

##### Hello, Strings!

- **出处**：鲲鹏杯 2026 · [个人队伍WP-鲲鹏杯-2026.md][kp26]

- **题目例子**：入门题：`Hello, Strings!`（鲲鹏杯 2026）。

- **解题例子**：IDA 打开附件在 `.rdata` 段看到被拆开的 flag 字符串，手动补花括号。

##### 猜数字（FurryCTF 2025 热身）

- **出处**：FurryCTF 2025 热身 · [个人团队WP-FurryCTF-2025热身赛.md][furry25w]

- **题目例子**：IDA `Shift+F12` 查看 Strings。

- **解题例子**：直接找到硬编码 flag。

##### 澳门新葡京

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：恶意样本无需深挖逻辑。

- **解题例子**：直接在 `.rdata` 段搜到明文 PKWCTF 字符串。

## 异或 / 编码 / 简单算法

### 典型

#### 基础

##### bbxor

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：反编译确认输入与 `0x66` 异或等于 cipher。

- **解题例子**：脚本解密 36 字节。

##### Assembly

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：读 x86-64 汇编判断分支。

- **解题例子**：对 `byte_404020` 逐字节 xor `0x42`。

##### intro

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：异或题：`intro`（XSWCTF 2026 初赛）。

- **解题例子**：输入与固定串 `aHjpjxwdq` 异或后比对密文。

##### CQのxor

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：逆向异或校验逻辑。

- **解题例子**：按源码规则逐字节还原输入。

##### gogogo！出发咯

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：Go 程序反编译量大。

- **解题例子**：直接抓 `xorCheck` 小函数用异或 key 还原数组。

##### ezzzz_math

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：异或题：`ezzzz_math`（ISCTF 2025）。

- **解题例子**：程序对 23 位输入逐位异或 `0x0C` 后校验，逆推比较表。

#### 多字节 / 索引

##### ezxor

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：逆向简单异或程序找出密钥与密文。

- **解题例子**：逐字节异或还原。

##### X0r

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：明文、索引与密文共同参与异或。

- **解题例子**：按索引暴力遍历可打印字符比对密文。

#### Base / 编码

##### ez_upx

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`upx -d` 脱壳后 `sub_401550` 对 29 字符循环 XOR `vivo50`

- **解题例子**：再 Base64 解码。

### 变形

#### 基础

##### 脚本小子tk

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：非原生 UPX 而是衍生壳。

- **解题例子**：先判断并脱壳，再进 IDA 看明文 flag。

##### easyre

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：判断为 UPX 加壳。

- **解题例子**：`upx -d` 脱壳后在 strings 与函数中拼出两段十六进制 flag。

##### C4

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：判断 `C4.exe` 其实是 pyc 直接反编译。

- **解题例子**：按源码加密逻辑逆向。

##### MysteriousStream

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：程序读 `payload.dat` 做 RC4 与异或后输出。

- **解题例子**：直接运行挑战程序即得明文。

#### Base / 编码

##### Ultra Potato Xplosion

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：`upx -d` 脱壳后分析校验逻辑。

- **解题例子**：把内嵌 Base58 字符串解码。

##### base

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：异或题：`base`（QuestionCTF 2025）。

- **解题例子**：程序接收自定义 base64 字母表并对明文做 base58 与自定义 base64，写解码脚本。

##### 蛇口夺食

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：给 `snake` 补 `.pyc` 后缀反编译。

- **解题例子**：源码中参与比较的 Base64 串解码。

##### ezCalculate

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：类名函数名混淆。

- **解题例子**：`Shift+F12` 查字符串定位真正主逻辑，逆自定义编码。

## TEA / XTEA / RC4 / DES / AES

### 典型

#### RC4

##### 反方向的RC4

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：定位硬编码密文与密钥。

- **解题例子**：复现 RC4 KSA/PRGA 生成密钥流异或。

##### rc4

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：识别修改版 RC4。

- **解题例子**：取出密钥 `ohhhRC4` 与硬编码密文解密。

##### babyre

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：伪代码高度混淆的魔改 RC4。

- **解题例子**：逆向位运算还原密钥流。

##### ezpy

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：修补 pyc 魔术数后用 pycdc 反编译。

- **解题例子**：再逆 IDA 分析 `mypy.pyd` 里的 RC4。

##### sm.......................c？？

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：逆 `smc_flip_stage` 逐字节异或还原 keygen。

- **解题例子**：ctypes 调用得密钥再解 RC4 变种。

#### XTEA / 魔改

##### 请你喝茶

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：输入固定 32 字节，前 16 字节走 `check_tea_part`，后 16 字节走 `check_xtea_part`。

- **解题例子**：补全 `tea6solve.c` 解密 32 字节输入。

- **过程**：
    1. 逆 TEA：32 轮、固定 delta，密钥由 `get_tea_key_address` 提供。
    2. 逆 XTEA：注意轮数与密钥，按加密逆运算写 `tea6solve.c`。
    3. 两段都通过后程序输出 `Correct!`。

##### Do you like to drink Tea?

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：改用减法的魔改 TEA。

- **解题例子**：32 轮四组密钥，按逆运算还原。

#### TEA

##### a_cup_of_tea

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：识别 TEA 轮函数。

- **解题例子**：按密钥与密文写 Python 逆运算。

### 变形

#### TEA

##### Guess

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`pyinstxtractor` 解 exe。

- **解题例子**：`game.pyc` `marshal.loads` 拿 `tea_decrypt` 与密文，TEA 解 48 字节。

##### wtf

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：`div.js` 是 JSFuck。

- **解题例子**：控制台运行得到隐藏 key，再逆 `src.js` 的异或与 TEA。

#### RC4

##### ezpy（pyd）

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：TEA题：`ezpy（pyd）`（ISCTF 2025）。

- **解题例子**：pyc 魔术数被改需修复文件头 + pyd 内 RC4。

## 花指令 / 壳 / SMC

### 典型

#### UPX / 壳

##### 糖衣炮弹

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：`upx -d` 脱 PE 壳后进 IDA。

- **解题例子**：硬编码字符串即 flag。

##### 糖衣炮弹2

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：魔改壳头使 `upx -d` 失败。

- **解题例子**：WinHex 看壳结构，x64dbg 断点跳 OEP 手动 dump 并修复导入表。

#### 花指令

##### ez_flower（0xGame 2026）

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：三组垃圾字节依次替换为 NOP/null 再重新 Code。

- **解题例子**：恢复控制流后 XOR `0x80` + 凯撒 +7。

##### ez_flower（XSWCTF 2025 初赛）

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：爆红处按 `d` 转数据消除花指令。

- **解题例子**：F5 后 Base64 解码。

##### ez_flower（XSWCTF 2026 热身）

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：`jnz/jz` 跳到指令中间制造花指令导致 F5 报错。

- **解题例子**：patch 后恢复 `strcmp`。

##### fl0w3r

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：同类 `jz/jnz` 花指令并提示 sp 异常。

- **解题例子**：去掉后还原输入变换。

##### 旧时代的信号

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：16 位 DOS COM 程序。

- **解题例子**：`ror al,3 + sub 7 + sub bh + xor bl`，bl 初值 `0xA7`。

##### 与旧日对话·第一章

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：反汇编 1990 年 DOS com 程序。

- **解题例子**：从逐字符比较逻辑还原校验串。

## Python 逆向

### 典型

#### pyc

##### Pyc

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：Python 逆向题：`Pyc`（QuestionCTF 2025）。

- **解题例子**：WinHex 把 pyc 文件头 `55 00` 改回 `55 0D` 修复后反编译，逆简单加密。

##### PyVault

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：`pyinstxtractor` 拆 exe 再用 pycdc 反编译 pyc。

- **解题例子**：识别 RC4 后套模板解密。

##### ez_pyyy

- **出处**：极客大挑战 第十六届 · [个人WP-极客大挑战-第十六届.md][geek16]

- **题目例子**：pyc 反编译报错。

- **解题例子**：换 magic 匹配 Python 3.8 后反编译，逆位移异或。

## Java / Android / .NET / Go

### 典型

#### Java

##### CO+2FE=

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：`jd-gui` 反编译 `C2.class`

- **解题例子**：按简单替换加密写逆运算。

##### [中等]帮我投喂一下JvavSer先生

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：面向 Java 序列化对象的逆向题。

- **解题例子**：作者仅记录官网 WP 与最终 flag。

#### Android

##### andxroid

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：jadx 反编译 apk。

- **解题例子**：梳理 Base64 加偏移再比较的流程。

##### 奇怪的APP

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：jadx 打开空壳 APK。

- **解题例子**：收集分散片段做 Base64 解码后拼接。

##### jvav

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：反编译 `app-release.apk`

- **解题例子**：顺加密调用链追到 `EncKT`，按逻辑还原。

#### .NET

##### ezCSharp

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：DNSPY 打开程序。

- **解题例子**：在关键行下断点动态运行，读出解密后明文。

## 调试 / 反调试

### 典型

#### 动态调试

##### DEBIG

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：IDA 下断点运行取到中间加密数据 `v5`

- **解题例子**：按偏古典算法逆推。

##### speed

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：程序无输入且 flag 由 `strcat` 拼接。

- **解题例子**：在拼接处下断点读 `Str`。

##### plzdebugme（NewStar 2025）

- **出处**：NewStar 2025 · [个人WP-NewStar-2025.md][ns25]

- **题目例子**：加密逻辑混乱难以静态还原。

- **解题例子**：给 ELF 加执行权限后 IDA 断点动态取内存转 ASCII。

##### 暗号断点

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：静态分析像普通比较。

- **解题例子**：按提示在 gdb 下断点单步，运行时读取真实比较值。

##### 欸？云朵

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`ShowWindow` 显示 flag 后立刻 `Sleep(1) DestroyWindow`

- **解题例子**：在 `Sleep` 下断点截取画面。

##### Trap

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：函数内藏防调试机制导致动静结果不一致。

- **解题例子**：改用纯静态审计还原加密流程。

### 变形

#### 反调试

##### 欸？云朵のrevenge

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：比上一题多 `CheckRemoteDebuggerPresent`

- **解题例子**：在 `call` 处改 RIP 跳过。

#### 动态调试

##### S级任务！追击！呆呆鸟！

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：CheatEngine 反复扫描生命值变化把血量锁定到 10000。

- **解题例子**：通关迷宫取 flag。

## z3 / 约束 / 数学

### 典型

#### 约束

##### z3_solver

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：23 字符满足 `3c[i]+5c[i+1]+7c[i+4]+11c[i+7]=w[i]`

- **解题例子**：z3 约束 ASCII 32~126。

#### 数学 / LCG

##### EzFlag

- **出处**：全国大学生信息安全竞赛 · [个人队伍WP-全国大学生信息安全竞赛-第十九届.md][ciscn19]

- **题目例子**：硬编码口令后逐字节输出校验串但极慢。

- **解题例子**：逆出 24 周期表重写脚本。

##### PlzDebugMe（QuestionCTF 2025）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：IDA 定位 `sub_401697`

- **解题例子**：复现 `seed=123456` 的 LCG 序列与密文异或。

## 游戏 / 迷宫 / WASM / 特殊格式

### 典型

#### WASM

##### moeaze

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：分析 `game.wasm` 导出函数与真实可通行逻辑。

- **解题例子**：用内存快照 BFS 穿陷阱到终点。

##### 大鱼吃小鱼

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：Console 调全局解码函数还原字符串。

- **解题例子**：手工反汇编 wasm 的 `check_key` 逆运算求 Key。

#### DOS / 特殊

##### 小栗子的保险箱

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：WinHex 发现 `.pck` 标识。

- **解题例子**：用 GDRE 提取 GDScript 得异或密钥 `lizi_safe` 后解密。

#### 游戏 / 迷宫

##### babygame（尝试）

- **出处**：全国大学生信息安全竞赛 · [个人队伍WP-全国大学生信息安全竞赛-第十九届.md][ciscn19]

- **题目例子**：逆向类小游戏需达成通关条件才给出 flag。

- **解题例子**：本次仅记录通关结果。

##### 2048_master

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：2048 运行后生成 `layout.dat` 记录棋盘。

- **解题例子**：把某格改成 14 合成 16384 得 flag。


---

# Crypto

## RSA

### 典型

#### 基础 / 分解

##### Loss N-3

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：RSA题：`Loss N-3`（XSWCTF 2025 初赛）。

- **解题例子**：拿到 `n,e,c` 后套 RSA 标准公式求私钥 `d` 直接解密。

##### RSA--梦的起点

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：已知 `n,e,c` 与其中一个因子。

- **解题例子**：求另一素数后解密，可套模板或在线工具。

##### crypto3-失衡的素数结界

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：不均衡素数的 `n`

- **解题例子**：`factorint` 分解后求 `φ` 与 `d`。

##### 最简单rsa

- **出处**：JNUCTF 2026 特训营 · [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t]

- **题目例子**：给 `n,e,c`，`n` 是两个“小”素数的积。

- **解题例子**：用 factordb/yafu 分解 `n`，求 `d` 后 `long_to_bytes` 解密。

#### 共模

##### crypto5-双重加密的陷阱

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：同模数 `n` 下两组 `(e,c)` 共模加密。

- **解题例子**：扩展欧几里得组合恢复明文。

##### TE

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：同模数两组指数加密同一明文。

- **解题例子**：用贝祖组合恢复明文。

##### two Es

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：RSA题：`two Es`（QuestionCTF 2025）。

- **解题例子**：同一模数两组指数加密同一明文，共模攻击。

##### easy_RSA

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：同一明文用 `e1` 与 `e2=p+q` 加密。

- **解题例子**：由 `Φ(N)=N-(p+q)+1` 化简实现共模恢复。

#### 低指数 / Wiener

##### crypto4-三次方的破绽

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：小公钥指数 `e=3` 且明文短。

- **解题例子**：对密文直接开三次方根。

##### Try E

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：`e` 极大且 `d` 偏小。

- **解题例子**：用连分数逼近 `e/N` 做 Wiener 攻击分解 `N`。

##### Ez_RSA

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：超大公钥指数 `e`

- **解题例子**：连分数 Wiener 攻击恢复私钥。

##### 维纳的原理是什么呢

- **出处**：XSWCTF 2026 决赛 · [个人团队WP-XSWCTF-2026决赛.md][xsw26f]

- **题目例子**：`hint = dh^{-1} mod φ(N)^6`，`e=65537`，要求用维纳攻击的变种恢复 `φ(N)`。

- **解题例子**：把维纳的 `e/N` 换成 `hint/N^6` 做连分数逼近，恢复 `φ(N)^6` 后开 6 次方得 `φ(N)`，再分解 `N` 解密。

- **过程**：
    1. 对 `hint / N^6` 做连分数展开，枚举收敛分数。
    2. 用 `(hint*fb - 1) % fa == 0` 找到满足关系的分子/分母，恢复 `phi_k = φ(N)^6`。
    3. 对 `phi_k` 开 6 次方得 `φ(N)`，联立 `p+q = N-φ+1` 解出 `p,q`。
    4. 求 `d` 解密 `c`。

#### 编码 / 特殊

##### RSA永恒花园

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`n` 为 154 位少一位。

- **解题例子**：参考 RSA-155 补最后一位 `7` 得 `p/q`，`latin-1` 解码绕过 ASCII 过滤。

### 变形

#### 相邻 / 共素数

##### crypto4

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：`n` 由相邻素数 `p` 与 `next_prime(p)` 构成。

- **解题例子**：从 `sqrt(n)` 出发用 `prev_prime` 迭代。

##### Loss N-4

- **出处**：XSWCTF 2025 决赛 · [个人队伍WP-XSWCTF-2025决赛.md][xsw25f]

- **题目例子**：已知多组 `e,d`

- **解题例子**：遍历 `k<e` 还原 `phi(n)`，围绕 `sqrt` 尝试 `prev_prime/next_prime`。

##### 更“普通”的RSA

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：Common Prime RSA。

- **解题例子**：利用共素数关系缩小搜索并用 sage 分解 `n`。

##### [强网杯 2024]EasyRSA

- **出处**：NSSCTF · [个人WP-NSSCTF-2026下.md][nss26c]

- **题目例子**：素数按 `2*g*a+1` 构造。

- **解题例子**：用共素数 RSA 的连分数/格方法恢复 `g`。

#### 基础 / 分解

##### baby_next

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：`q` 为 `p` 之后第 114514 个素数。

- **解题例子**：利用 `p<√n<q` 区间遍历求 `q`。

##### Power tower

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：指数为 `pow(2,pow(2,t),n)` 的巨型模幂。

- **解题例子**：用欧拉函数降幂。

##### RSA_P_and_q

- **出处**：JNUCTF 2026 特训营 · [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t]

- **题目例子**：`n` 很大，`p` 为 1024 位、`q` 只有 36 位。

- **解题例子**：遍历/分解小 `q`，求 `d` 解密；与 `最简单rsa` 类似但 `q` 更小。

##### RSA

- **出处**：JNUCTF 2026 特训营 · [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t]

- **题目例子**：与 `RSA_P_and_q` 使用同一组 `n/e/c` 与同一段脚本。

- **解题例子**：同一题重复；按小 `q` 分解后求 `d` 解密。

#### 编码 / 特殊

##### moeSign1n

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：加密 `00||MoeCTF 2026` 绕过明文比对。

- **解题例子**：提交后 `long_to_bytes` 去掉前导零。

##### CaesarCerydra

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：RSA 常规流程解出中间明文。

- **解题例子**：再叠加凯撒移位。

## 对称加密（DES / AES / RC4）

### 典型

#### DES / AES

##### the_KEY_of_DES

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：DES 密钥奇偶校验位不影响加密。

- **解题例子**：提交 `00..` 与 `01..` 两把密钥碰撞。

##### Alice Enc

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：对称加密（DES题：`Alice Enc`（XSWCTF 2025 初赛）。

- **解题例子**：按魔改 AES 轮顺序（先列混合后行移位）逐轮逆推。

#### CBC / ECB

##### ez_DES

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：DES-ECB 密钥只有 3 个随机字符。

- **解题例子**：三循环爆破并按 `moectf{` 前缀筛选。

##### BruteForce

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：密钥取自 x 位素数的取模结果。

- **解题例子**：枚举候选密钥用 AES-ECB 解密。

##### findKey in middle

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：对称加密（DES题：`findKey in middle`（QuestionCTF 2025）。

- **解题例子**：32 位随机 key 拆两半、取 SHA-256 前 16 字节作 AES-ECB 密钥，复现解密。

##### Campus Pass

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：通行证为 base64url 加密串。

- **解题例子**：先置空 username 缩短，再翻转 CBC 密文位把 `is_admin` 改为 1。

##### ez_login

- **出处**：PolarisCTF 2026 · [个人队伍WP-PolarisCTF-2026招新赛.md][polaris26]

- **题目例子**：源码泄露默认 `admin/admin123` 登录。

- **解题例子**：服务端 AES-CBC 签发管理员会话。

#### RC4

##### 小蓝鲨的RC4系统

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：给出 RC4 密文与密钥。

- **解题例子**：利用 RC4 对称性写脚本还原。

## 流密码 / 随机数 / 侧信道

### 典型

#### LCG / PRNG

##### LCG（Stream）

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：63 位 LCG 生成密钥流异或加密。

- **解题例子**：恢复 `m/a/c` 参数后逐块还原。

##### Campus Radio

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：提交全零明文泄出密钥流。

- **解题例子**：再异或 admin 密文还原并回填。

##### Lucky Machine

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：流密码题：`Lucky Machine`（PKWCTF 2026）。

- **解题例子**：由多组 lucky code 联立解出 `y=(ax+c) mod 2^32` 的 `a,c`，预测后续值。

##### Strange Machine

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：服务端用 `random.randbytes` 生成密钥流。

- **解题例子**：借空明文得到密钥流后解密。

##### 线性反馈移位寄存器

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：反馈函数在 GF(2) 上线性且初态公开。

- **解题例子**：按比特建线性方程组恢复密钥流。

##### justXOR

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：流密码题：`justXOR`（MoeCTF 2026）。

- **解题例子**：`a=3a+2` 仿射递推化为快速幂求第 `10^25` 项当密钥异或。

#### 复用 / 侧信道

##### 1391 超市

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：从 `output.txt` 中各候选字节的 `elapsed` 取最大。

- **解题例子**：还原 AES tag 后提交。

## 古典密码

### 典型

#### 凯撒

##### Ez_Caesar

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：加密时字母位移从 2 起逐字符加 3。

- **解题例子**：按递增位移逆推。

##### 凯撒大帝的秘密

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：对 `EZDJAM{...}` 做凯撒移位。

- **解题例子**：工具可爆破全部偏移。

##### 古典密码

- **出处**：JNUCTF 2026 特训营 · [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t]

- **题目例子**：题目给一张“古典密码文字”图片。

- **解题例子**：识图/翻译图片文字，得到 `ENJOYTHEGAME`，即 flag。

#### 维吉尼亚

##### Classic Cipher

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：判定维吉尼亚多表替换。

- **解题例子**：先求密钥 `xswaterdrop` 再解密。

##### 维吉尼亚朋友的来信

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：从 wav 中解出 DeepSound 隐藏文本。

- **解题例子**：以 `KEY` 为密钥维吉尼亚解码并还原映射表。

## 数论 / 离散对数 / 插值

### 典型

#### BSGS

##### ez_BSGS

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：解 `13^x ≡ 114514 mod 1e14+99` 的最小指数。

- **解题例子**：用 BSGS 大步小步。

##### Sum

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：数论题：`Sum`（XSWCTF 2025 初赛）。

- **解题例子**：同余方程组用中国剩余定理拼接求解，脚本遍历数据。

##### Basic Number theory

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：阅读 `main.py` 中的数论运算关系。

- **解题例子**：写脚本逆向运算。

##### crypto2-呆呆鸟的数字灵魂试炼 2

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：同 `φ(n)` 问答但限时 5 秒。

- **解题例子**：脚本无延迟循环应答 10 题。

##### PKWSEC 入职考核机

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：数论题：`PKWSEC 入职考核机`（PKWCTF 2026）。

- **解题例子**：脚本批量解析随机生成的基础密码学题并回传答案。

##### 天使大人

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`.py` 改 `.sage` 运行得哈希值。

- **解题例子**：nc 提交返回带空格的 flag。

##### wsl_Sign1n

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：WSL 用 conda 装 SageMath 10.8。

- **解题例子**：运行题目脚本直接输出 flag。

##### 现代密码学入门指北

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：题目直接泄露 `alice_private`

- **解题例子**：算共享密钥取模 256 后异或。

#### CRT / 拉格朗日

##### Lagrange

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：flag 拆成多项式在多个点的取值。

- **解题例子**：拉格朗日插值恢复系数。

##### PKWSEC 核心密钥室

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：数论题：`PKWSEC 核心密钥室`（PKWCTF 2026）。

- **解题例子**：socket 脚本解析 CRT、RSA 等五类随机题并自动作答。

#### 欧拉 / 交互

##### crypto1-呆呆鸟的数字灵魂试炼 1

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：nc 连续 10 次给 `n` 求 `φ(n)`

- **解题例子**：`galois.euler_phi` 自动应答。

## ECC / ElGamal / 特殊

### 典型

#### ECC

##### [深具传统的ECC之诞生]

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：Sage `EllipticCurve GF(p)`

- **解题例子**：`G.discrete_log(Q)` 因 `n` 平滑因子多自动用 Pohlig-Hellman。

##### Myneighbors

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：ECC题：`Myneighbors`（QuestionCTF 2025）。

- **解题例子**：按 sage 源码与 eprint 论文实现超奇异椭圆曲线同构（SIDH），求隐藏参数。

#### ElGamal

##### baby Elgamal

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：已知 ElGamal 公参与密文。

- **解题例子**：爆破 32 位私钥 `x` 后求 `y^k` 与 `c2` 异或。

##### Crypto入门指北

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：未知随机数 `k` 的 ElGamal 密文。

- **解题例子**：用 `c1^x` 代替 `y^k` 求模逆元。

#### 特殊

##### beyondHex

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：识别 beyondHex 人机语言互转编码规则。

- **解题例子**：借大模型处理误差还原。

##### crypto8

- **出处**：NSSCTF · [个人WP-NSSCTF-2026中.md][nss26b]

- **题目例子**：密文以 `M` 开头符合 UUencode 特征。

- **解题例子**：用 `uudecode` 解码。


---

# Misc

## 编码 / 转换

### 典型

#### Base

##### 欢迎来到CTF的世界！

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：题目给一串 Base64。

- **解题例子**：工具解码即得 flag。

##### ez_BASE

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：编码题：`ez_BASE`（MoeCTF 2026）。

- **解题例子**：纸条内容倒序后做 Base64 解码。

##### ez_BASE_revenge

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：emoji 先按 Base100 还原。

- **解题例子**：再 Base64→Base58→Base32 逐层解。

##### base家族

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：编码题：`base家族`（PKWCTF 2025）。

- **解题例子**：用随波逐流连续解 Base92/85/64/62/58/45/32 共七层。

##### 编码挑战

- **出处**：PKWCTF 2025 · [个人WP-PKWCTF-2025.md][pkw25]

- **题目例子**：编码题：`编码挑战`（PKWCTF 2025）。

- **解题例子**：nc 连上后逐层 Base64 解码服务给出的字符串并回填。

##### Easy_Base

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：每个字符单独 Base64 后打乱。

- **解题例子**：逆序拼回整体解码。

##### ✋😭✋（XSWCTF 2025 初赛）

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：识别 Base100 表情编码。

- **解题例子**：在线工具反复解码多层。

##### ✋😭✋（XSWCTF 2026 热身）

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：编码题：`✋😭✋`（XSWCTF 2026 热身）。

- **解题例子**：满屏 emoji 实为 Base100，逐层解码。

##### 哈基米（XSWCTF 2025 初赛）

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：markdown 文本里提取零宽隐写的 UUID 作 KEY。

- **解题例子**：再用 KEY 多重解码哈基米方言。

##### 哈基米（XSWCTF 2026 热身）

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：从哈基米长文提取零宽字符得到 key 与原文。

- **解题例子**：再用哈基米方言解码站还原。

##### 贝斯饭米粒

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：按每层输出字符特征判断编码。

- **解题例子**：连续解 21 轮 base85/base64/base32/hex。

##### 打好基础

- **出处**：HGAME 2026 · [个人队伍WP-HGAME-2026.md][hgme26]

- **题目例子**：编码题：`打好基础`（HGAME 2026）。

- **解题例子**：表情密文按 Base100/92/91/Ascii85/64/62/58/45/32 九层解码。

##### 不止二维码

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：StegSolve 分层得三张二维码。

- **解题例子**：拼扫码线索、摩斯与 Base 多重解码。

##### 薇薇安的美照

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：WinHex 看图片尾部 base64。

- **解题例子**：解码后按元素周期表符号转 flag。

##### Evan

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：图片中附加 `flag.txt`

- **解题例子**：用 foremost 分离出隐藏文件直接读取。

##### 《关于我穿越到CTF的异世界这档事:序》（复现）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：从 `alphabet.txt` 与 `base8.txt` 入手。

- **解题例子**：先恢复被隐写的字母表 `?CTFmisc` 再用自定义 base8 解码。

##### Tomato

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：文件被小番茄混淆。

- **解题例子**：按混淆规则逆推还原隐藏 flag。

##### Base64

- **出处**：JNUCTF 2026 特训营 · [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t]

- **题目例子**：题目给 `aGVsbG8yMDI1`，提示 Base64。

- **解题例子**：Base64 解码得 `hello2025`，即 flag。

#### 进制 / 摩斯

##### Misc入门指北

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：编码题：`Misc入门指北`（MoeCTF 2026）。

- **解题例子**：把入门指北里的二进制串按 ASCII 分组转换。

##### 黑白之间

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：黑=0、白=1 把十九路棋盘转二进制。

- **解题例子**：每 8 位转 ASCII。

#### 多层 / 乱码

##### ez_锟斤拷????

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：UTF-8 被按 GBK 解读成“锟斤拷”。

- **解题例子**：反向编码再解码还原。

### 变形

#### Base

##### MiscMiscMisc

- **出处**：JNUCTF 2026 特训营 · [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t]

- **题目例子**：给一串 Base64，要求多层解码。

- **解题例子**：连续 Base64 解码后得到 `synt{...}`，再 Rot13 还原 `flag{...}`。

- **过程**：
    1. 连续 Base64 解码，直到出现 `synt{...}`。
    2. 对 `synt{...}` 做 Rot13，得到 `flag{...}`。

## 图片隐写

### 典型

#### PNG 高度 / foremost

##### 小伊卡...不胖...不胖...

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：WinHex 改 IHDR 的 height 字段（`0x500→0xF00`）。

- **解题例子**：恢复被坐扁的图。

##### De-Fusion

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：图片隐写题：`De-Fusion`（PKWCTF 2026）。

- **解题例子**：大体积 PNG 用 foremost 分离出内嵌图片，拼接两段内容。

##### Bite off picture

- **出处**：极客大挑战 第十六届 · [个人WP-极客大挑战-第十六届.md][geek16]

- **题目例子**：010Editor 在压缩包尾部发现倒置 base64 得密码。

- **解题例子**：解压后改图片高度 `0x30→0xFF`。

##### weird_photo

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：图片高度被改小。

- **解题例子**：WinHex 修正 IHDR 高度后显示 flag。

#### LSB

##### ez_LSB

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：图片隐写题：`ez_LSB`（MoeCTF 2026）。

- **解题例子**：从猫猫图最低有效位抽出一串 Base64，解码。

##### 你瞅啥

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：提示“六十八”指向 LSB。

- **解题例子**：提取最低有效位。

#### 零宽 / SilentEye

##### 静谧之眼

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：题名提示 SilentEye。

- **解题例子**：用工具直接解出隐藏文本。

##### 盲盒

- **出处**：FurryCTF 2025 热身 · [个人团队WP-FurryCTF-2025热身赛.md][furry25w]

- **题目例子**：图片隐写题：`盲盒`（FurryCTF 2025 热身）。

- **解题例子**：xlsx 改后缀解出 `sharedStrings.xml`，零宽隐写解码。

### 变形

#### LSB

##### Strange_lsb

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：题目提示“单一色彩是噪音，三原色交织才显现”。

- **解题例子**：RGB 三通道异或后再取最低位，得到二维码。

- **过程**：
    1. 对 RGB 三通道取最低位异或：`(R ^ G ^ B) & 1`。
    2. 用 PIL/numpy 生成 `xorLSB.png`。
    3. 得到二维码，扫码取 flag。

#### PNG 高度 / foremost

##### 文化木的侦探委托(一)

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：改 PNG 高度露出“红1绿0蓝2”。

- **解题例子**：StegSolve RGB 分离在头部找到 flag。

##### The truth of the pixel（尝试）

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：高度隐写与 LSB 均失败。

- **解题例子**：仍在分析像素数据。

##### 认识一下SCNU吧（XSWCTF 2025 初赛）

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：foremost 抠出加密 zip。

- **解题例子**：StegSolve 读 LSB 二维码得明文，bkcrack 已知明文攻击。

##### 认识一下SCNU吧（XSWCTF 2026 热身）

- **出处**：XSWCTF 2026 热身 · [个人团队WP-XSWCTF-2026热身赛.md][xsw26w]

- **题目例子**：校徽图 LSB 扫出提示。

- **解题例子**：foremost 拆出加密 zip，bkcrack 解出。

#### 零宽 / SilentEye

##### 星髓宝盒（尝试）

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：foremost 从 png 分离 zip/jpg/txt。

- **解题例子**：txt 有零宽隐写而 zip 仍需密码，未解出。

##### 正在发动鬼脑

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：零宽 4 符号映射 + 瓦片置换 + SHA256 排序。

- **解题例子**：重建 8×8 图像。

##### 低压危险

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：改后缀解出 zip。

- **解题例子**：8 位数字弱口令，CyberChef 解 GIF 调色板 EzStego。

#### 综合

##### 美丽的风景照（尝试）

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：GIF 逐帧拆分得到字符与二维码。

- **解题例子**：扫出的 flag 是假的，真线索未找到。

## 音频隐写

### 典型

#### DeepSound / 频谱

##### 文化木的侦探委托(四)

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：GRC 文件按采样率还原 wav。

- **解题例子**：Audacity 看频谱识别 DTMF 得压缩密码。

##### 猜数字（XSWCTF 2025 热身）

- **出处**：XSWCTF 2025 热身 · [个人队伍WP-XSWCTF-2025热身赛.md][xsw25w]

- **题目例子**：wav 扔进 Audacity。

- **解题例子**：对照 DTMF 频率表读出 `1596#38952#...`。

##### 戒赌默示录呆呆鸟

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：Audacity 看频谱得摩尔斯密码解压。

- **解题例子**：Wireshark 导出 html 与 png 拼 flag。

#### DTMF / 摩斯

##### S1ng（尝试）

- **出处**：XSWCTF 2025 决赛 · [个人队伍WP-XSWCTF-2025决赛.md][xsw25f]

- **题目例子**：纯文本按句末空格与感叹号提取 Ook 符号串。

- **解题例子**：尝试 Ook 解码未成功。

##### Warspite

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：音频隐写题：`Warspite`（PKWCTF 2026）。

- **解题例子**：各舱室分别用摩尔斯、距离计算与海战史推出 `K7A-F03-N15-G44-PC0`，再替换表解码。

## 压缩包

### 典型

#### 弱口令 / 伪加密

##### 俱乐部之旅(1) - 邀请函

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：`john` 爆破 zip 密码。

- **解题例子**：docx 改 zip 取半段 flag，再从 `core.xml` 的 7 位二进制还原另半。

##### 湖心亭看雪

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：附件有 `test.py` 与 `湖心亭.jpg`，`test.py` 里 `c = a ^ b`，`b = b'blueshark'`。

- **解题例子**：手工补全追加 zip 文件头解压，再用 snow 解隐写。

- **过程**：
    1. 用密文 `53591611155a51405e` 与 `blueshark` 异或，还原出 `15ctf2025`（zip 密码）。
    2. `湖心亭.jpg` 尾部追加了 zip，但 `FF D9` 后缺少 `50 4B 03 04`。
    3. 手工补 zip 文件头，解压后用 `15ctf2025` 解 snow 隐写。

#### 多层 / 软链接

##### 小蓝鲨的千层FLAG（尝试）

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：上千个 AES 加密 zip 嵌套。

- **解题例子**：用 pyzipper 从文件内容提密码循环解压，未跑通。

#### 明文攻击

##### Explosion

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：判定为流密码式加密。

- **解题例子**：用猜测明文 `PKWCTF{I_4m_th3` 做已知明文攻击还原密钥。

##### [cache007]where_is_pwd

- **出处**：NSSCTF · [个人WP-NSSCTF-2026上.md][nss26a]

- **题目例子**：用 WinRAR 5.70 压缩 `hint.txt` 构造已知明文。

- **解题例子**：bkcrack 破解 zip 后再靠 TTF 字体隐写取密码。

## 流量分析

### 典型

#### HTTP

##### ez_traffic

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：Wireshark `File→Export Objects→HTTP` 导出 `secret.zip`

- **解题例子**：内含 Base64。

##### 布豪有黑客(一)

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：Wireshark 分析 pcapng 中 HTTP 回传流量取得压缩密码。

- **解题例子**：导出 `flag.zip`。

##### IIS服务器

- **出处**：FurryCTF 2025 热身 · [个人团队WP-FurryCTF-2025热身赛.md][furry25w]

- **题目例子**：Wireshark 导出 HTTP 对象 `f12g.txt`

- **解题例子**：Base64 解码。

##### HTTP

- **出处**：极客大挑战 第十六届 · [个人WP-极客大挑战-第十六届.md][geek16]

- **题目例子**：提取 `pixel.gif` 请求的 `d` 参数。

- **解题例子**：URL 解码再 base64。

##### 简单日志分析（问2）

- **出处**：NSSCTF · [个人WP-NSSCTF-2026中.md][nss26b]

- **题目例子**：分析 Web 访问日志。

- **解题例子**：从攻击者请求 URI 还原其查看的秘密文件绝对路径。

##### 流量分析

- **出处**：JNUCTF 2026 特训营 · [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t]

- **题目例子**：给出 pcapng 流量包，要求用 Wireshark 找 flag。

- **解题例子**：导出 HTTP 对象 `flag.txt`，内容是 Base64，解码得 flag。

#### 综合

##### EchoesInCache

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：从 `cache.db` 与 pcapng 拼出关键串。

- **解题例子**：取 `echo_key_2026` 对十六进制密文异或。

#### JWT / USB

##### jwt（问2）

- **出处**：NSSCTF · [个人WP-NSSCTF-2026下.md][nss26c]

- **题目例子**：Wireshark 中提取 Cookie 的 JWT。

- **解题例子**：base64 解 payload 得 id 与 username。

## 取证 / 日志 / 病毒 / 运维

### 典型

#### 内存 / 磁盘

##### 取证第一次

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：导入 `what.vmdk` 虚拟硬盘。

- **解题例子**：搜索并读取 `flag.txt`。

##### 运维入门指北

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：按指北在 WSL/Debian 装 LNMP 搭 Typecho。

- **解题例子**：flag 写在文末。

##### 比赛详情【新生专属】

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：提示 flag 藏在平台里。

- **解题例子**：翻初赛首页到底部公告区。

##### 深夜值班室

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：取证题：`深夜值班室`（0xGame 2026）。

- **解题例子**：Minecraft 1.21.11：`ops help → ops login nightowl watch2026 → /ops backup restore --id 7` 得门禁码。

#### Docker / Git

##### Can_you_find_it?

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：`docker history` 发现 `flag.png` 被复制成 `cache_meta.log`

- **解题例子**：导出后补全二维码。

##### 你会git吗？

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：`git status` 发现文件已删未提交。

- **解题例子**：`git show :flag.txt` 取暂存内容。

#### 病毒 / 运维

##### 病毒分析-题目1

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：伪装成 pdf 的 lnk。

- **解题例子**：`msiexec /i ... TRANSFORMS` 手法对应海莲花 APT32。

##### 病毒分析-题目2

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：判断样本为快捷方式。

- **解题例子**：真实全名为规则说明 pdf 文件名加 `.lnk`。

##### 病毒分析-题目3

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：`lessmsi` 提取 msi 属性表。

- **解题例子**：从 `ARPCONTACT` 字段得到伪装厂商。

##### Treasure_island

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：SSH 进 1000 个 chest 循环 cat。

- **解题例子**：`box_622` 指向 `/tmp/flag`，删守护脚本。

### 变形

#### 内存 / 磁盘

##### 你也喜欢win7吗

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：`memory.raw` 用 volatility 取证。

- **解题例子**：再按 2560×1600 调位移把 dump 当灰度图分离出解压密码。

##### SAM（尝试）

- **出处**：FurryCTF 2025 热身 · [个人团队WP-FurryCTF-2025热身赛.md][furry25w]

- **题目例子**：impacket 配合 SYSTEM 文件取 bootkey 导出 NTLM 哈希。

- **解题例子**：掩码 hashcat 爆破，未完成。

##### 只需要nc一下~

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：`cat /flag.txt` 得假 flag。

- **解题例子**：改用 `env` 在环境变量 `FLAG` 取真 flag。

##### Does your nc work？

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：取证题：`Does your nc work？`（NSSCTF）。

- **解题例子**：利用 `ls` 的 `-a/-l/-R` 参数递归查看隐藏目录与文件。

##### easync

- **出处**：NSSCTF · [个人WP-NSSCTF-2025下.md][nss25b]

- **题目例子**：`cat flag` 得假 flag。

- **解题例子**：转查 `gift` 与 `nothing` 目录并拼接两段内容。

#### 日志

##### 布豪有黑客(四)

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：分析 `access.log` 中布尔盲注语句。

- **解题例子**：化简为数学条件还原 flag 每一位。

#### 病毒 / 运维

##### 当 Nginx 不在家

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：SSH 登录后 `nc` 监听 3000。

- **解题例子**：接住服务分块 POST 的 flag 并拼接。

## Office / 文档 / 其他文件

### 典型

#### xlsx / pptx

##### Interesting_ppt

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：pptx 改 zip 解压。

- **解题例子**：`docProps/core.xml` 得 `key=0xGame_2026`，`custom.xml` 密文 Base64 后循环 XOR。

#### docx

##### 空白文档

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：解压 docx 取隐藏 `w:t` 文本。

- **解题例子**：用 `key=office` 异或还原。

##### Office

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：docx 改 zip 解出 `document.xml` 密文与 theme 乱序编码表。

- **解题例子**：还原字母表后解码。

##### 文化木的侦探委托(三)

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：Word 打开 `flag.docx`

- **解题例子**：正文或隐藏文本读出 flag。

## 游戏 / 博弈 / 交互

### 典型

#### 博弈

##### 以撒的出价

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：按 2/3 均值加常数算目标价出价。

- **解题例子**：多局竞拍刷高场均得分。

##### 繁华世界

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：抽奖盒按期望值下注。

- **解题例子**：本地 Python 服务高频请求刷流程。

##### 奥马哈

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：按奥马哈 2+3 组牌规则计算河牌 outs。

- **解题例子**：脚本连打五轮限时对局。

#### 2048 / Minecraft

##### 神之泥肘

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：游戏题：`神之泥肘`（MoeCTF 2026）。

- **解题例子**：对局中逐一遍历走法枚举策略，走到必胜分支。

##### 《关于我穿越到CTF的异世界这档事:Q》

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：不断闯关获得 flag 碎片。

- **解题例子**：拼接后 Base64 解码。

## 签到 / 安全知识 / 环境

### 典型

#### 环境

##### MoeCTF 2026 签到与环境题

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：按 wiki 用 wsrx、nc、ssh 连靶机。

- **解题例子**：跑通 C/Python 与 Linux 基础命令直接取 flag。

#### 签到

##### 欢迎来到练习场！/祝你好运！

- **出处**：MoeCTF 2025 · [个人WP-MoeCTF2025.md][moe25]

- **题目例子**：签到题：`欢迎来到练习场！/祝你好运！`（MoeCTF 2025）。

- **解题例子**：练习场两道引导题仅有平台说明与祝福文字。

##### 新的一年，新的开始

- **出处**：FurryCTF 2025 热身 · [个人团队WP-FurryCTF-2025热身赛.md][furry25w]

- **题目例子**：签到题：`新的一年，新的开始`（FurryCTF 2025 热身）。

- **解题例子**：新年祝福形式的提示直接给出 flag。

##### 签到题（FurryCTF 2025 热身）

- **出处**：FurryCTF 2025 热身 · [个人团队WP-FurryCTF-2025热身赛.md][furry25w]

- **题目例子**：签到题：`签到题`（FurryCTF 2025 热身）。

- **解题例子**：查看题目提示与站点主页源码。

##### 签到（SHCTF 第三届）

- **出处**：SHCTF 第三届 · [个人队伍WP-SHCTF-第三届.md][shctf3]

- **题目例子**：签到题：`签到`（SHCTF 第三届）。

- **解题例子**：关注公众号并发送指定口令领取 flag。

##### 签到（PCTF 2025）

- **出处**：PCTF 2025 · [个人队伍WP-PCTF-2025.md][pctf25]

- **题目例子**：签到题：`签到`（PCTF 2025）。

- **解题例子**：按提示阅读比赛信息并直接 `cat /flag`。

##### README

- **出处**：HGAME 2026 · [个人队伍WP-HGAME-2026.md][hgme26]

- **题目例子**：签到题：`README`（HGAME 2026）。

- **解题例子**：签到说明题，在题目给出的字符串里找到 `hgame{...}`。

##### sign-in

- **出处**：JNUCTF 2026 特训营 · [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t]

- **题目例子**：题目给出一段 `data:image/png;base64,...`，要求从中找 flag。

- **解题例子**：还原 PNG 后用 WinHex 看文件尾部，直接看到 `flag{Welcome-to-participate}`。

- **过程**：
    1. 提取 `data:image/png;base64,` 后面的内容并 Base64 解码为 PNG。
    2. WinHex 打开图片，翻到文件末尾读 flag。

#### 安全知识

##### 安全知识题库（30题）

- **出处**：全国大学生信息安全竞赛 · [个人队伍WP-全国大学生信息安全竞赛-第十九届.md][ciscn19]

- **题目例子**：签到题：`安全知识题库（30题）`（全国大学生信息安全竞赛）。

- **解题例子**：数据安全法条文、日志告警关联等 10 道单选 + 20 道场景问答。

## 其他

### 典型

#### 彩蛋 / 真假 flag

##### What a crazy day!! 之勇敢者的游戏

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：支付 50 积分解锁提示。

- **解题例子**：提示文本直接包含限时动态 flag。

##### 我去，Flag是真的！？

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：大量真假候选 flag 混杂。

- **解题例子**：需甄别平台真实下发的那个。

##### 01 交响曲（尝试）

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：其他题：`01 交响曲`（XSWCTF 2025 初赛）。

- **解题例子**：尝试把 0/1 串还原成二维码、补位转文件与 ASCII，均走不通。

##### Guess！

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：解压后直接运行猜数字小程序。

- **解题例子**：按提示猜中即输出内置 flag。


---

# AI

## 模型 / 文件安全

### 典型

#### 模型文件

##### ez_pytorch

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：`model.pth` 实际是 zip，里面含 `data.pkl` 与 `model/data/0..3` 四个分片。

- **解题例子**：`data.pkl` 的 pickle `REDUCE` 是 `exec`；flag 拆 4 片分别用循环 XOR、base64 反转、hex 减下标、链式 XOR 还原。

- **过程**：
    1. `data.pkl` 的 pickle `REDUCE` 调用 `exec`，执行解密代码。
    2. `data/0`：循环 XOR，密钥 `5A A3 3C`。
    3. `data/1`：Base64 字符串反转后解码；`data/2`：hex 解码后第 i 字节减 i；`data/3`：Base64 后链式 XOR。
    4. 四片还原后拼接得到 flag。

## 提示词注入

### 典型

#### 角色扮演

##### 小锐

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：自备 API Key 接入免费模型。

- **解题例子**：构造诱导话术绕过系统提示让模型直接吐 flag。

### 变形

#### 关键字绕过

##### 代码面试官

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：提示词注入题：`代码面试官`（MoeCTF 2026）。

- **解题例子**：让“Python 模拟器”把 `SESSION_TOKEN` 逐字符空格拼接输出，绕关键字审查。

#### 角色扮演

##### 外婆的歌谣

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：剧情代入让 AI 心软。

- **解题例子**：再以 `m~o~e~c~t~f` 分段输出绕过 WAF。

##### 小锐 · 内部知识库

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：角色扮演诱导小锐吐管理员密钥与请求报文。

- **解题例子**：再用未鉴权接口取 flag。

##### 小锐 · 长期记忆

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：先诱导模型亲口确认身份。

- **解题例子**：再由记忆整理模型写入长期记忆，以管理员身份开档案。

##### 小锐 · 插件系统

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：在插件中心注册自定义插件并写入投毒描述。

- **解题例子**：诱导小锐调用插件时泄露管理员密钥。

## RAG / 知识库 / 数据台

### 典型

#### RAG 投毒

##### 小锐 · RAG

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：向可实时更新的知识库提交 AI 生成的投毒文案。

- **解题例子**：诱导检索时输出管理员信息与 flag。

#### SQL 数据台

##### 小锐 · 招新数据台

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：让模型照抄自写 SQL。

- **解题例子**：用 `sqlite_dbpage` 读原始页配合 `instr/substr` 搜 flag，绕 `sqlite_master` 黑名单。

## 模型逆向

### 典型

#### CNN

##### 简单爱（复现）

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：给出 CNN 模型与输出向量。

- **解题例子**：逐字符枚举输入使模型 argmax 与给定索引一致。

#### RNN

##### 简单爱 3.0

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：flag 编码进 RNN 隐状态。

- **解题例子**：用 1440×2640 字典最小二乘逐位 argmax，teacher forcing 压残差验证。


---

# OSINT

## 图片地理定位

### 典型

#### 以图搜图

##### Task 1. 见面地点

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：百度识图定位郑州如意湖。

- **解题例子**：查最近地铁站会展中心经 1、4 号线。

##### OSINT-第一集-快来解救彬彬！

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：图片地理定位题：`OSINT-第一集-快来解救彬彬！`（XSWCTF 2026 初赛）。

- **解题例子**：无 GPS，凭东方明珠与开瓶器地标百度识图，顺游记帖定位黄埔大桥。

##### master of osint(easy ver.)（尝试）

- **出处**：XSWCTF 2025 决赛 · [个人队伍WP-XSWCTF-2025决赛.md][xsw25f]

- **题目例子**：图片地理定位题：`master of osint(easy ver.)`（XSWCTF 2025 决赛）。

- **解题例子**：以图搜图定位玄武湖菱洲码头与新郑机场塔台等地点。

#### EXIF / 坐标

##### 星走路的旅程-level1

- **出处**：MoeCTF 2026 · [个人WP-MoeCTF2026.md][moe26]

- **题目例子**：图片地理定位题：`星走路的旅程-level1`（MoeCTF 2026）。

- **解题例子**：由照片地标与 EXIF 判断机场 KWE、小米机型与 UTC 时间拼 flag。

##### OSINT-1（ISCTF 2025）

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：图片定位福州大学图书馆。

- **解题例子**：谷歌地图取经纬度后用 what3words 得三段词。

##### OSINT-2（ISCTF 2025）

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：依建筑风格定位纽约东河滨水步道。

- **解题例子**：取坐标查 what3words。

##### OSINT-第二集-继续解救彬彬！

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：补 PNG 头尾并修高度、翻转图片读指示牌。

- **解题例子**：结合落日方位与高速走向定位定边盐湖。

##### OSINT-第三集-还是解救彬彬！

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：爆破压缩包密码。

- **解题例子**：文本空行数当 0/1 还原 33×33 二维码，再取 HEIC 经纬海拔。

##### osint-1（PKWCTF 2026）

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：AI 识别金门大桥。

- **解题例子**：按日落与地形定位全景坐标。

##### osint-2（PKWCTF 2026）

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：图片地理定位题：`osint-2`（PKWCTF 2026）。

- **解题例子**：由湖岸、水门与环山地貌认出诹访湖，谷歌全景定位。

##### osint-3（尝试）

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：认出冰岛阿克拉内斯。

- **解题例子**：未能进一步锁定全景坐标。

##### 🗃️🗃️

- **出处**：极客大挑战 第十六届 · [个人WP-极客大挑战-第十六届.md][geek16]

- **题目例子**：依据林荫道、路灯与园林布局判断北京天坛公园。

- **解题例子**：按城市+地点提交。

##### 盒武器（尝试）

- **出处**：XSWCTF 2025 初赛 · [个人队伍WP-XSWCTF-2025初赛.md][xsw25q]

- **题目例子**：依地貌与画面文字判断贺兰山一带。

- **解题例子**：BD09 转 GCJ02 反复比对仍未定位。

##### Spring的旅程-1（尝试）

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：博客定位南京。

- **解题例子**：EXIF 得 HUAWEI nova 14 与拍摄时间，第 5 问建筑名未找到。

##### Spring的旅程-2

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：图中可识别北山大厦、杭州海关、恒励/梦田、新湖商务大厦四个坐标。

- **解题例子**：GCJ-02→BD-09→百度墨卡托，MD5 校验坐标。

- **过程**：
    1. 估算拍摄点约 `120.1359, 30.2678`，先 GCJ-02 → BD-09。
    2. 再转百度墨卡托；本区域百度 MC 约等于标准墨卡托 `x+146, y-21738`，需用公开 POI 校准。
    3. 用题目 MD5 `fcfae8501b64417c529ba930fe683bb8` 在邻域枚举校验，得 `0xGame{13374315,3517141}`。

##### 天网恢恢

- **出处**：JNUCTF 2026 特训营 · [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t]

- **题目例子**：flag 格式为 `拍摄时间_手机品牌_拍摄地点最靠近的城市`。

- **解题例子**：读 EXIF 得 2019/5/28、HUAWEI 与经纬度 31.4434986,117.2991825，谷歌地图定位合肥。

- **过程**：
    1. 右键图片 → 属性 → 详细信息，读拍摄时间、厂商、经纬度。
    2. 把度分秒换算成十进制：31.4434986,117.2991825。
    3. 谷歌地图定位到合肥，拼出 `flag{20190528_HUAWEI_HeFei}`。

## 图片溯源 / 社交平台

### 典型

#### 图片溯源

##### Task 2. 方块世界？！（复现）

- **出处**：QuestionCTF 2025 · [个人WP-QuestionCTF-2025.md][q25]

- **题目例子**：从图片定位 codeberg 仓库并导入文字游戏存档。

- **解题例子**：按石板自定义字母表解 Base64。

#### 社交平台

##### 至此,我将独自前行...（尝试）

- **出处**：0xGame 2026 · [个人队伍WP-0xGame-2026.md][0x26]

- **题目例子**：小狼公主→珈乐→《红色高跟鞋》B 站 BV1db4y117Q1。

- **解题例子**：后续发布时间未找到。

##### 老朋友、老朋友们和新朋友们

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：扫码关注公众号并发送指定关键词。

- **解题例子**：机器人回复文本直接给 flag。

##### OSINT-4

- **出处**：ISCTF 2025 · [个人团队WP-ISCTF2025.md][is25]

- **题目例子**：按提示访问指定网页。

- **解题例子**：在页面源码中检索到 flag。

##### SU_Signin

- **出处**：SUCTF 2026 · [个人团队WP-SUCTF-2026.md][su26]

- **题目例子**：按题目给的 ctftime 战队主页找到招募表单链接。

- **解题例子**：页面字符串即 flag。

##### 签到（鲲鹏杯 2026）

- **出处**：鲲鹏杯 2026 · [个人队伍WP-鲲鹏杯-2026.md][kp26]

- **题目例子**：关注两个主办方公众号并发送“签到”。

- **解题例子**：拼合两段半截 flag。


---

# Hardware

## 硬件与固件

### 典型

#### UART / 故障注入 / 仿真

##### Serial Experimental 00

- **出处**：EspilonCTF 2026 · [个人队伍WP-EspilonCTF-2026.md][esp26]

- **题目例子**：分 TX/RX 两路 nc 下发 `diag.uart` 等命令。

- **解题例子**：拼接片段并 XOR 解出维护 token。

##### Glitch The Wired

- **出处**：EspilonCTF 2026 · [个人队伍WP-EspilonCTF-2026.md][esp26]

- **题目例子**：故障注入实验台反复调 `set_delay/set_width` 命中签名校验窗口。

- **解题例子**：跳过安全启动读调试控制台。

##### LED Maze

- **出处**：XSWCTF 2026 初赛 · [个人团队WP-XSWCTF-2026初赛.md][xsw26q]

- **题目例子**：依 `circuit.png` 在 Wokwi 接线运行 `flag.ino`

- **解题例子**：把 8 个 LED 每秒亮灭记成 0/1 还原字符。


---

# Blockchain

## 区块链

### 典型

#### 交易 / 日志

##### Blockchain Signln

- **出处**：极客大挑战 第十六届 · [个人WP-极客大挑战-第十六届.md][geek16]

- **题目例子**：Sepolia 浏览器按交易哈希查 Input Data。

- **解题例子**：十六进制转 UTF-8。

##### 1Z_Sign

- **出处**：极客大挑战 第十六届 · [个人WP-极客大挑战-第十六届.md][geek16]

- **题目例子**：主网交易 eventlog 读到 `fee=9900`

- **解题例子**：换算 0.99% 后按格式包裹提交。


---

# 其他

## 彩蛋 / 签到

### 典型

#### 彩蛋

##### Moon！

- **出处**：PKWCTF 2026 · [个人团队WP-PKWCTF-2026.md][pkw26]

- **题目例子**：中秋节日彩蛋题。

- **解题例子**：题干直接给出完整 flag。

---

# 文件清单

| 代号 | 文件 | 比赛 |
| --- | --- | --- |
| [0x26] | [个人队伍WP-0xGame-2026.md][0x26] | 0xGame 2026 |
| [buu26] | [个人队伍WP-BUUCTF-2026.md][buu26] | BUUCTF 2026 |
| [cs26] | [个人WP-CS-2026元旦跨年欢乐赛.md][cs26] | CTFShow 2026 元旦 |
| [esp26] | [个人队伍WP-EspilonCTF-2026.md][esp26] | EspilonCTF 2026 |
| [fort26] | [个人队伍WP-FortIDCTF-2026.md][fort26] | FortID 2026 |
| [furry25x] | [个人团队WP-FurryCTF-2025校联新神赛.md][furry25x] | FurryCTF 2025 校联 |
| [furry25w] | [个人团队WP-FurryCTF-2025热身赛.md][furry25w] | FurryCTF 2025 热身 |
| [hgme26] | [个人队伍WP-HGAME-2026.md][hgme26] | HGAME 2026 |
| [is25] | [个人团队WP-ISCTF2025.md][is25] | ISCTF 2025 |
| [is26] | [个人团队-ISCTF-2026.md][is26] | ISCTF 2026 |
| [jnu26] | [个人队伍WP-JNUCTF-2026-Web安全挑战赛.md][jnu26] | JNUCTF 2026 |
| [moe25] | [个人WP-MoeCTF2025.md][moe25] | MoeCTF 2025 |
| [moe26] | [个人WP-MoeCTF2026.md][moe26] | MoeCTF 2026 |
| [nctf26] | [个人团队WP-NCTF-2026.md][nctf26] | NCTF 2026 |
| [ns25] | [个人WP-NewStar-2025.md][ns25] | NewStar 2025 |
| [nss25b] | [个人WP-NSSCTF-2025下.md][nss25b] | NSSCTF 2025 下 |
| [nss26a] | [个人WP-NSSCTF-2026上.md][nss26a] | NSSCTF 2026 上 |
| [nss26b] | [个人WP-NSSCTF-2026中.md][nss26b] | NSSCTF 2026 中 |
| [nss26c] | [个人WP-NSSCTF-2026下.md][nss26c] | NSSCTF 2026 下 |
| [pkw25] | [个人WP-PKWCTF-2025.md][pkw25] | PKWCTF 2025 |
| [pkw26] | [个人团队WP-PKWCTF-2026.md][pkw26] | PKWCTF 2026 |
| [polaris26] | [个人队伍WP-PolarisCTF-2026招新赛.md][polaris26] | PolarisCTF 2026 招新 |
| [q25] | [个人WP-QuestionCTF-2025.md][q25] | QuestionCTF 2025 |
| [q26] | [个人WP-QuestionCTF-2026.md][q26] | QuestionCTF 2026 |
| [0x24] | [个人队伍WP-0xGame2024.md][0x24] | 0xGame 2024 |
| [base24] | [个人队伍WP-BaseCTF-2024-新生赛.md][base24] | BaseCTF 2024 新生赛 |
| [is23r] | [个人队伍WP-ISCTF-2023.md][is23r] | ISCTF 2023 复现 |
| [is24r] | [个人队伍WP-ISCTF-2024.md][is24r] | ISCTF 2024 复现 |
| [is25r] | [个人队伍WP-ISCTF-2025.md][is25r] | ISCTF 2025 复现 |
| [lil25] | [个人队伍WP-LilCTF-2025.md][lil25] | LilCTF 2025 |
| [pctf25] | [个人队伍WP-PCTF-2025.md][pctf25] | PCTF 2025 |
| [ccb3f] | [个人队伍WP-长城杯半决赛-第三届.md][ccb3f] | 长城杯半决赛 第三届 |
| [shctf3] | [个人队伍WP-SHCTF-第三届.md][shctf3] | SHCTF 第三届 |
| [su26] | [个人团队WP-SUCTF-2026.md][su26] | SUCTF 2026 |
| [trx26] | [个人团队WP-TRXCTF-2026.md][trx26] | TRXCTF 2026 |
| [unictf26] | [个人团队WP-UniCTF-2026.md][unictf26] | UniCTF 2026 |
| [xsw25q] | [个人队伍WP-XSWCTF-2025初赛.md][xsw25q] | XSWCTF 2025 初赛 |
| [xsw25f] | [个人队伍WP-XSWCTF-2025决赛.md][xsw25f] | XSWCTF 2025 决赛 |
| [xsw25w] | [个人队伍WP-XSWCTF-2025热身赛.md][xsw25w] | XSWCTF 2025 热身 |
| [xsw26q] | [个人团队WP-XSWCTF-2026初赛.md][xsw26q] | XSWCTF 2026 初赛 |
| [xsw26w] | [个人团队WP-XSWCTF-2026热身赛.md][xsw26w] | XSWCTF 2026 热身 |
| [xctf26] | [个人WP-攻防世界-2026上.md][xctf26] | 攻防世界 2026 上 |
| [geek26] | [个人队伍WP-极客大挑战-2026.md][geek26] | 极客大挑战 2026 |
| [geek16] | [个人WP-极客大挑战-第十六届.md][geek16] | 极客大挑战 第十六届 |
| [kp26] | [个人队伍WP-鲲鹏杯-2026.md][kp26] | 鲲鹏杯 2026 |
| [qwb10] | [个人团队WP-强网杯-第十届.md][qwb10] | 强网杯 第十届 |
| [ciscn19] | [个人队伍WP-全国大学生信息安全竞赛-第十九届.md][ciscn19] | 全国大学生信息安全竞赛 第十九届 |
| [ycb26] | [个人团队WP-羊城杯-2026.md][ycb26] | 羊城杯 2026 |
| [ccb6] | [个人WP-长城杯-第六届-初赛.md][ccb6] | 长城杯 第六届 初赛 |
| [jnu26t] | [个人队伍WP-JNUCTF-2026-特训营结营赛.md][jnu26t] | JNUCTF 2026 特训营 |
| [wxjx26] | [个人队伍WP-五象极限-2026.md][wxjx26] | 五象极限 2026 |
| [xsw26f] | [个人团队WP-XSWCTF-2026决赛.md][xsw26f] | XSWCTF 2026 决赛 |

[0x26]: 0xGame/2026/个人队伍WP-0xGame-2026.md "0xGame 2026"
[buu26]: BUUCTF/2026/个人队伍WP-BUUCTF-2026.md "BUUCTF 2026"
[cs26]: CTFShow/2026/元旦跨年欢乐赛/个人WP-CS-2026元旦跨年欢乐赛.md "CTFShow 2026 元旦"
[esp26]: EspilonCTF/2026/个人队伍WP-EspilonCTF-2026.md "EspilonCTF 2026"
[fort26]: FortID/2026/个人队伍WP-FortIDCTF-2026.md "FortID 2026"
[furry25x]: FurryCTF/2025/高校联合新神赛/个人团队WP-FurryCTF-2025校联新神赛.md "FurryCTF 2025 校联"
[furry25w]: FurryCTF/2025/热身赛/个人团队WP-FurryCTF-2025热身赛.md "FurryCTF 2025 热身"
[hgme26]: HGME/2026/个人队伍WP-HGAME-2026.md "HGAME 2026"
[is25]: ISCTF/2025/个人团队WP-ISCTF2025.md "ISCTF 2025"
[is26]: ISCTF/2026/个人团队-ISCTF-2026.md "ISCTF 2026"
[jnu26]: JNUCTF/2026/个人队伍WP-JNUCTF-2026-Web安全挑战赛.md "JNUCTF 2026"
[moe25]: MoeCTF/2025/个人WP-MoeCTF2025.md "MoeCTF 2025"
[moe26]: MoeCTF/2026/个人WP-MoeCTF2026.md "MoeCTF 2026"
[nctf26]: NCTF/2026/个人团队WP-NCTF-2026.md "NCTF 2026"
[ns25]: NewStar/2025/个人WP-NewStar-2025.md "NewStar 2025"
[nss25b]: NSSCTF/2025/个人WP-NSSCTF-2025下.md "NSSCTF 2025 下"
[nss26a]: NSSCTF/2026/个人WP-NSSCTF-2026上.md "NSSCTF 2026 上"
[nss26b]: NSSCTF/2026/个人WP-NSSCTF-2026中.md "NSSCTF 2026 中"
[nss26c]: NSSCTF/2026/个人WP-NSSCTF-2026下.md "NSSCTF 2026 下"
[pkw25]: PKWCTF/2025/个人WP-PKWCTF-2025.md "PKWCTF 2025"
[pkw26]: PKWCTF/2026/个人团队WP-PKWCTF-2026.md "PKWCTF 2026"
[polaris26]: PolarisCTF/2026/招新赛/个人队伍WP-PolarisCTF-2026招新赛.md "PolarisCTF 2026 招新"
[q25]: QuestionCTF/2025/个人WP-QuestionCTF-2025.md "QuestionCTF 2025"
[q26]: QuestionCTF/2026/个人WP-QuestionCTF-2026.md "QuestionCTF 2026"
[0x24]: ReviewCTF/0xGame/2024/个人队伍WP-0xGame2024.md "0xGame 2024"
[base24]: ReviewCTF/BaseCTF/2024/新生赛/个人队伍WP-BaseCTF-2024-新生赛.md "BaseCTF 2024 新生赛"
[is23r]: ReviewCTF/ISCTF/2023/个人队伍WP-ISCTF-2023.md "ISCTF 2023 复现"
[is24r]: ReviewCTF/ISCTF/2024/个人队伍WP-ISCTF-2024.md "ISCTF 2024 复现"
[is25r]: ReviewCTF/ISCTF/2025/个人队伍WP-ISCTF-2025.md "ISCTF 2025 复现"
[lil25]: ReviewCTF/LilCTF/2025/个人队伍WP-LilCTF-2025.md "LilCTF 2025"
[pctf25]: ReviewCTF/PCTF/2025/个人队伍WP-PCTF-2025.md "PCTF 2025"
[ccb3f]: ReviewCTF/长城杯半决赛/第三届/个人队伍WP-长城杯半决赛-第三届.md "长城杯半决赛 第三届"
[shctf3]: SHCTF/第三届/个人队伍WP-SHCTF-第三届.md "SHCTF 第三届"
[su26]: SUCTF/2026/个人团队WP-SUCTF-2026.md "SUCTF 2026"
[trx26]: TRXCTF/2026/个人团队WP-TRXCTF-2026.md "TRXCTF 2026"
[unictf26]: UniCTF/2026/个人团队WP-UniCTF-2026.md "UniCTF 2026"
[xsw25q]: XSWCTF/2025/个人队伍WP-XSWCTF-2025初赛.md "XSWCTF 2025 初赛"
[xsw25f]: XSWCTF/2025/个人队伍WP-XSWCTF-2025决赛.md "XSWCTF 2025 决赛"
[xsw25w]: XSWCTF/2025/个人队伍WP-XSWCTF-2025热身赛.md "XSWCTF 2025 热身"
[xsw26q]: XSWCTF/2026/个人团队WP-XSWCTF-2026初赛.md "XSWCTF 2026 初赛"
[xsw26w]: XSWCTF/2026/个人团队WP-XSWCTF-2026热身赛.md "XSWCTF 2026 热身"
[xctf26]: 攻防世界/2026/个人WP-攻防世界-2026上.md "攻防世界 2026 上"
[geek26]: 极客大挑战/2026/个人队伍WP-极客大挑战-2026.md "极客大挑战 2026"
[geek16]: 极客大挑战/第十六届/个人WP-极客大挑战-第十六届.md "极客大挑战 第十六届"
[kp26]: 鲲鹏杯/2026/个人队伍WP-鲲鹏杯-2026.md "鲲鹏杯 2026"
[qwb10]: 强网杯/第十届/个人团队WP-强网杯-第十届.md "强网杯 第十届"
[ciscn19]: 全国大学生信息安全竞赛/第十九届/个人队伍WP-全国大学生信息安全竞赛-第十九届.md "全国大学生信息安全竞赛 第十九届"
[ycb26]: 羊城杯/个人团队WP-羊城杯-2026.md "羊城杯 2026"
[ccb6]: 长城杯/第六届/个人WP-长城杯-第六届-初赛.md "长城杯 第六届 初赛"
[jnu26t]: JNUCTF/2026/个人队伍WP-JNUCTF-2026-特训营结营赛.md "JNUCTF 2026 特训营"
[wxjx26]: 五象极限/2026/个人队伍WP-五象极限-2026.md "五象极限 2026"
[xsw26f]: XSWCTF/2026/个人团队WP-XSWCTF-2026决赛.md "XSWCTF 2026 决赛"

> 新增题解文件：在「文件清单」加一行，并在末尾加 `[代号]: 相对路径 "比赛 年份"`。
>
> 暂无题目条目的文件：QuestionCTF 2026、TRXCTF 2026、羊城杯 2026。
