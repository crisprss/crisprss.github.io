---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Hello👋! I'm <strong>Bocheng Xiang</strong>, a third-year Ph.D. student in the
<a href="https://secsys.fudan.edu.cn/">System and Software Security Laboratory</a>
at Fudan University, advised by Prof. <a href="https://yuanxzhang.github.io/">Yuan Zhang</a>.
I was the speaker in DEF CON / Blackhat USA / Europe, PoC, and Re//verse, offbyone. I am also the captain of Whitzard, the CTF team of Fudan University, and a former member of <a href="https://ctftime.org/team/87469/">Dubhe</a>.

My research interests span <strong>operating system security</strong>, <strong>web security</strong>, and <strong>agent security</strong>. To date, I have published six papers at top-tier security conferences, in <em>USENIX Security、NDSS、CCS</em>. In addition to academic research, I have discovered hundreds of high-impact 0-day vulnerabilities, which have been acknowledged in security advisories by major technology companies, including Apple, Microsoft, Intel, HP, Tencent, and VMware. Many of these vulnerabilities have received monetary rewards, with my total bug bounty earnings exceeding <strong>$100,000</strong>.  
Here is my CVE list: [CVEs of BoCheng Xiang](https://github.com/crisprss/CVEs)

# 🔥 News

<div class="news-scroll" role="region" aria-label="Latest news">
  <div class="news-scroll__topbar">
    <span class="news-scroll__hint">Research &amp; Activity Log</span>
    <span class="news-scroll__meta">18 updates &middot; scroll &#8595;</span>
  </div>

  <div class="news-scroll__viewport" tabindex="0" aria-label="Scrollable news list" markdown="1">
- <time class="news-card__date" datetime="2026-12">Dec 2026</time> 🎉 One paper accepted by <strong>ICLR 2027</strong>. shout out to Dr.Fengyu!!
- <time class="news-card__date" datetime="2026-11">Nov 2026</time> 🎉 Very honored to have a talk in <a href="https://hexhive.epfl.ch/">HexHive Team</a> at EPFL!
- <time class="news-card__date" datetime="2026-10">Oct 2026</time> 🎉 One talk about TrustInstaller Service LPE in Windows accepted by <strong>PoC 2026</strong>! See you in Seoul, South Korea! [[Talk Abstract](https://powerofcommunity.net/talk/2026/trustfall)]
- <time class="news-card__date" datetime="2026-09">Sep 2026</time> 🎉 I am so honored to have been selected for the <a href="https://www.sigsac.org/ccs/CCS2026/call-for/call-for-young-scholars-development-program.html">ACM CCS 2026 Young Scholars Development Program (YSDP)</a>.
- <time class="news-card__date" datetime="2026-09">Sep 2026</time> 🎉 Our team get ¥40000+ bug bounty in <a href="https://twcup.cverc.org.cn/">Tianwang Cup</a>
- <time class="news-card__date" datetime="2026-06">Jun 2026</time> 🎉 Talk also accepted at <a href="https://media.defcon.org/DEF%20CON%2034/DEF%20CON%2034%20presentations">DEF CON 34</a>: "Chaining Logical Bugs for Reliable Windows LPE"!
- <time class="news-card__date" datetime="2026-06">Jun 2026</time> 🎉 One talk about "Kernel and Userland Logic LPE in Windows" accepted by <strong>offbyone</strong>! See you in Singapore! [[Talk Abstract](https://offbyone.sg/talk/bochengxiang-heechankim)]
- <time class="news-card__date" datetime="2026-05">May 2026</time> 🎉 One paper accepted by <strong>ACM CCS 2026</strong>, hope to see you in the Hague!
- <time class="news-card__date" datetime="2026-04">Apr 2026</time> 🎉 Two paper accepted by <strong>ACM CCS 2026</strong>, shout out to Dr. Piaoling!
- <time class="news-card__date" datetime="2026-01">Jan 2026</time> 🎉 One talk about "reverse engineering of ALPC" accepted by <strong>RE//verse 2026</strong>! See you in Orlando, US! [[Talk Abstract](https://reverse-2026.sessionize.com/session/1076809)]
- <time class="news-card__date" datetime="2025-12">Dec 2025</time> 🎉 One paper accepted by <strong>NDSS 2026</strong>, hope to see you in San Diego!
- <time class="news-card__date" datetime="2025-12">Dec 2025</time> 🎉 Got first prize (No. 5) at <a href="https://cpipc.acge.org.cn/cw/hp/2c90800c8093eef401809d33b36f0652#contest-news">4th China Postgraduate Cybersecurity Innovation</a> with 「Whitzard」
- <time class="news-card__date" datetime="2025-10">Oct 2025</time> 🎉 One talk about Link Following Attack accepted by <strong>PoC 2025</strong>! See you in Seoul, South Korea! [[Talk Abstract](https://powerofcommunity.net/2025/talk/bocheng-xiang-heechan-kim.html)]
- <time class="news-card__date" datetime="2025-09">Sep 2025</time> 🎉 One talk about LLM agent security accepted by <strong>BlackHat Europe 2025</strong>! [[Talk Abstract](https://www.blackhat.com/eu-25/briefings/schedule/index.html#make-agent-defeat-agent-automatic-detection-of-taint-style-vulnerabilities-in-llm-based-agents-48117)]
- <time class="news-card__date" datetime="2025-07">Jul 2025</time> 🎉 I've made <a href="https://msrc.microsoft.com/blog/2025/07/congratulations-to-the-msrc-2025-most-valuable-security-researchers/"><strong>2025 MSRC MVR</strong></a>!
- <time class="news-card__date" datetime="2025-06">Jun 2025</time> 🎉 One paper received <font color="#B00C00">Honorable Mention Award</font> at <strong>USENIX Security 2025</strong>!
- <time class="news-card__date" datetime="2025-05">May 2025</time> 🎉 One talk accepted by <strong>BlackHat USA 2025</strong>! [[Talk Abstract](https://www.blackhat.com/us-25/briefings/schedule/#detecting-taint-style-vulnerabilities-in-microservice-structured-web-applications-46427)]
- <time class="news-card__date" datetime="2024-12">Dec 2024</time> 🎉 One paper accepted by <strong>USENIX Security 2025</strong>!
- <time class="news-card__date" datetime="2024-08">Aug 2024</time> 🎉 I've made <a href="https://msrc.microsoft.com/blog/2024/08/congratulations-to-the-msrc-2024-most-valuable-security-researchers/"><strong>2024 MSRC MVR</strong></a>!

</div>
</div>


# 📝 Publications 
<span style="background-color:#1f4e78; color:white; padding:2px 6px; border-radius:4px; font-size:0.9em;">CCS'26</span> **From Fix to Flaw: Understanding and Revealing Incomplete Patches for Link Following Vulnerabilities** [[PDF](/paper/linkdiff.pdf)]  
<u>Bocheng Xiang</u>, Yuan Zhang, Hao Huang, Youkun Shi.  
*In Proceedings of the 33rd ACM Conference on Computer and Communications Security (CCS), November 2026. <span style="color:#b30000;">(CCF-A)</span>  

<span style="background-color:#1f4e78; color:white; padding:2px 6px; border-radius:4px; font-size:0.9em;">CCS'26</span> **PHPBench: Automated Generation of Verifiable and Hierarchical Benchmarks for PHP Web Fuzzing** [To be appeared]  
Youkun Shi, Yuan Zhang, Lei Zhang, Jiarun Dai, Tianhao Bai, Fengyu Liu, <u>Bocheng Xiang</u>, Xiapu Luo, Min Yang.  
*In Proceedings of the 33rd ACM Conference on Computer and Communications Security (CCS), November 2026. <span style="color:#b30000;">(CCF-A)</span>  


<span style="background-color:#1f4e78; color:white; padding:2px 6px; border-radius:4px; font-size:0.9em;">CCS'26</span> **Reproducing Web Application Vulnerabilities with Patch-Guided Routing Inference and Sink Exploration** [To be appeared]  
Youkun Shi, Yuan Zhang, Feng Xue, Jiarun Dai, Lei Zhang, Fengyu Liu, <u>Bocheng Xiang</u>, Xiapu Luo.  
*In Proceedings of the 33rd ACM Conference on Computer and Communications Security (CCS), November 2026. <span style="color:#b30000;">(CCF-A)</span>  

<span style="background-color:#1f4e78; color:white; padding:2px 6px; border-radius:4px; font-size:0.9em;">NDSS'26</span> **LinkGuard: A Lightweight State-Aware Runtime Guard Against Link Following Attacks in Windows File System** [[PDF](/paper/linkguard.pdf)][[Code](https://zenodo.org/records/17481221)]  
<u>Bocheng Xiang</u>, Yuan Zhang, Hao Huang, Fengyu Liu, Youkun Shi.  
*In Proceedings of the 33rd Network and Distributed System Security Symposium (NDSS), San Diego, CA, USA, Feb 23-27, 2026. <span style="color:#b30000;">(CCF-A)</span>  

<span style="background-color:#1f4e78; color:white; padding:2px 6px; border-radius:4px; font-size:0.9em;">USENIX Security'25</span> **Pig in a Poke: Automatically Detecting and Exploiting Link Following Vulnerabilities in Windows File Operations** [[PDF](/paper/linkzard-security25.pdf)] [[Code](https://zenodo.org/records/15617437)]  
<u>Bocheng Xiang</u>, Yuan Zhang, Fengyu Liu, Hao Huang, Zihan Lin, Min Yang.  
*In Proceedings of the 34th USENIX Security Symposium (USENIX Security)*, August 2025. <span style="color:#b30000;">(CCF-A)</span>  
**<font color="#B00C00">&#9733; <a href="https://www.usenix.org/sites/default/files/sec25_honorable_mentions.pdf">Honerable Mention Award</a> (6.1%=25/407)</font>** [AR: 17.1%=407/2385]

<span style="background-color:#1f4e78; color:white; padding:2px 6px; border-radius:4px; font-size:0.9em;">USENIX Security'25</span> **Effective Directed Fuzzing with Hierarchical Scheduling for Web Vulnerability Detection** [[PDF](/paper/WDFuzz-security25.pdf)] [[Code](https://zenodo.org/records/15128608)]  
Zihan Lin, Yuan Zhang, Jiarun Dai, Xinyou Huang, <u>Bocheng Xiang</u>, Guangliang Yang, Letian Yuan, Lei Zhang, Fengyu Liu, Tian Chen, Min Yang.  
*In Proceedings of the 34th USENIX Security Symposium (USENIX Security)*, August 2025. <span style="color:#b30000;">(CCF-A)</span> 

<!-- # 🎖 Honors and Awards
- *2025.05*: Distinguished Paper Award, S&P 2025 (<1% submission)
 
- *2022.09*: 1st Place of The 13th National College Student Information Security Contest (Final Round) 🏆
-->

# 💬 Conferences 
[2025.08] <a href="https://blackhat.com/us-25/briefings/schedule/#detecting-taint-style-vulnerabilities-in-microservice-structured-web-applications-46427">Detecting Taint-Style Vulnerabilities in Microservice-Structured Web Applications</a>  <strong>Blackhat USA 2025</strong>, Slide: [Here](https://i.blackhat.com/BH-USA-25/Presentations/USA-25-Liu-Detecting-Taint-Style-Vulnerabilities-in-Microservice-Structured-Web-Applications.pdf)

[2025.11] <a href="https://powerofcommunity.net/2025/talk/bocheng-xiang-heechan-kim.html">Follow the Link: Building Full-Chain Local Privilege Escalation on Windows</a> <strong>PoC 2025</strong>

[2025.12] <a href="https://blackhat.com/eu-25/briefings/schedule/#make-agent-defeat-agent-automatic-detection-of-taint-style-vulnerabilities-in-llm-based-agents-48117">Make Agent Defeat Agent: Automatic Detection of Taint-Style Vulnerabilities in LLM-based Agents</a> <strong>Blackhat Europe 2025</strong>, Slide: [Here](https://i.blackhat.com/BH-EU-25/eu-25-FengyuLiu-Make-Agent-Defeat-Agent-Autom.pdf)

[2026.3] <a href="https://reverse-2026.sessionize.com/session/1076809">Reverse-Engineering Windows Services for Full-Chain LPE</a> <strong>Re//verse 2026</strong> , Youtube Video: [Here](https://www.youtube.com/watch?v=kGZp64sYQvM&t=19s)

[2026.8] <a href="https://defcon.org/html/defcon-34/dc-34-speakers.html#content_66671">Chaining Logical Bugs for Reliable Windows LPE</a> <strong>DEFCON 34</strong> , Vegas, USA.

[2026.9] <a href="https://offbyone.sg/talk/bochengxiang-heechankim">Chaining Logical Bugs for Reliable Windows LPE</a> <strong>Offbyone 2026</strong> , TBA.



# 📖 Educations
- Ph.D. in National Security, 2023-2028 <em>(expected)</em>
2023.09 - now, Ph.D, <a href="https://www.fudan.edu.cn/">Fudan University</a>, School of Computer Science.

- Bachelor in Cyberspace Security, 2019-2023
<a href="https://scss.bupt.edu.cn/">School of Cyberspace Security</a>, <a href="https://www.bupt.edu.cn/">Beijing University of Posts and Telecommunications</a>

# 🏅 Rewards
- [Sep. 2026] Selected for the <a href="https://www.sigsac.org/ccs/CCS2026/call-for/call-for-young-scholars-development-program.html">ACM CCS 2026 Young Scholars Development Program (YSDP)</a>
- [May. 2026] Got 🏅 at <a href="http://www.ccsssc.com/">The 9th China University Intelligent Robot Innovation Competition - Software System Security Competition </a> with 「复旦大学攻防赛1队」
- [Dec. 2025] Got first prize(No.5) at <a href="https://cpipc.acge.org.cn//pw/detail/2c9080189ac2d288019ade60232218a1">4rd China Postgraduate Cybersecurity Innovation</a> with 「Whitzard」
- [Jul. 2025] Got first prize at <a href="http://www.ciscn.cn/upload/file/20250723/1753252788961904.pdf">18th National College Student Information Security Competition</a> with 「Whitzard」
- [May. 2025] Got 🏅 at <a href="http://www.ccsssc.com/notice?id=1924760535486386176">18th National College Student Software Innovation Competition</a> with 「复旦大学攻防赛1队」
- [Dec. 2024] Got first prize(No.4) at <a href="https://cpipc.acge.org.cn/sysFile/downFile.do?fileId=3955890483b04ef59f15fccb89d4a535">3rd China Postgraduate Cybersecurity Innovation</a> with 「Whitzard」
- [Jul. 2024] Got 🥉 at 9th <a href="https://shwas.dhu.edu.cn/2024/0704/c23272a348194/page.htm">Shanghai University Student Cybersecurity Competition</a> with 「Whitzard」
- [Jul. 2024] Got 🥉 at <a href="http://www.ciscn.cn/announcement/view/357">17th National College Student Information Security Competition</a> with 「Whitzard」
- [Aug. 2023] Got 🏅 at <a href="https://www.freebuf.com/news/376231.html">2023 "Peak Geek" Cybersecurity Skills Challenge</a> with 「小学生」
- [Dec. 2022] Got 🏅 at <a href="https://mp.weixin.qq.com/s/qyvl5Ny6zWCA5n1cEItEfQ">5th "Qiangwang" (cyberspace power) International Elite Challenge on Cyber Mimic Defense</a> with 「Dubhe」
- [Oct. 2021] Got 🏅 at XCTF-SCTF2021 with 「Dubhe」
- [Sep. 2021] Got 🥈 at TCTF2021 Rising Star with 「emmmm」


# 💻 Internships
- 2022.04 - 2023.09, <a href="https://keenlab.tencent.com/">Keen Lab</a>, Tencent, China.
- 2021.07 - 2021.10, Security Strategy Research Team, <a href="https://www.chaitin.cn/">Chaitin</a>, China.


# 📖 Services

## Journal Reviewers

- ACM Transactions on Software Engineering and Methodology (TOSEM)
