---
layout: single
title: "Academic CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
  - /cv-json/
  - /resume-json
---

<div class="academic-profile">
  <p class="academic-profile__lead"><strong>Linqi Han</strong> <span lang="zh-Hans">韩林琦</span> · First-year master's student at Tianjin University</p>

  <section class="academic-profile__section" aria-labelledby="education">
    <h2 id="education">Education</h2>
    <div class="academic-profile__schools">
      <article class="academic-profile__school">
        <img class="academic-profile__seal" src="{{ '/images/tianjin-university-seal.png' | relative_url }}" width="64" height="64" alt="" />
        <div>
          <h3>Tianjin University</h3>
          <p><a href="https://scs.tju.edu.cn/">School of Computer Software</a></p>
          <p>Master's student · 2026–Present</p>
          <p>Graduate advisor <a href="https://faculty-cn.tju.edu.cn/HAOJIANYE/en/index.htm">Prof. Jianye Hao</a></p>
        </div>
      </article>
      <article class="academic-profile__school">
        <img class="academic-profile__seal academic-profile__seal--sdu" src="{{ '/images/shandong-university-seal.png' | relative_url }}" width="64" height="64" alt="" />
        <div>
          <h3>Shandong University</h3>
          <p><a href="https://www.en.sc.sdu.edu.cn/About.htm">School of Software</a></p>
          <p>Bachelor's degree in Data Science and Big Data Technology · Sep 2022–Jun 2026</p>
          <p>Undergraduate advisor <a href="https://faculty.sdu.edu.cn/gongyongshun/en/index.htm">Prof. Yongshun Gong</a></p>
        </div>
      </article>
    </div>
    <dl class="academic-profile__facts" aria-label="Undergraduate academic record">
      <div><dt>Undergraduate GPA</dt><dd>94.27 / 100</dd></div>
      <div><dt>Major rank</dt><dd>1 / 66</dd></div>
      <div><dt>Credits earned</dt><dd>194</dd></div>
    </dl>
  </section>

  <section class="academic-profile__section" aria-labelledby="publications">
    <h2 id="publications">Selected Publications</h2>
    {% include research-publications.html %}
  </section>

  <section class="academic-profile__section" aria-labelledby="honors">
    <h2 id="honors">Honors &amp; Awards</h2>
    <ul class="academic-profile__awards">
      <li><span>First-Class Graduate Scholarship</span><strong>Rank 9 / 154</strong></li>
      <li><span>National Scholarship <small>Dec 2024</small></span><strong>Rank 2 / 473</strong></li>
      <li><span>Shandong University Outstanding Student Award, First Prize <small>Nov 2023, Nov 2024</small></span></li>
      <li><span>Shandong University Merit Student <small>Nov 2023, Nov 2024</small></span></li>
      <li><span>Chinese Mathematics Competition for College Students (16th), National Second Prize <small>Dec 2024</small></span></li>
      <li><span>Lanqiao Cup, Software Division, Shandong Regional First Prize <small>Apr 2024, May 2025</small></span></li>
      <li><span>China Undergraduate Mathematical Contest in Modeling, Shandong Regional First Prize <small>Nov 2023, Nov 2024</small></span></li>
      <li><span>National University Student Intelligent Car Race, East China Regional Second Prize <small>Aug 2025</small></span></li>
    </ul>
  </section>

  <section class="academic-profile__section" aria-labelledby="coursework">
    <h2 id="coursework">Selected Undergraduate Coursework</h2>
    <dl class="academic-profile__courses" aria-label="Course grades out of 100">
      <div><dt>Probability and Statistics</dt><dd>100</dd></div>
      <div><dt>Linear Algebra</dt><dd>100</dd></div>
      <div><dt>Data Structures</dt><dd>100</dd></div>
      <div><dt>Principles and Techniques of Compilers</dt><dd>99</dd></div>
      <div><dt>Non-Relational Databases</dt><dd>99</dd></div>
      <div><dt>Information Retrieval</dt><dd>99</dd></div>
      <div><dt>Foundations of Machine Learning</dt><dd>98</dd></div>
      <div><dt>Computer Organization and Architecture</dt><dd>98</dd></div>
      <div><dt>Advanced Mathematics II</dt><dd>98</dd></div>
      <div><dt>Database Systems</dt><dd>97</dd></div>
      <div><dt>Advanced Programming</dt><dd>97</dd></div>
      <div><dt>Discrete Mathematics II</dt><dd>97</dd></div>
      <div><dt>Numerical Computing</dt><dd>97</dd></div>
      <div><dt>Deep Learning and Applications</dt><dd>96</dd></div>
    </dl>
    <p class="academic-profile__secondary">English proficiency · CET-4 578 · CET-6 479</p>
  </section>

  <section class="academic-profile__section" aria-labelledby="research-experience">
    <h2 id="research-experience">Research Experience</h2>
    <div class="academic-profile__entries">
      <article>
        <h3>Embodied-R1.5</h3>
        <p class="academic-profile__secondary">Embodied foundation models · 2026</p>
        <p>Contributed to model evaluation and to building and cleaning the training data for a unified model for embodied reasoning.</p>
      </article>
      <article>
        <h3>Machine Learning and Data Mining Lab, Shandong University</h3>
        <p class="academic-profile__secondary">Undergraduate research assistant · Started Sep 2024</p>
        <p>Worked on tokenization for irregular multivariate time-series forecasting. Reproduced baselines, debugged models, prepared figures, contributed to the manuscript, and maintained the code repository.</p>
      </article>
    </div>
  </section>

  <section class="academic-profile__section" aria-labelledby="projects">
    <h2 id="projects">Selected Engineering Projects</h2>
    <div class="academic-profile__entries">
      <article>
        <h3>LLM-Assisted Video Meeting Platform</h3>
        <p class="academic-profile__secondary">Mar–Jun 2025</p>
        <p>Built a streaming meeting assistant with LangChain and DeepSeek-R1, added document retrieval using Milvus, and developed tools for meeting plans, summaries, and location-based attendance.</p>
      </article>
      <article>
        <h3>Face Recognition System</h3>
        <p class="academic-profile__secondary">Oct–Nov 2024</p>
        <p>Built a face verification pipeline with MTCNN and InceptionResnetV1 and integrated it into a Flask and Vue application with MongoDB-backed embedding storage.</p>
      </article>
      <article>
        <h3>E-Commerce Knowledge Graph</h3>
        <p class="academic-profile__secondary">Jul–Sep 2024</p>
        <p>Built a Neo4j graph to explore product and customer relationships and fine-tuned BERT for review sentiment analysis.</p>
      </article>
    </div>
  </section>
</div>
