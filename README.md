# Hawket 鹰眼承诺日志的检查点

这个仓库每天收一份鹰眼承诺日志的检查点，和两家时间戳服务给它的 RFC 3161 回执。承诺日志是一棵 RFC 6962 的 Merkle 树，检查点是这棵树在某一刻的大小和根哈希，由平台的链头签名密钥签名。

一份检查点能说明的只有一件事：它记下的那些条目，在时间戳服务给它盖时间戳的那一天之前已经记入承诺日志。它不说明证据自采集起没有被改动过。

## 目录

```
README.md
checkpoints/
  2026-11-29/
    checkpoint.txt          当天发布的检查点，原样字节
    <名字>.tsr              时间戳服务 <名字> 对 checkpoint.txt 的 RFC 3161 回执
    <名字>.chain.pem        这家时间戳服务的证书链（运营方配了才有）
```

目录名是发布那天的 UTC 日期。日期最大的那个目录就是最近的检查点；当天的检查点和前一次发布的一样时，那天不发，也就没有目录。每一天只有一个提交。

## 检查点的格式

`checkpoint.txt` 是 C2SP tlog-checkpoint 格式的文本，签名行照 C2SP signed note 的写法：

```
<日志的名字>
<树的大小，十进制>
<根哈希的 base64>

— <日志的名字> <base64（4 字节密钥哈希加 64 字节 Ed25519 签名）>
```

验签用的公钥在平台公开的公钥清单里。开源分析库的命令行工具能验检查点的签名、包含证明和一致性证明。

## 验时间戳回执

用 OpenSSL 验一份回执，`<名字>` 换成时间戳服务的名字：

```
openssl ts -verify \
  -data checkpoints/2026-11-29/checkpoint.txt \
  -in checkpoints/2026-11-29/<名字>.tsr \
  -CAfile checkpoints/2026-11-29/<名字>.chain.pem \
  -untrusted checkpoints/2026-11-29/<名字>.chain.pem
```

输出 `Verification: OK` 就是验过了。目录里没有 `.chain.pem` 的，证书链去那家时间戳服务公布的地址取，或者用系统自带的根证书（`-CAfile` 换成系统证书包的路径）。看回执里的时刻：

```
openssl ts -reply -in checkpoints/2026-11-29/<名字>.tsr -text
```
