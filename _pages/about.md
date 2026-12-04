---
permalink: /
title: "Anran Liu"
layout: jm
redirect_from:
  - /about/
  - /about.html
---
{% assign jmp = site.publications | where: "category", "jmp" | first %}
<section class="hero">
  <div class="hero-photo"><img src="/images/anran-liu.jpg" alt="Portrait of Anran Liu" width="210" height="262"></div>
  <div>
    <h1>Anran Liu<span class="zh" lang="zh">刘安然</span></h1>
    <p class="role">PhD Candidate in Economics, University of California, Davis</p>
    <p class="market">On the 2026–27 academic job market</p>
    <ul class="facts">
      <li><b>Fields</b> Labor Economics, Public Economics, Development Economics</li>
      <li><b>Committee</b> Giovanni Peri (chair), Diana Moreira, Arman Rezaee, Marianne Bitler, Ashish Shenoy</li>
      <li><b>Email</b> <a href="mailto:anrliu@ucdavis.edu">anrliu@ucdavis.edu</a></li>
    </ul>
    <p class="actions">
      <a class="btn btn-primary" href="/files/Liu_Anran_CV.pdf">CV (PDF)</a>
      {% if jmp.paperurl %}<a class="btn" href="{{ jmp.paperurl }}">Job Market Paper (PDF)</a>{% endif %}
      <a class="btn" href="/research/">Research</a>
    </p>
  </div>
</section>

<section class="section bio prose">
  <h2>About</h2>
  <p>I am a PhD candidate in Economics at the University of California, Davis. My research asks how distance, trust, and information keep people and firms from markets, and what policy and technology can do about it. Most of my work evaluates large national programs in rural China. My job market paper studies a program that moved 9.61 million people out of remote villages. Relocation raised adult wage employment by 20 percent and annual earnings by 38 percent, with the largest gains for households whose trip to the county seat fell the most. In other papers, I show that land titling works like a pension, letting older farmers rent out their land and leave the labor force, and that bringing e-commerce to rural counties raised household income by 12.4 percent while narrowing inequality. I also work on hospital spending in China, on air pollution and urban congestion, and on what happens to screening in credit and hiring when every applicant can submit a polished application.</p>
</section>

<section class="section">
  <h2>Job Market Paper</h2>
  <div class="jmp-card">
    <p class="eyebrow">Sole-authored</p>
    <h3><a href="{{ jmp.url }}">{{ jmp.title }}</a></h3>
    <div class="prose">{{ jmp.content }}</div>
    <p class="talks"><span>Presentations</span> {{ jmp.presented }}</p>
    <p class="actions">
      {% if jmp.paperurl %}<a class="btn btn-primary" href="{{ jmp.paperurl }}">Paper (PDF)</a>{% endif %}
      <a class="btn" href="/research/">Other research</a>
    </p>
  </div>
</section>

<section class="section">
  <h2>References</h2>
  <div class="refs">
    <div class="ref"><b>Giovanni Peri</b><span>Professor of Economics (Chair)</span><span>UC Davis</span></div>
    <div class="ref"><b>Diana Moreira</b><span>Associate Professor of Economics</span><span>UC Davis</span></div>
    <div class="ref"><b>Arman Rezaee</b><span>Associate Professor of Economics</span><span>UC Davis</span></div>
  </div>
  <p class="contacts">Contact details for references are in the <a href="/files/Liu_Anran_CV.pdf">CV</a>. <b>Placement Director:</b> Santiago Perez, <a href="mailto:seperez@ucdavis.edu">seperez@ucdavis.edu</a> · <b>Graduate Program Coordinator:</b> Kaitlin Aparicio, <a href="mailto:kaparicio@ucdavis.edu">kaparicio@ucdavis.edu</a></p>
</section>

<section class="section zh-bio" lang="zh">
  <h2>中文简介</h2>
  <p>我是加州大学戴维斯分校（UC Davis）经济学博士候选人，参加 2026–27 年度求职，研究领域为劳动经济学、公共经济学和发展经济学，导师为 Giovanni Peri。我的研究关注距离、信任和信息如何把人和企业挡在市场之外，以及政策和技术能做些什么。求职论文研究易地扶贫搬迁：这项政策把 961 万人从偏远村庄迁出，搬迁使成年人务工就业提高 20%，年收入提高 38%，到县城路程缩短最多的家庭收益最大。其他论文发现，土地确权的作用类似养老金，让年长的农民可以把地租出去、退出劳动；电子商务进农村使农户收入提高 12.4%，并缩小了收入差距。我也研究中国的医院支出、空气污染与城市拥堵，以及当每个申请人都能递交措辞完善的材料时，贷款机构和雇主的筛选会发生什么变化。</p>
</section>
