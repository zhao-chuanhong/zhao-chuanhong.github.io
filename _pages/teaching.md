---
layout: page
permalink: /teaching/
title: Teaching & Outreach
description: Teaching atmospheric physics through modern observations and sharing thunderstorm science with a wider community.
nav: true
nav_order: 5
---

<style>
/* TEACHING & OUTREACH — editorial academic page */
body:has(.teaching-hero) .post-header {
  display: none !important;
}

body:has(.teaching-hero) .teaching-hero {
  margin-top: -32px !important;
}

.post-title { display: none; }

.navbar {
  background-color: #071729 !important;
  border-bottom: 1px solid rgba(125, 211, 252, 0.18) !important;
  box-shadow: none !important;
}
.navbar .navbar-brand,
.navbar .navbar-nav .nav-link {
  color: #D7E8F2 !important;
  transition: color 0.2s ease;
}
.navbar .navbar-nav .nav-link:hover,
.navbar .navbar-nav .nav-link.active {
  color: #70D8F5 !important;
}
.navbar .navbar-toggler {
  border-color: rgba(255, 255, 255, 0.3) !important;
}
.navbar .navbar-toggler-icon { filter: invert(1); }
.navbar .dropdown-menu {
  background-color: #102C46;
  border: 1px solid rgba(125, 211, 252, 0.2);
}
.navbar .dropdown-item { color: #D7E8F2; }
.navbar .dropdown-item:hover {
  color: #70D8F5;
  background-color: #183D5B;
}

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
  margin: -32px 0 70px;
  padding: 72px clamp(48px, 9vw, 150px) 68px;
  color: #fff;
  background:
    radial-gradient(ellipse at 88% 35%, rgba(35, 143, 184, .28), transparent 42%),
    linear-gradient(120deg, #071729, #102F4D 68%, #0B253D);
}

.teaching-hero::after {
  content: "";
  position: absolute;
  right: 8%;
  top: 50%;
  width: 220px;
  height: 220px;
  border: 1px solid rgba(141, 220, 251, .15);
  border-radius: 50%;
  transform: translateY(-50%);
  box-shadow: 0 0 0 28px rgba(141, 220, 251, .025), 0 0 0 58px rgba(141, 220, 251, .02);
  pointer-events: none;
}

.teaching-kicker,
.teaching-section-kicker {
  color: #78D7F5;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 3px;
  margin-bottom: 18px;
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

.teaching-section {
  margin: 0 0 76px;
}

.teaching-section-heading {
  display: flex;
  align-items: baseline;
  gap: 22px;
  margin-bottom: 30px;
}

.teaching-section-heading .teaching-section-kicker {
  flex: 0 0 auto;
  margin: 0;
  color: #1683B8;
}

.teaching-section-heading h2 {
  color: #123B60;
  font-size: 31px;
  font-weight: 700;
  margin: 0;
}

.teaching-intro-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(320px, .85fr);
  gap: clamp(42px, 7vw, 105px);
  align-items: start;
}

.teaching-copy p,
.outreach-copy p {
  color: #40546A;
  font-size: 16px;
  line-height: 2;
  margin: 0 0 18px;
}

.teaching-copy p:last-child,
.outreach-copy p:last-child { margin-bottom: 0; }

.teaching-courses {
  padding: 27px 30px 25px;
  background: #F0F5F8;
  border-top: 3px solid #1683B8;
}

.teaching-courses-label {
  color: #1683B8;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
  margin-bottom: 16px;
}

.teaching-course-list {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0 22px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.teaching-course-list li {
  position: relative;
  color: #294B67;
  font-size: 14px;
  line-height: 1.65;
  padding: 12px 0 12px 16px;
  border-bottom: 1px solid #D9E4EB;
}

.teaching-course-list li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 20px;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #1683B8;
}

.outreach-section {
  padding: 54px 0 0;
  border-top: 1px solid #D8E5ED;
}

.outreach-intro-grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 250px;
  gap: clamp(36px, 6vw, 90px);
  align-items: center;
}

.outreach-copy {
  max-width: 850px;
}

.outreach-qr {
  text-align: center;
  padding: 22px 20px 18px;
  background: #F0F5F8;
  border: 1px solid #DCE8EF;
  border-top: 3px solid #1683B8;
}

.outreach-qr img {
  display: block;
  width: 142px;
  height: 142px;
  object-fit: contain;
  margin: 0 auto 13px;
  background: #fff;
}

.outreach-qr-label {
  color: #123B60;
  font-size: 13px;
  font-weight: 700;
  margin-bottom: 4px;
}

.outreach-qr-note {
  color: #718497;
  font-size: 11px;
  line-height: 1.6;
}

.outreach-stories {
  margin-top: 52px;
}

.outreach-stories-heading {
  color: #123B60;
  font-size: 21px;
  font-weight: 700;
  margin: 0 0 21px;
}

.outreach-story-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
}

.outreach-story {
  min-height: 190px;
  padding: 27px 29px;
  background: #fff;
  border: 1px solid #D8E5EE;
  border-top: 3px solid #1683B8;
  transition: transform .22s ease, box-shadow .22s ease;
}

.outreach-story:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 26px rgba(20, 65, 100, .08);
}

.outreach-story-label {
  color: #1683B8;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;
  margin-bottom: 13px;
}

.outreach-story h3 {
  color: #123B60;
  font-size: 19px;
  line-height: 1.5;
  margin: 0 0 10px;
}

.outreach-story p {
  color: #60758A;
  font-size: 14px;
  line-height: 1.8;
  margin: 0;
}

@media (max-width: 850px) {
  .teaching-page {
    padding-left: 30px;
    padding-right: 30px;
  }
  .teaching-hero {
    padding: 52px 30px;
  }
  .teaching-hero::after {
    right: -70px;
    opacity: .5;
  }
  .teaching-intro-grid {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  .outreach-intro-grid {
    grid-template-columns: minmax(0, 1fr) 210px;
    gap: 28px;
  }
  .outreach-qr img {
    width: 125px;
    height: 125px;
  }
}

@media (max-width: 560px) {
  .teaching-page {
    padding-left: 21px;
    padding-right: 21px;
    padding-bottom: 52px;
  }
  .teaching-hero {
    padding: 43px 22px;
    margin-bottom: 48px;
  }
  .teaching-hero h1 { font-size: 38px; }
  .teaching-hero p,
  .teaching-copy p,
  .outreach-copy p { font-size: 14px; }
  .teaching-section { margin-bottom: 54px; }
  .teaching-section-heading {
    display: block;
    margin-bottom: 22px;
  }
  .teaching-section-heading .teaching-section-kicker {
    margin-bottom: 9px;
  }
  .teaching-section-heading h2 { font-size: 27px; }
  .teaching-courses { padding: 23px 21px; }
  .teaching-course-list { grid-template-columns: 1fr; }
  .outreach-intro-grid { grid-template-columns: 1fr; }
  .outreach-qr {
    width: min(100%, 250px);
    margin: 0 auto;
  }
  .outreach-story-grid { grid-template-columns: 1fr; }
  .outreach-story { min-height: 0; }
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
    <div class="teaching-section-heading">
      <div class="teaching-section-kicker">01 / TEACHING</div>
      <h2>From Physical Concepts to Observational Evidence</h2>
    </div>

    <div class="teaching-intro-grid">
      <div class="teaching-copy">
        <p>
          My teaching connects atmospheric physics with modern observational
          techniques. By integrating radar and lightning observations into the
          classroom, I guide students from fundamental physical concepts to data
          analysis, scientific interpretation, and the presentation of research
          findings.
        </p>
        <p>
          Particular emphasis is placed on understanding measurement principles,
          recognizing observational limitations, and evaluating physical
          explanations against observational evidence. My goal is to help
          students develop not only a sound understanding of atmospheric
          processes, but also the analytical skills needed to investigate real
          atmospheric phenomena.
        </p>
      </div>

      <aside class="teaching-courses">
        <div class="teaching-courses-label">COURSES TAUGHT</div>
        <ul class="teaching-course-list">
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
    <div class="teaching-section-heading">
      <div class="teaching-section-kicker">02 / SCIENCE OUTREACH</div>
      <h2>Sharing the Science of Thunderstorms</h2>
    </div>

    <div class="outreach-intro-grid">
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
        <div class="outreach-qr-label">Thunderstorm Science</div>
        <div class="outreach-qr-note">Follow the WeChat public account</div>
      </aside>
    </div>

    <div class="outreach-stories">
      <h3 class="outreach-stories-heading">Selected Topics</h3>
      <div class="outreach-story-grid">

        <article class="outreach-story">
          <div class="outreach-story-label">CLASSIC REREADING</div>
          <h3>Revisiting Williams (1989): The Tripole Charge Structure</h3>
          <p>
            How observations and ice-phase microphysics helped shape the
            conceptual understanding of thunderstorm charge structures.
          </p>
        </article>

        <article class="outreach-story">
          <div class="outreach-story-label">THUNDERSTORM PHYSICS</div>
          <h3>Why Do Thunderstorms Develop in Three Stages?</h3>
          <p>
            An introduction to the stages of thunderstorm development and the
            physical processes that characterize each stage.
          </p>
        </article>

      </div>
    </div>
  </section>

</div>
