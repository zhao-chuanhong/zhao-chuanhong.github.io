---
layout: page
permalink: /teaching/
title: Teaching & Outreach
description: Teaching atmospheric physics through modern observations and sharing thunderstorm science with a wider community.
nav: true
nav_order: 5
---

<style>
/* TEACHING & OUTREACH — editorial academic layout */
body:has(.teaching-hero) .post-header { display: none !important; }
body:has(.teaching-hero) .teaching-hero { margin-top: -32px !important; }
.post-title { display: none; }

.navbar {
  background-color: #071729 !important;
  border-bottom: 1px solid rgba(125, 211, 252, 0.18) !important;
  box-shadow: none !important;
}
.navbar .navbar-brand,
.navbar .navbar-nav .nav-link { color: #D7E8F2 !important; }
.navbar .navbar-nav .nav-link:hover,
.navbar .navbar-nav .nav-link.active { color: #70D8F5 !important; }
.navbar .navbar-toggler { border-color: rgba(255,255,255,.3) !important; }
.navbar .navbar-toggler-icon { filter: invert(1); }
.navbar .dropdown-menu { background: #102C46; border: 1px solid rgba(125,211,252,.2); }
.navbar .dropdown-item { color: #D7E8F2; }
.navbar .dropdown-item:hover { color: #70D8F5; background: #183D5B; }

.teaching-page {
  width: 100vw;
  max-width: none;
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  box-sizing: border-box;
  padding: 0 clamp(48px, 9vw, 150px) 82px;
  color: #40546A;
  font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
}

.teaching-hero {
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  width: 100vw;
  box-sizing: border-box;
  overflow: hidden;
  margin: -32px 0 72px;
  padding: 72px clamp(48px, 9vw, 150px) 68px;
  color: #fff;
  background:
    radial-gradient(ellipse at 88% 35%, rgba(35,143,184,.28), transparent 42%),
    linear-gradient(120deg, #071729, #102F4D 68%, #0B253D);
}
.teaching-hero::after {
  content: "";
  position: absolute;
  right: 9%;
  top: 50%;
  width: 210px;
  height: 210px;
  border: 1px solid rgba(141,220,251,.13);
  border-radius: 50%;
  transform: translateY(-50%);
  box-shadow: 0 0 0 28px rgba(141,220,251,.022), 0 0 0 58px rgba(141,220,251,.016);
  pointer-events: none;
}
.teaching-kicker {
  position: relative;
  z-index: 1;
  color: #78D7F5;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 3px;
  margin-bottom: 19px;
}
.teaching-hero h1 {
  position: relative;
  z-index: 1;
  color: #fff !important;
  font-size: clamp(40px, 4.6vw, 60px);
  line-height: 1.12;
  letter-spacing: -1.5px;
  margin: 0 0 18px;
}
.teaching-hero p {
  position: relative;
  z-index: 1;
  max-width: 720px;
  color: #D1E2EC;
  font-size: 16px;
  line-height: 1.9;
  margin: 0;
}

.teaching-section { margin: 0 0 78px; }
.teaching-content-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.2fr) minmax(300px, .8fr);
  gap: clamp(42px, 6vw, 88px);
  align-items: start;
}
.teaching-text-column { min-width: 0; }
.section-index {
  color: #1683B8;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2.6px;
  margin-bottom: 12px;
}
.section-title {
  color: #123B60;
  font-size: 32px;
  line-height: 1.3;
  font-weight: 700;
  margin: 0;
}
.section-heading {
  padding-bottom: 22px;
  border-bottom: 1px solid #D8E5ED;
  margin-bottom: 28px;
}
.teaching-statement {
  max-width: 1050px;
  color: #40546A;
  font-size: 17px;
  line-height: 2;
  margin: 0 0 17px;
}
.teaching-statement:last-of-type { margin-bottom: 0; }

.courses-block { margin-top: 0; min-width: 0; }
.courses-block .course-list { grid-template-columns: 1fr; }
.courses-block .course-list li { min-height: 54px; }
.subsection-label {
  color: #1683B8;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2.2px;
  margin-bottom: 13px;
}
.course-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  column-gap: clamp(35px, 7vw, 100px);
  margin: 0;
  padding: 0;
  list-style: none;
  border-top: 1px solid #D8E5ED;
}
.course-list li {
  position: relative;
  min-height: 58px;
  display: flex;
  align-items: center;
  padding: 12px 10px 12px 24px;
  color: #294B67;
  font-size: 15px;
  line-height: 1.6;
  border-bottom: 1px solid #D8E5ED;
}
.course-list li::before {
  content: "";
  position: absolute;
  left: 2px;
  top: 50%;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #1683B8;
  transform: translateY(-50%);
}

.outreach-section {
  padding-top: 58px;
  border-top: 1px solid #C9DCE8;
}
.outreach-intro {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(250px, 1fr);
  gap: clamp(30px, 5vw, 72px);
  align-items: center;
}
.outreach-copy { max-width: 900px; }
.outreach-copy p {
  color: #40546A;
  font-size: 16px;
  line-height: 2;
  margin: 0 0 17px;
}
.outreach-copy p:last-child { margin-bottom: 0; }
.outreach-qr {
  justify-self: center;
  width: 190px;
  text-align: center;
  padding: 0;
  border-left: 0;
}
.outreach-qr img {
  display: block;
  width: 132px;
  height: 132px;
  object-fit: contain;
  margin: 0 auto 12px;
  background: #fff;
}
.outreach-qr-label {
  color: #123B60;
  font-size: 13px;
  font-weight: 700;
  line-height: 1.5;
}
.outreach-qr-note {
  color: #718497;
  font-size: 11px;
  line-height: 1.6;
  margin-top: 3px;
}

.selected-topics { margin-top: 52px; }
.selected-topics-heading {
  display: flex;
  align-items: baseline;
  gap: 18px;
  margin-bottom: 15px;
}
.selected-topics-heading .subsection-label { margin: 0; }
.selected-topics-heading h3 {
  color: #123B60;
  font-size: 21px;
  font-weight: 700;
  margin: 0;
}
.topic-list { border-top: 1px solid #D8E5ED; }
.topic-item {
  display: grid;
  grid-template-columns: 185px minmax(0, 1fr);
  gap: 28px;
  padding: 23px 0 25px;
  border-bottom: 1px solid #D8E5ED;
}
.topic-category {
  color: #1683B8;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.8px;
  line-height: 1.7;
  padding-top: 4px;
}
.topic-item h4 {
  color: #123B60;
  font-size: 19px;
  line-height: 1.5;
  font-weight: 700;
  margin: 0 0 7px;
}
.topic-item p {
  color: #60758A;
  font-size: 14px;
  line-height: 1.8;
  margin: 0;
}

@media (max-width: 850px) {
  .teaching-page { padding-left: 30px; padding-right: 30px; }
  .teaching-hero { padding: 52px 30px; }
  .teaching-hero::after { right: -70px; opacity: .5; }
  .teaching-content-grid { grid-template-columns: minmax(0, 1.1fr) minmax(260px, .9fr); gap: 28px; }
  .outreach-intro { grid-template-columns: minmax(0, 1fr) minmax(210px, .8fr); gap: 28px; }
  .outreach-qr img { width: 118px; height: 118px; }
  .topic-item { grid-template-columns: 150px minmax(0, 1fr); gap: 20px; }
}
@media (max-width: 560px) {
  .teaching-page { padding-left: 21px; padding-right: 21px; padding-bottom: 52px; }
  .teaching-hero { padding: 43px 22px; margin-bottom: 50px; }
  .teaching-hero h1 { font-size: 38px; }
  .teaching-hero p, .teaching-statement, .outreach-copy p { font-size: 14px; }
  .teaching-section { margin-bottom: 55px; }
  .teaching-content-grid { grid-template-columns: 1fr; gap: 30px; }
  .section-title { font-size: 27px; }
  .teaching-statement { line-height: 1.9; }
  .course-list { grid-template-columns: 1fr; }
  .course-list li { min-height: 51px; }
  .outreach-section { padding-top: 42px; }
  .outreach-intro { grid-template-columns: 1fr; gap: 28px; }
  .outreach-qr {
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: flex-start;
    gap: 17px;
    text-align: left;
    padding: 18px 0 0;
    border-left: 0;
    border-top: 1px solid #D8E5ED;
  }
  .outreach-qr img { width: 92px; height: 92px; margin: 0; }
  .topic-item { grid-template-columns: 1fr; gap: 6px; padding: 19px 0 21px; }
  .topic-item h4 { font-size: 17px; }
  .selected-topics-heading { display: block; }
  .selected-topics-heading .subsection-label { margin-bottom: 8px; }
}
</style>

<div class="teaching-page">

  <section class="teaching-hero">
    <div class="teaching-kicker">TEACHING · SCIENCE OUTREACH</div>
    <h1>Teaching &amp; Outreach</h1>
    <p>
      Connecting atmospheric physics with modern observations, and bringing
      the science of thunderstorms to a wider community.
    </p>
  </section>

  <section class="teaching-section">
    <div class="teaching-content-grid">
      <div class="teaching-text-column">
        <div class="section-heading">
          <div class="section-index">01 / TEACHING</div>
          <h2 class="section-title">From Physical Concepts to Observational Evidence</h2>
        </div>

        <p class="teaching-statement">
          My teaching connects atmospheric physics with modern observational
          techniques. By integrating radar and lightning observations into the
          classroom, I guide students from fundamental physical concepts to data
          analysis, scientific interpretation, and the presentation of research
          findings.
        </p>
        <p class="teaching-statement">
          Particular emphasis is placed on understanding measurement principles,
          recognizing observational limitations, and evaluating physical
          explanations against observational evidence. My goal is to help
          students develop not only a sound understanding of atmospheric
          processes, but also the analytical skills needed to investigate real
          atmospheric phenomena.
        </p>
      </div>

      <aside class="courses-block">
        <div class="subsection-label">COURSES TAUGHT</div>
        <ul class="course-list">
          <li>Cloud and Precipitation Physics</li>
          <li>Fundamentals of Atmospheric Electricity</li>
          <li>Satellite Meteorology</li>
          <li>Atmospheric Observation</li>
          <li>Radar Meteorology</li>
          <li>Advanced Atmospheric Physics</li>
        </ul>
      </aside>
    </div>
  </section>

  <section class="teaching-section outreach-section">
    <div class="section-heading">
      <div class="section-index">02 / SCIENCE OUTREACH</div>
      <h2 class="section-title">Sharing the Science of Thunderstorms</h2>
    </div>

    <div class="outreach-intro">
      <div class="outreach-copy">
        <p>
          Through <strong>Thunderstorm Science (雷暴圈)</strong>, my
          Chinese-language science communication platform, I share insights
          into thunderstorm physics, radar observations, and atmospheric
          electricity.
        </p>
        <p>
          One of its featured series, <em>Classic Rereading</em>, revisits
          influential scientific studies and historical field experiments,
          exploring how observational evidence has shaped our understanding
          of thunderstorms and what questions remain unresolved.
        </p>
        <p>
          By connecting original scientific evidence with contemporary research
          and teaching, the platform encourages readers to engage with
          atmospheric science beyond simplified explanations, while retaining
          the scientific terminology and references needed to explore the
          literature further.
        </p>
      </div>

      <aside class="outreach-qr">
        <img src="/assets/img/wechat_qr.png" alt="Thunderstorm Science WeChat QR code">
        <div>
          <div class="outreach-qr-label">Thunderstorm Science</div>
          <div class="outreach-qr-note">Follow the WeChat public account</div>
        </div>
      </aside>
    </div>

    <div class="selected-topics">
      <div class="selected-topics-heading">
        <div class="subsection-label">FEATURED CONTENT</div>
        <h3>Selected Topics</h3>
      </div>
      <div class="topic-list">

        <article class="topic-item">
          <div class="topic-category">CLASSIC REREADING</div>
          <div>
            <h4>Revisiting Williams (1989): The Tripole Charge Structure</h4>
            <p>
              How observations and ice-phase microphysics helped shape the
              conceptual understanding of thunderstorm charge structures.
            </p>
          </div>
        </article>

        <article class="topic-item">
          <div class="topic-category">THUNDERSTORM PHYSICS</div>
          <div>
            <h4>Why Do Thunderstorms Develop in Three Stages?</h4>
            <p>
              An introduction to the stages of thunderstorm development and the
              physical processes that characterize each stage.
            </p>
          </div>
        </article>

      </div>
    </div>
  </section>

</div>
