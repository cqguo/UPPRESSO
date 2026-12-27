# UPPRESSO 的身份转换机制被哪些工作沿用和改进？

调研日期为 2026 年 12 月 25 日。以 Guo 等的 [UPPRESSO，arXiv:2110.10396](https://arxiv.org/abs/2110.10396) 为起点，同一成果的不同版本只计一次。

**有三篇论文明确以 UPPRESSO 为基础，其中 OPPID 的作者与 UPPRESSO 没有重合。** 若同时接受“正文引用、机制逐式对应、另一篇论文明确指出继承关系”这一证据，ARPSSO 也应纳入。BISON 采用了高度相似的变换，作者将两项工作描述为独立探索。

| 工作 | 作者如何表述与 UPPRESSO 的关系 | 新增贡献 | 与 UPPRESSO 重合的作者 |
|---|---|---|---|
| [OPPID，PoPETs 2025](https://petsymposium.org/popets/2025/popets-2025-0080.pdf#page=11) | §4.2 明确写明基于 UPPRESSO 和 AIF-ZKP，§5.1 列出三项修改 | 可验证的假名生成、匿名 RP 认证、令牌绑定 | 无 |
| [隐私保护单点登录服务的门限 IdP 服务器方案，2025](https://www.journalofcybersec.cn/CN/10.20172/j.issn.2097-3136.250406) | §5.2.2 明确写明保留伪身份生成与转换机制 | 多节点协同签发，抵御有限的 IdP 与 RP 合谋 | 林璟锵、郭丞乾、王伟 |
| [Understanding the Identity-Transformation Approach，预印本 2025，v3 更新于 2026](https://arxiv.org/abs/2506.01325v3) | §2 以 UPPRESSO 为原型，§4 定义 generalized UppreSSO | 推广构造、分析 SSO 所需的附加性质、优化 OIDC 集成 | Jingqiang Lin、Wei Wang、Quanwei Cai、Jiwu Jing |
| [ARPSSO，ESORICS 2024](https://link.springer.com/chapter/10.1007/978-3-031-70890-9_14) | ARPSSO 在相关工作中引用。Lin 等在 [§3.3](https://arxiv.org/pdf/2506.01325v3#page=3) 明确对应两套变换 | 在 OIDC 授权码流程中实现 RP 匿名认证和浏览器转发 | Jiwu Jing |

## 如何判断是否沿用 identity transformation

[UPPRESSO v1 第 7 页式 (1)–(3)](https://arxiv.org/pdf/2110.10396v1#page=7) 在 2021 年 10 月 20 日已给出三步转换。[v4 第 6 页 §IV-C](https://arxiv.org/pdf/2110.10396v4#page=6) 明确给出最终账户的关系。令 $R$ 表示站点 RP 的长期身份，$u$ 表示用户对应的秘密标量，$t$ 表示每次登录新选的随机量。

$$
PID_{RP}=[t]R,\qquad PID_U=[u]PID_{RP},\qquad Acct=[t^{-1}]PID_U=[u]R.
$$

判别要点是 RP 的临时身份参与生成用户的临时身份，消去本次随机量后，同一用户在同一站点始终得到同一个账户。下面统一记号，只对照身份转换部分。OPPID 由用户去盲、RP 验证，原 UPPRESSO 则由 RP 恢复账户。

| 方案 | 每次登录的 RP 输入 | 对应的临时用户值 | 稳定的站点账户或假名 |
|---|---|---|---|
| UPPRESSO | $[t]R$ | $[u]([t]R)$ | $[u]R$ |
| ARPSSO | 匿名凭证的第一分量 $h^k$ | $auid=h^{ku}$ | $u_{rp}=h^u$ |
| OPPID | $x=H(rid)^r$ | $y=x^{k_{uid}}$ | $ppid=H(rid)^{k_{uid}}$ |
| 沈昕等 | $[s]R$ | $[u]([s]R)$ | $[u]R$ |
| BISON，独立工作 | $A=[r]H(audience)$ | $B=[userId]A$ | $[userId]H(audience)$ |

Lin 等的工作讨论一类变换，故未将其压缩为单个实例。使用 OPRF、生成分站假名或达到同样的隐私目标，单独一项都不足以说明继承。

## 原文证据与改进边界

### 1. OPPID 最适合作为外部团队明确采用的例证

Maximilian Kroschewski、Anja Lehmann、Cavit Özbay，[OPPID: Single Sign-On with Oblivious Pairwise Pseudonyms](https://petsymposium.org/popets/2025/popets-2025-0080.php)，PoPETs 2025(2)，629–649 页。

- [§4.2，图 4 及第 639 页](https://petsymposium.org/popets/2025/popets-2025-0080.pdf#page=10)给出协议。作者在下一页写明 “building upon UPPRESSO [27] and the base protocol from [32]”。第 32 条是 AIF-ZKP。两项前作分别为盲化假名生成和 RP 认证提供基础。
- [§5.1，第 640 页](https://petsymposium.org/popets/2025/popets-2025-0080.pdf#page=12)逐项说明改动。IdP 从主密钥和用户标识派生 $k_{uid}$，省去独立的逐用户秘密密钥表。RP 输入改为 $H(rid)$，用户无需验证为该群元素单独签发的证书。协议还校验身份承诺与盲化输入的一致性，把假名与经过认证的目标 RP 绑定，使最终令牌可以公开验证。
- [表 2，第 641 页](https://petsymposium.org/popets/2025/popets-2025-0080.pdf#page=13)显示，作者实现中 IdP 响应操作耗时从 UPPRESSO 的 1.98 ms 增至 OPPID 的 12.79 ms。收益在认证与可验证性。该表测量的是密码操作，不能当作端到端登录时间。

### 2. 门限 IdP 论文最直接地说明了哪些部分保持不变

沈昕、林璟锵、周昶、何慧阳、郭丞乾、王伟，[《隐私保护单点登录服务的门限IdP服务器方案》](https://www.journalofcybersec.cn/CN/10.20172/j.issn.2097-3136.250406)，《网络空间安全科学学报》2025 年第 3 卷第 4 期，67–80 页。UPPRESSO 为参考文献 [11]。

- §2.5 复述原始变换，§4.1 说明如何与门限不经意伪随机函数、门限令牌生成结合。§5.2.2 明确写道“本文方案仅在UPPRESSO基础上引入门限扩展，伪身份生成与转换机制保持一致”。
- 令门限为 $t$，节点总数为 $n$。用户聚合至少 $t$ 份有效分片。论文的新增隐私目标限定为至多 $t-1$ 个 IdP 节点与恶意 RP 合谋，不能推广为整个集群与 RP 合谋。
- 表 4 在广域网、10 个节点、门限 5 时，令牌请求及构建与验证分别为 756 和 254 ms，UPPRESSO 为 745 和 244 ms。上表的 $s$ 是登录随机量，与这里的门限 $t$ 无关。

### 3. Lin 等直接推广了身份转换方法

Jingqiang Lin、Baitao Zhang、Wei Wang、Quanwei Cai、Jiwu Jing、Huiyang He，[Understanding the Identity-Transformation Approach in OIDC-Compatible Privacy-Preserving SSO Services](https://arxiv.org/abs/2506.01325v3)。2025 年 6 月首发，2026 年 10 月 6 日更新至 v3，以下按该预印本编号。UPPRESSO 为参考文献 [27]。

- [§3.3](https://arxiv.org/pdf/2506.01325v3#page=3)讨论如何减少授权码流程中对临时 RP 身份的重复计算，并将匿名 RP 认证与令牌兑换结合。
- [§4，尤其表 3 及其后讨论](https://arxiv.org/pdf/2506.01325v3#page=9)将身份转换推广到一般 OPRF 框架，区分是否核验临时 RP 身份时所需的性质。作者给出了可选构造，同时明确保留对部署的限制，没有推荐直接以 DYHE 或 2HashRSA 方案替换原构造。
- [§5](https://arxiv.org/pdf/2506.01325v3#page=10)说明 BISON、OPPID 和 UPPRESSO 共享盲化生成站点假名的思想。作者也在[个人论文列表](https://lin-jingqiang.github.io/full-pub.html)中将本篇与原文列在同一研究项目下。

### 4. ARPSSO 的逐式对应最清楚，引用时应区分技术关系和作者归因

Junlin He、Lingguang Lei、Yuewu Wang、Pingjian Wang、Jiwu Jing，[ARPSSO: An OIDC-Compatible Privacy-Preserving SSO Scheme Based on RP Anonymization](https://link.springer.com/chapter/10.1007/978-3-031-70890-9_14)，ESORICS 2024，268–288 页。

- [本地全文](/Users/guochengqian/Zotero/storage/53AA36GK/2024_ARPSSO_OIDC_Compatible_RP_Anonymization.pdf)第 8–9 页 §4、图 2(b) 给出了 $h^k\rightarrow h^{ku}\rightarrow h^u$。第 18–19 页 §8 表 2 及正文引用 UPPRESSO，讨论了随机化 RP 标识之后的 RP 认证问题。Springer 页面列为 [25]，本地稿列为 [26]，均指向 arXiv:2110.10396。
- [Lin 等 §3.3 和脚注 2](https://arxiv.org/pdf/2506.01325v3#page=3)明确指出，ARPSSO 将 UPPRESSO 的身份转换集成进授权码流程，称前两步为 RP anonymization 和 user identity mix-up。其协议加入匿名凭证支持的 RP 认证及受信任的浏览器转发。
- [UPPRESSO v1 第 13 页](https://arxiv.org/pdf/2110.10396v1#page=13)已经讨论授权码流程。更准确的表述是 ARPSSO 给出了具体协议和原型。没有在 ARPSSO 的设计段落中找到作者直接宣称以 UPPRESSO 为起点的句子。

## 容易误计的工作

- **BISON**。Jakob Heher、Stefan More、Lena Heimberger，[BISON: Blind Identification with Stateless scOped pseudoNyms](https://doi.org/10.1145/3708821.3733890)，ASIA CCS 2025。[第 5 页](https://tugraz.elsevierpure.com/ws/portalfiles/portal/101349958/3708821.3733890.pdf#page=5)的盲化、计算、去盲与原方案对应，但[第 12 页 §5](https://tugraz.elsevierpure.com/ws/portalfiles/portal/101349958/3708821.3733890.pdf#page=12)引用 [31] 时明确用了 “independently”。可用于比较同类变换，不宜用作作者承认继承的证据。
- **[UPPIT §3.1](https://arxiv.org/pdf/2612.13248#page=4)**。IdP 持有稳定的用户与隐藏 RP 的关系假名，用于限制同一用户的账户数量。这里的门限指账户数量上限。论文引用 UPPRESSO，但未找到沿用上述三步转换的直接证据。
- **[MISO](https://arxiv.org/pdf/2305.06833)** 通过可信执行环境中的中介分配假名。[面向智能体的链式身份方案 §4.2.1](https://www.journalofcybersec.cn/CN/10.20172/j.issn.2097-3136.260734)由本地长期主密钥、盐和服务域派生假名。两者都引用 UPPRESSO，均未按上述过程生成站点账户。

## 检索范围与复核入口

检索词包括 UPPRESSO、2110.10396、identity transformation、RP anonymization、user identity mix-up、oblivious pairwise pseudonyms、身份转换和门限 IdP。文献筛选覆盖 2017–2026 年，重点追溯 2021 年 10 月首版公开之后的工作。第 0 轮检索 2020–2026 年 IEEE S&P、ACM CCS、USENIX Security 和 NDSS 的相关记录，未确认符合条件的直接后续工作。第 1 轮从 [UPPRESSO 的 OpenAlex 引用清单](https://api.openalex.org/works?filter=cites:W3206647784&per_page=50&select=id,title,doi)与中英文全文补充检索中得到三篇明确继承和一篇有逐式证据的扩展。第 2 轮回查相关工作的参考文献、被引和中英文题名，新增符合条件的工作为零。

OpenAlex 的[原始记录](https://openalex.org/W3206647784)在检索当日显示被引 19 次，接口列出 17 条记录，中文门限论文另由期刊全文核实。Semantic Scholar 接口限流。本次结果以可复核的公开论文及本地全文为限，不主张覆盖全部引用。OpenAlex 当日被引数为 [ARPSSO 7](https://openalex.org/W4402278831)、[OPPID 6](https://openalex.org/W4408216028)、[Lin 等 2](https://openalex.org/W4416843433)、[BISON 5](https://openalex.org/W4413176157)。中文门限论文未取得同口径计数。

现有 `ref.bib` 已含 `ARPSSO`、`understanding-arxiv` 和 `uppresso-arxiv`。另附[补充 BibTeX](UPPRESSO-identity-transformation-supplement.bib)，包括 OPPID、沈昕等的门限方案，以及供比较的 BISON。
