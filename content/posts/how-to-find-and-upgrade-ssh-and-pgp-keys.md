---
date: '2026-12-12T22:15:31+08:00'
draft: false
title: 'How to Find and Upgrade Ssh and Pgp Keys'
tags:
  - repost
  - hacker_news
  - ssh-key
  - PQC
  - post-quantum-cryptography
---
# https://telegra.ph/2XYE9LuYJykJFlOfXNS-w-12-05

# AI summary

如何排查并升级使用 P-256、ED25519 和 Curve25519 的 SSH 与 PGP 密钥
Hacker News 摘要December 05, 2026

原标题：How to find and upgrade SSH and PGP keys using P‑256, ED25519, and Curve25519

作者 Seth Larson 讨论了如何排查并升级系统中采用 P-256、ED25519 以及 Curve25519 的 SSH 和 PGP 密钥。
背景动因

谷歌近期宣布，自 2027 年 3 月 17 日起不再接受使用 ECDSA P-256 曲线的根证书和中间 CA 证书。这距离宣布仅有大约 100 天时间，将影响约 25% 的网络流量。对所有证书颁发机构产生如此大影响且窗口期极短的决定，通常意味着存在成本高昂但确实可行的 256 位椭圆曲线破解手段。SSH 和 PGP 密钥同属长期有效的密钥，作者认为虽然无需立即停下所有手头工作，但在未来三个月内完成密钥升级是非常谨慎合理的做法。
如何查找需要升级的密钥

作者提供了查找本地系统中相关 256 位密钥的过滤命令：

   •  查找 SSH 密钥：在终端运行命令 ssh-add -L | grep -E '^[^ ]*(nistp256|25519)' | grep -vE '^[^ ]*ml-?dsa'。该命令可以筛选出已注册到 SSH 代理中的 P-256、ED25519 和 Curve25519 密钥，并排除抗量子算法。

   •  查找 PGP 密钥：在终端运行命令 gpg -k --keyid-format long | grep -E '^(pub|sub|sec|ssb)[#>]? +[^/ ]*(25519|256)' | grep -viE 'ky[0-9]|dil[0-9]|ml-?kem|ml-?dsa'。这可以过滤出基于相应 256 位曲线的公钥和子钥，同时排除抗量子算法。

作者自查后发现自己的 SSH 密钥使用的是 ssh-ed25519，需要升级；而 PGP 密钥使用的是 RSA-4096，暂时无需担忧。
升级 SSH 密钥的策略与操作

关于升级到抗量子算法或更长密钥，存在一些现实软件与平台的兼容性限制：

   •  抗量子密钥支持现状：OpenSSH 在 10.6p2 版本中支持了 mldsa44-ed25519，但作者使用的 Ubuntu 26.04.1 仅预装了 10.2p1，且 GitHub 尚不支持基于 ML-DSA 的 SSH 密钥（该规范仍处于 IETF 草案阶段）。如果读者所处的环境和 GitHub 已经支持，可以直接使用 ssh-keygen -t mldsa44-ed25519 ... 生成。

   •  折中替代方案：如果尚不支持抗量子算法，应考虑退回使用 P-384 或 RSA-4096。

   •  生成 P-384 密钥的方法：可以使用命令 ssh-keygen -t ecdsa -b 384 -C '(comment)' 生成，还可以附带 -a 100 等加密选项。

   •  硬件安全密钥的注意事项：如果使用带硬件安全密钥后缀（如 -sk）的命令生成密钥，必须确认生成的密钥是否确实是 P-384。根据 OpenSSH 手册说明，ECDSA-SK、Ed25519 和 Ed25519-SK 的密钥长度是固定的，系统会直接忽略 -b 参数。

   •  密码管理器兼容性问题：在本地生成新密钥并存入密码管理器、删除本地文件时，作者发现 Bitwarden 目前仅支持 ED25519 和 RSA 类型的 SSH 密钥。因此在硬件密钥、密码管理器及相关服务全部支持抗量子算法之前，使用 RSA-4096 密钥是一个合理的临时替代方案。
后续清理步骤

新密钥生成并测试可用后，必须在各个服务平台上注销已废弃的旧密钥，并将其从本地的 SSH 代理和电脑文件系统中彻底删除。

原文：https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys

评论：https://news.ycombinator.com/item?id=50767789
Report content on this page

