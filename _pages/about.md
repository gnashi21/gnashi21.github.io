---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
.rss-board {
  float: right;
  width: 300px;
  max-width: 42%;
  margin: 0.3em 0 1.2em 1.8em;
  border: 1px solid #d6dbe1;
  border-radius: 6px;
  overflow: hidden;
  font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
  box-shadow: 0 1px 3px rgba(0,0,0,0.06);
}
.rss-board__bar {
  background: linear-gradient(#fb923c, #2f62ee);
  color: #fff;
  padding: 8px 14px;
  font-weight: 700;
  letter-spacing: 0.04em;
  font-size: 0.9em;
  display: flex;
  align-items: center;
  gap: 8px;
}
.rss-board__bar .dot {
  width: 9px; height: 9px; border-radius: 50%;
  background: #fff; box-shadow: 0 0 0 3px rgba(255,255,255,0.35);
}
.rss-board__feed {
  max-height: 320px;
  overflow-y: auto;
  margin: 0;
  padding: 0;
  list-style: none;
  background: #fbfcfd;
}
.rss-board__feed li {
  padding: 10px 14px;
  border-bottom: 1px solid #eef1f4;
  font-size: 0.82em;
  line-height: 1.45;
}
.rss-board__feed li:last-child { border-bottom: none; }
.rss-board__feed .date {
  display: block;
  color: #2f62ee;
  font-weight: 700;
  margin-bottom: 2px;
}
.rss-board__feed .item { color: #3a424c; }
.rss-board__feed .item a { font-family: inherit; }

/* On phones: drop the float and move the board BELOW the about text */
@media (max-width: 768px) {
  .about-wrap { display: flex; flex-direction: column; }
  .about-wrap .about-text { order: 1; }
  .about-wrap .rss-board {
    order: 2;
    float: none;
    width: auto;
    max-width: none;
    margin: 2em 0 0;
  }
}
</style>

<div class="about-wrap" markdown="0">

<div class="rss-board">
  <div class="rss-board__bar"><span class="dot"></span> What I am doing</div>
  <!-- To add an update: copy a <li> line, change the date and text. Newest goes on top. -->
  <ul class="rss-board__feed">
    <li><span class="date">2027-02</span><span class="item">Upcoming: minisymposium talk at the <strong>SIAM Conference on Computational Science and Engineering (CSE27)</strong>, Pittsburgh.</span></li>
    <li><span class="date">2026-11</span><span class="item">Gave invited talks at the <strong>University of Pittsburgh</strong> and <strong>Sam Houston State University</strong>.</span></li>
    <li><span class="date">2026-10</span><span class="item">Gave a minisymposium talk at the <strong>SIAM Texas-Louisiana Section</strong> annual meeting, Dallas.</span></li>
    <li><span class="date">2026-09</span><span class="item">Paper published in the <a href="https://doi.org/10.1098/rsif.2026.0040">Journal of the Royal Society Interface</a>.</span></li>
    <li><span class="date">2026-07</span><span class="item">Presented a contributed talk at the <strong>SIAM Conference on the Life Sciences (LS26)</strong> and a poster at the <strong>SIAM Annual Meeting (AN26)</strong>.</span></li>
    <li><span class="date">2026-06</span><span class="item">Attended the <strong>Graduate Student Mathematical Modeling Camp</strong> at the University of Delaware and the <strong>Mathematical Problems in Industry Workshop</strong> at Drexel University.</span></li>
    <li><span class="date">2026-06</span><span class="item">Attended the <strong>Stochastic Dynamics in Biology Summer School 2026</strong>.</span></li>
    <li><span class="date">2026-05</span><span class="item">Paper accepted at the <strong>Journal of the Royal Society Interface</strong>.</span></li>
    <li><span class="date">2025-09</span><span class="item">Began term as <strong>Vice President</strong>, AMS Student Chapter, University of Houston.</span></li>
  </ul>
</div>

<div class="about-text" markdown="1">

I am a PhD candidate in Applied Mathematics at the University of Houston. I develop Bayesian methods for learning how genes regulate one another from noisy expression data, and reinforcement learning methods that make Bayesian computation more efficient. I am also interested in biocomputing, which explores how biological systems can inspire new ways to compute.

I expect to finish my PhD in May 2027 and am interested in research positions in computational biology and Bayesian computation.

My research spans two main directions.

- In one line of work, I develop Bayesian frameworks for inferring gene regulatory networks, recovering how genes interact and regulate one another using stochastic models of gene expression.
- In another, I investigate how reinforcement learning can be used to adapt and improve Hamiltonian Monte Carlo, enhancing the efficiency and stability of high-dimensional Bayesian inference.

Together, these projects reflect my broader goal of building interpretable, scalable algorithms for scientific discovery.

Outside of research, I enjoy dancing, cooking, reading fiction, traveling, and occasionally unwinding with a good Netflix series. I value both analytical rigor and creative expression — whether I’m building mathematical models, experimenting in the kitchen, or getting lost in a compelling story.

</div>

</div>
