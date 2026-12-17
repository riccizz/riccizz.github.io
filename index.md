---
layout: home
title: Yichi Zhang
---

## About me
<div class="about-section">
    <div class="about-text">
        <p>
            Hi! I am a third-year Ph.D. student in Electrical and Computer Engineering at the University of Illinois at Urbana-Champaign (UIUC), advised by <a href="https://zhizhenz.ece.illinois.edu/">Prof. Zhizhen (Jane) Zhao</a>. I also closely collaborate with <a href="https://www.alexander-schwing.de/">Prof. Alexander Schwing</a>. Prior to this, I obtained dual bachelor's degrees in Computer Engineering — a B.Eng. from Zhejiang University and a B.S. from UIUC.
        </p>
        <p>
            My research lies at the intersection of <strong>generative AI and computer vision</strong>, with a focus on developing novel diffusion and flow-based models and applying them to imaging sciences and inverse problems. Recently, I have been exploring <strong>discrete diffusion</strong> for text generation, structured reasoning, and text-to-image generation.
        </p>
        <p>
            Email: <a href="javascript:void(0);">yichi5@illinois.edu</a>
        </p>
    </div>
    <div class="about-image">
        <img src="{{ '/assets/images/portfolio.jpg' | relative_url }}" alt="Profile Picture">
    </div>
</div>
<!-- <div class="social-icons">
    <a href="https://scholar.google.com/citations?user=yourID" target="_blank">
        <img src="/assets/icons/google_scholar.svg" alt="Google Scholar">
    </a>
    <a href="https://github.com/riccizz" target="_blank">
        <img src="/assets/icons/github.svg" alt="GitHub">
    </a>
    <a href="https://www.linkedin.com/in/yichi-zhang-b5989821b/" target="_blank">
        <img src="/assets/icons/linkedin.svg" alt="LinkedIn">
    </a>
    <a href="https://x.com/riccizz0045" target="_blank">
        <img src="/assets/icons/twitter.svg" alt="Twitter">
    </a>
</div> -->

---

## News {#news}
<div class="news-section">
    <ul class="news-list">
        <li>
            <span class="news-date">Dec. 2025</span>
            <span><a href="https://riccizz.github.io/HRF_coupling/" target="_blank">HRF coupling</a> was accepted to ICLR 2027;</span>
        </li>
        <li>
            <span class="news-date">May 2026</span>
            <span>Passed my preliminary exam;</span>
        </li>
        <li>
            <span class="news-date">Apr. 2026</span>
            <span>Joined Apple as a Visiting Research Scientist;</span>
        </li>
        <li>
            <span class="news-date">Jan. 2025</span>
            <span><a href="https://riccizz.github.io/HRF/" target="_blank">HRF</a> was accepted to ICLR 2025;</span>
        </li>
        <li>
            <span class="news-date">Jan. 2025</span>
            <span><a href="https://riccizz.github.io/FIG/" target="_blank">FIG</a> was accepted to ICLR 2025;</span>
        </li>
    </ul>
</div>

---

## Selected Publications {#projects}
<div class="projects">
    {% assign sorted_projects = site.projects | sort: "weight" | reverse %}
    {% for project in sorted_projects %}
        {% include project-card.html project=project %}
    {% endfor %}
</div>

---
