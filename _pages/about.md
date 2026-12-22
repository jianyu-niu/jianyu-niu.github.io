---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am currently a Research Fellow at [City University of Hong Kong](https://www.cityu.edu.hk/) (CityU), working with [Prof. Cong Wang](https://www.cs.cityu.edu.hk/~congwang/). Previously, I was a Research Assistant Professor at [Southern University of Science and Technology](https://www.sustech.edu.cn/en/) (SUSTech), working with [Prof. Yinqian Zhang](https://yinqian.org/) from 2021-2025. I received my Ph.D. degree from [The University of British Columbia](https://ok.ubc.ca/) (UBC) in Sep. 2021, under the supervision of [Prof. Chen Feng](https://engineering.ok.ubc.ca/about/contact/chen-feng/). 


## Research
My research interests lie in distributed systems and security, with a focus on emerging technologies including blockchain systems, confidential computing, and Agentic AI. My goal is to build trustworthy distributed infrastructures that remain secure, scalable, reliable, and confidential under increasingly dynamic and heterogeneous environments. Below are several representative research directions.

### Performance and Security Analysis
This project aims to analyze the security and performance of distributed systems, with a focus on the incentives of blockchains. Related analysis include selfish mining in Ethereum ([ICDCS'19](https://arxiv.org/abs/1901.04620)) and Bitcoin-NG ([Performance'20](https://arxiv.org/pdf/2001.05082.pdf)), chained HotStuff ([INFOCOM'21](https://arxiv.org/abs/2107.04947)/[TDSC'25]()),  Crystal (block withholding resilience, [TDSC'22](https://arxiv.org/abs/2312.00741)), Ethereum's private transactions ([ACSAC'24](https://jianyu-niu.github.io/)), chained BFT framework ([ToN'26](https://arxiv.org/pdf/2501.02970)/[TDSC'26](https://www.computer.org/csdl/journal/tq/5555/01/11592485/2hLQR8NLsUE)), Solana's PoH ([Security'26](https://www.usenix.org/conference/usenixsecurity26)).

###  Scalable BFT Consensus Design
This project aims to design simple and scalable BFT consensus protocols. Related works include Hermes (structured transmission, [TDSC'21](https://ieeexplore.ieee.org/document/9543565)), Fast-HotStuff (robust chained BFT, [TDSC'23](https://arxiv.org/abs/2010.11454)), Stratus (shared mempool, [ICDE'23](https://github.com/gitferry/bamboo-stratus)), EBFT (extreme simplicity, [TDSC'26]()/[Homepage](https://ebftalgorithm.github.io/)), Ladon/Orthrus/Hydra (multi-BFT consensus, [EuroSys'25](https://arxiv.org/abs/2409.10954)/[ICDE'25](https://arxiv.org/abs/2501.14732)/[ICDE'26](https://arxiv.org/abs/2511.05843)), and Manta (asynchronous DAG, [NSDI'27](https://www.usenix.org/conference/nsdi27/presentation/yu-mohan)).

### Distributed Confidential Computing
This project explores integrations of confidential computing and various distributed computing techniques like blockchains and Federated Learning. Related works include Engraft (confidential consensus, [CCS'22](https://dl.acm.org/doi/10.1145/3548606.3560639)), Narrator/Narrator-Pro (state continuity system, [CCS'22](https://dl.acm.org/doi/10.1145/3548606.3560620)/[TDSC'24](https://ieeexplore.ieee.org/abstract/document/10480251)), Achilles (TEE-assisted BFT, [EuroSys'25]()), TeeRollup/Mercury (Rollup/Bridge, [TC'25](https://arxiv.org/abs/2409.14647)/[TDSC'26](https://arxiv.org/abs/2409.14640)), Dist-FL (TEE-assisted FL, [TIFS'26](https://ieeexplore.ieee.org/abstract/document/11614556)), Fides (TEE-assisted DAG, [VLDB'26](https://dl.acm.org/doi/abs/10.14778/3836663.3836690)), and Raftel (Hybrid TEE-assisted BFT, [EuroSys'27](https://arxiv.org/abs/2609.09742)).

## News
* (2026/12) Our work on the security of TEE-assisted LLM inference has been accepted to ICLR'27.
* (2026/11) I'm delighted to receive the Distinguished Reviewer Award from [ACM SoCC'26](https://acmsocc.org/2026/).  
* (2026/08) Our work, *Raftel*, a hybrid TEE-assisted BFT, has been accepted to [EuroSys'27](https://arxiv.org/abs/2609.09742).
* (2026/07) Our work, *Manta*, a flexible asynchronous DAG framework, has been accepted to [NSDI'27](https://www.usenix.org/conference/nsdi27/presentation/yu-mohan).
* (2026/07) I am invited to serve as a PC member for [USENIX Security'27](https://www.usenix.org/conference/usenixsecurity27).
* (2026/06) Our work, *Fides*, a TEE-assisted DAG protocol, has been accepted to [VLDB'26](https://dl.acm.org/doi/abs/10.14778/3836663.3836690).
* (2026/05) Our work on *Solana PoH* security analysis has been accepted to [USENIX Security'26](https://www.usenix.org/conference/usenixsecurity26/presentation/feng).
* (2026/02) Our work, *Hydra*, a Multi-BFT protocol without global ordering, has been accepted to [ICDE'26]().


<details>
<summary><b>Older News</b></summary>

<ul>

<li>(2025/12) I am invited to serve as a PC member for <a href="https://acmsocc.org/2026/index.html">ACM SoCC'26</a>.</li>

<li>(2025/10) I am invited to serve as a PC member for <a href="https://www.sigsac.org/ccs/CCS2026/">ACM CCS'26</a>.</li>

<li>(2025/08) I am invited to serve as a PC member for <a href="https://www.usenix.org/conference/usenixsecurity26">USENIX Security'26</a> and <a href="http://ieee-icpads.org.cn/">IEEE ICPADS'25</a>.</li>

<li>(2025/03) Our work, <i>Orthrus</i>, a high-performance Multi-BFT protocol, has been accepted to <a href="">ICDE'25</a>.</li>

<li>(2025/01) Our work, <i>Achilles</i>, an efficient TEE-assisted BFT protocol, has been accepted to <a href="">EuroSys'25</a>.</li>

<li>(2024/11) I am invited to serve as a PC member for <a href="https://middleware-conf.github.io/2025/">ACM/IFIP Middleware'25</a>.</li>
  
  <li>(2024/11) Our work on side-channel attacks against KV-cache sharing has been accepted to <a href="https://www.ndss-symposium.org/ndss2025/">NDSS'25</a>.</li>

  <li>(2024/10) I am invited to serve as a PC member for <a href="https://www.sigsac.org/ccs/CCS2025/">ACM CCS'25</a>.</li>

  <li>(2024/08) I am invited to serve as a PC member for <a href="https://asiaccs2025.hust.edu.vn/">AsiaCCS'25</a>.</li>

  <li>(2024/07) Our work, <i>Ladon</i>, a high-performance Multi-BFT protocol, has been accepted to EuroSys'25.</li>

  <li>(2024/01) I am invited to serve as a PC member for <a href="https://www.sigsac.org/ccs/CCS2024/">ACM CCS'24</a>.</li>

  <li>(2022/08) Our works, <i>Narrator</i> and <i>ENGRAFT</i>, have been accepted to <a href="https://www.sigsac.org/ccs/CCS2022/">CCS'22</a>.</li>

  <li>(2022/08) Our work on robust shared mempool design has been accepted to <a href="https://icde2023.ics.uci.edu/">ICDE'23</a>.</li>
</ul>

</details>


Last updated: 2026/12.
