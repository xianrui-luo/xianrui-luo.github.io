---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="home-page-content" markdown="1">

I am a Shuimu Scholar and postdoctoral researcher at Tsinghua University, working with Prof. [Dongping Fang](https://www.civil.tsinghua.edu.cn/cmen/info/1092/1394.htm). My research focuses on multimodal language models, 3D vision, and construction automation.

I received my bachelor's degree in Automation and my PhD in Artificial Intelligence from Huazhong University of Science and Technology, where I worked with Prof. [Zhiguo Cao](https://openreview.net/profile?id=~Zhiguo_Cao1) at the Key Laboratory of Image Processing and Intelligent Control.

## Employment

<ul class="experience-list experience-list--compact">
  <li class="experience-item">
    <div class="experience-item__body">
      <div class="experience-item__topline">
        <h3>Postdoctoral Researcher | Institute of Future Cities and Infrastructures, Tsinghua University</h3>
      </div>
      <div class="experience-item__details">
        <p>Aug 2025 - Now | Advisor: <a href="https://www.civil.tsinghua.edu.cn/cmen/info/1092/1394.htm">Prof. Dongping Fang</a>.</p>
      </div>
    </div>
  </li>

  <li class="experience-item">
    <div class="experience-item__body">
      <div class="experience-item__topline">
        <h3>Project Officer | S-Lab for Advanced Intelligence, Nanyang Technological University</h3>
      </div>
      <div class="experience-item__details">
        <p>Nov 2023 - Nov 2024 | Advisor: <a href="https://guosheng.github.io/">Prof. Guosheng Lin</a>.</p>
      </div>
    </div>
  </li>
</ul>

<div class="home-news__heading" markdown="0">
  <h2 id="home-news-title">News</h2>
  <button id="home-news-toggle" type="button" aria-controls="home-news-list" hidden>Show all news</button>
</div>

<div class="home-news__list" id="home-news-list" role="region" aria-labelledby="home-news-title" markdown="1">

- [2026-06] One paper published in Advanced Engineering Informatics.
- [2025-11] Two papers accepted by AAAI 2026.
- [2025-02] One paper accepted by IEEE TPAMI 2025.
- [2024-11] One paper accepted by IEEE TPAMI 2024.
- [2024-07] One paper accepted by ECCV 2024.
- [2023-07] One paper accepted by ICCV 2023.
- [2023-06] Won Winner Award in "NTIRE 2023 Bokeh Effect Transformation Challenge".
- [2023-04] One paper accepted by CVPR 2023 Workshops.
- [2022-11] One paper accepted by IEEE TCSVT 2023.
- [2022-08] One paper accepted by Information Fusion 2023.
- [2022-07] One paper accepted by ECCV 2022.
- [2022-03] One paper accepted by CVPR 2022 as an oral presentation.
- [2020-07] One paper accepted by ECCV 2020 Workshops.
- [2020-07] Won Runner-Up Award in "AIM 2020 Challenge on Rendering Realistic Bokeh".

</div>

<script>
  (() => {
    const toggle = document.getElementById('home-news-toggle');
    const news = document.getElementById('home-news-list');

    function setExpanded(expanded) {
      news.classList.toggle('home-news__list--scroll', !expanded);
      news.tabIndex = expanded ? -1 : 0;
      if (!expanded) {
        news.scrollTop = 0;
      }
      toggle.setAttribute('aria-expanded', String(expanded));
      toggle.textContent = expanded ? 'Show less news' : 'Show all news';
    }

    setExpanded(false);
    toggle.hidden = false;
    toggle.addEventListener('click', () => {
      setExpanded(toggle.getAttribute('aria-expanded') !== 'true');
    });
  })();
</script>

{% include selected-publications.html %}

## Honors and Awards

* **National Scholarship (Top 1%)**, *Huazhong University of Science and Technology*, 2024
* **Merit Student (Top 5%)**, *Huazhong University of Science and Technology*, 2016, 2023
* **Outstanding Graduates**, *Huazhong University of Science and Technology*, 2020, 2025
{: .honors-list role="list" }

## Academic Service

**Conference Reviewer** of CVPR, ICCV, ECCV, ACMMM, WACV, AAAI, Eurographics

**Journal Reviewer** of IEEE TCSVT, Automation in Construction, CVIU

</div>
