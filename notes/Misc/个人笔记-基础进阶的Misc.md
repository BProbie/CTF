# 证书



## PFX



### 解密

```shell
# 提取证书（公钥）
openssl pkcs12 -in DESKTOP-KG7H8ET.pfx -clcerts -nokeys -out cert.pem -passin pass:ChangeMe

# 提取无加密私钥
openssl pkcs12 -in DESKTOP-KG7H8ET.pfx -nocerts -noenc -out privkey.pem -passin pass:ChangeMe

# 一次性导出证书+私钥到同一个PEM
openssl pkcs12 -in DESKTOP-KG7H8ET.pfx -noenc -out full.pem -passin pass:ChangeMe

# 查看pfx内部信息（校验密码是否正确）
openssl pkcs12 -in DESKTOP-KG7H8ET.pfx -info -noout -passin pass:ChangeMe
```



# EzStego隐写



## 教程

```html
https://blog.csdn.net/weixin_29322855/article/details/165263771
```



## 解隐



### 1. CyberChef

上传 flag.gif，然后调用工具库

```shell
1. [Take bytes] [Start:13] [Length:768]
2. [To Binary] [Delimiter:Space] [Byte Length:8]
3. [Find / Replace] [Find:[01]{7}([01])] [Replace:$1] [勾选:Global match] [勾选:Multiline matching]
4. [From Binary] [Delimiter:Space] [Byte Length:8]
```



# 爆破压缩包密码



## Zip



### 模板

```shell
zip2john flag.zip > flag.hash
```

```shell
john --mask=Q?a?d?d?d?d?aR flag.hash
```
