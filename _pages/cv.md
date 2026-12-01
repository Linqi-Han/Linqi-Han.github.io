---
layout: single
title: "About Me"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
  - /cv-json/
  - /resume-json
---

<div class="academic-profile">
  <p class="academic-profile__lead">Hi, I'm <strong>Linqi Han</strong> (<span lang="zh-Hans">韩林琦</span>)! I'm a first-year master's student at Tianjin University and a member of the Deep Reinforcement Learning Lab.</p>
  <p>I'm interested in embodied intelligence, Agentic Robotics, world models, and vision-language-action (VLA) models. You can reach me at <a href="mailto:{{ site.author.email | escape }}">{{ site.author.email | escape }}</a>.</p>

  <section class="academic-profile__section" aria-labelledby="education">
    <h2 id="education">Education</h2>
    <div class="academic-profile__schools">
      <article class="academic-profile__school">
        <img class="academic-profile__seal" src="{{ '/images/tianjin-university-seal.png' | relative_url }}" width="64" height="64" alt="" />
        <div>
          <h3>Tianjin University</h3>
          <p><a href="https://scs.tju.edu.cn/">School of Computer Software</a></p>
          <p>Master's student · 2026–Present</p>
          <p>Graduate advisor <a href="http://rl.beiyang.ren/">Prof. Jianye Hao</a></p>
        </div>
      </article>
      <article class="academic-profile__school">
        <img class="academic-profile__seal academic-profile__seal--sdu" src="{{ '/images/shandong-university-seal.png' | relative_url }}" width="64" height="64" alt="" />
        <div>
          <h3>Shandong University</h3>
          <p><a href="https://www.en.sc.sdu.edu.cn/About.htm">School of Software</a></p>
          <p>Bachelor's degree with honors (Top 5%) · Sep 2022–Jun 2026</p>
          <p>Undergraduate advisor <a href="https://faculty.sdu.edu.cn/gongyongshun/zh_CN/index.htm">Prof. Yongshun Gong</a></p>
        </div>
      </article>
    </div>
    <dl class="academic-profile__facts" aria-label="Undergraduate academic record">
      <div><dt>Undergraduate GPA</dt><dd>94.27 / 100</dd></div>
      <div><dt>Major rank</dt><dd>1 / 66</dd></div>
      <div><dt>A-grade courses</dt><dd>62</dd></div>
    </dl>
  </section>

  <section class="academic-profile__section" aria-labelledby="publications">
    <h2 id="publications">Selected Publications</h2>
    {% include research-publications.html %}
  </section>

  <section class="academic-profile__section" aria-labelledby="honors">
    <h2 id="honors">Honors &amp; Awards</h2>
    <ul class="academic-profile__awards">
      <li><span>Tianjin University First-Class Academic Scholarship</span><strong>Rank 9 / 154</strong></li>
      <li><span>Shandong University Outstanding Graduate</span></li>
      <li><span>National Scholarship</span><strong>Rank 2 / 473</strong></li>
      <li><span>Shandong University Outstanding Student Award, First Prize</span><strong>Rank 1 / 66</strong></li>
      <li><span>Shandong University Merit Student</span><strong>Rank 1 / 66</strong></li>
      <li>
        <div>
          <span>Shandong University Special Talent Scholarship (4 categories)</span>
          <ul class="academic-profile__award-categories">
            <li>Entrepreneurial Practice · <strong>First Prize</strong></li>
            <li>Aesthetic Literacy · <strong>First Prize</strong></li>
            <li>Research and Innovation · <strong>Second Prize</strong></li>
            <li>Physical Literacy · <strong>Second Prize</strong></li>
          </ul>
        </div>
      </li>
    </ul>
  </section>
</div>
