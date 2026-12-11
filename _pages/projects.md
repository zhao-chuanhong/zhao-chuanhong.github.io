---
layout: page
title: Projects
permalink: /projects/
nav: true
nav_order: 3
---

<style>
/* Remove the default page header and close the gap below navigation */
body:has(.projects-hero) .post-header {
  display: none !important;
}

body:has(.projects-hero) .projects-hero {
  margin-top: -32px !important;
}

/* PROJECTS — Editorial academic layout */
.post-title { display: none; }

/* Match the dark academic navigation used on Home */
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
.navbar .navbar-toggler-icon {
  filter: invert(1);
}
.navbar .dropdown-menu {
  background-color: #102C46;
  border: 1px solid rgba(125, 211, 252, 0.2);
}
.navbar .dropdown-item { color: #D7E8F2; }
.navbar .dropdown-item:hover {
  color: #70D8F5;
  background-color: #183D5B;
}

.projects-page {
  width: 100vw;
  max-width: none;
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  box-sizing: border-box;
  padding: 0 clamp(75px, 10vw, 170px) 75px;
  color: #40546A;
  font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
}

.projects-hero {
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  width: 100vw;
  box-sizing: border-box;
  overflow: hidden;
  margin: -32px 0 72px;
  padding: 72px clamp(75px, 10vw, 170px) 68px;
  color: #fff;
  background:
    radial-gradient(ellipse at 88% 35%, rgba(35, 143, 184, .28), transparent 42%),
    linear-gradient(120deg, #071729, #102F4D 68%, #0B253D);
}

.projects-kicker {
  color: #78D7F5;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 3px;
  margin-bottom: 22px;
}

.projects-hero h1 {
  color: #fff !important;
  font-size: clamp(38px, 4.5vw, 58px);
  line-height: 1.15;
  letter-spacing: -1.4px;
  margin: 0 0 20px;
}

.projects-hero p {
  max-width: 760px;
  color: #D1E2EC;
  font-size: 17px;
  line-height: 1.9;
  margin: 0;
}

.projects-overview {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin: 0 0 76px;
  clear: both;
}

.projects-stat {
  min-width: 0;
  padding: 23px 25px;
  background: #F0F5F8;
  border-left: 3px solid #1683B8;
}

.projects-stat strong {
  display: block;
  color: #123B60;
  font-size: 30px;
  line-height: 1.2;
  margin-bottom: 7px;
}

.projects-stat span {
  display: block;
  color: #627589;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.5px;
  line-height: 1.6;
}

.projects-section {
  margin: 0 0 68px;
}

.projects-section-kicker {
  color: #1683B8;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2.6px;
  margin-bottom: 10px;
}

.projects-section h2 {
  color: #123B60;
  font-size: 31px;
  font-weight: 700;
  margin: 0 0 28px;
}

.project-featured {
  position: relative;
  padding: 34px 38px 36px;
  border: 1px solid #D5E3EC;
  border-top: 4px solid #1683B8;
  background: #fff;
  box-shadow: 0 7px 26px rgba(20, 65, 100, .055);
}

.project-topline {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  margin-bottom: 22px;
}

.project-index {
  color: #1683B8;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
}

.project-status {
  display: inline-block;
  padding: 6px 11px;
  color: #176B52;
  background: #E8F5EF;
  border: 1px solid #C8E7D8;
  border-radius: 2px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1px;
  white-space: nowrap;
}

.project-featured h3,
.project-item h3 {
  color: #123B60;
  font-size: 23px;
  line-height: 1.5;
  font-weight: 700;
  margin: 0 0 10px;
}

.project-english-title {
  color: #60758A;
  font-size: 15px;
  line-height: 1.75;
  margin: 0 0 24px;
}

.project-meta {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr;
  gap: 20px;
  padding-top: 22px;
  border-top: 1px solid #E1EAF0;
}

.project-meta-label {
  display: block;
  color: #1683B8;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.7px;
  margin-bottom: 7px;
}

.project-meta-value {
  color: #344B60;
  font-size: 14px;
  line-height: 1.7;
  font-weight: 600;
}

.project-completed-list {
  border-top: 1px solid #D7E2EA;
}

.project-item {
  display: grid;
  grid-template-columns: 58px minmax(0, 1fr) auto;
  gap: 20px;
  align-items: start;
  padding: 28px 8px 29px 0;
  border-bottom: 1px solid #D7E2EA;
}

.project-item-number {
  color: #1683B8;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 1.5px;
  padding-top: 5px;
}

.project-item h3 {
  font-size: 19px;
  margin-bottom: 6px;
}

.project-item .project-english-title {
  font-size: 14px;
  margin-bottom: 13px;
}

.project-item-meta {
  color: #60758A;
  font-size: 13px;
  line-height: 1.8;
}

.project-item-meta strong {
  color: #344B60;
  font-weight: 600;
}

.project-status.completed {
  color: #53677A;
  background: #F0F3F5;
  border-color: #DCE4E9;
}

.projects-note {
  padding: 27px 30px;
  background: #EDF4F8;
  border-left: 3px solid #28A9D2;
}

.projects-note h3 {
  color: #123B60;
  font-size: 19px;
  margin: 0 0 10px;
}

.projects-note p {
  color: #526477;
  font-size: 15px;
  line-height: 1.9;
  margin: 0;
}

@media (max-width: 800px) {
  .projects-page {
    padding-left: 28px;
    padding-right: 28px;
  }
  .projects-hero {
    padding: 48px 28px;
    margin-bottom: 55px;
  }
  .projects-overview {
    grid-template-columns: 1fr;
    margin-bottom: 58px;
  }
  .project-meta {
    grid-template-columns: 1fr 1fr;
  }
  .project-item {
    grid-template-columns: 38px minmax(0, 1fr);
    gap: 12px;
  }
  .project-item .project-status {
    grid-column: 2;
    justify-self: start;
  }
}

@media (max-width: 500px) {
  .projects-page {
    padding-left: 20px;
    padding-right: 20px;
  }
  .projects-hero {
    padding: 42px 22px;
  }
  .project-featured {
    padding: 26px 22px;
  }
  .project-meta {
    grid-template-columns: 1fr;
    gap: 15px;
  }
  .project-topline {
    align-items: flex-start;
    flex-direction: column;
  }
}
</style>

<div class="projects-page">

  <section class="projects-hero">
    <div class="projects-kicker">RESEARCH FUNDING · PROJECT PORTFOLIO</div>
    <h1>Research Projects</h1>
    <p>
      Research projects investigating thunderstorm microphysical processes,
      electrical activity, and polarimetric radar signatures, with a focus on
      understanding the links between storm structure, lightning, and precipitation.
    </p>
  </section>

  <div class="projects-overview">
    <div class="projects-stat">
      <strong>03</strong>
      <span>PI-LED PROJECTS</span>
    </div>
    <div class="projects-stat">
      <strong>01</strong>
      <span>ONGOING PROJECT</span>
    </div>
    <div class="projects-stat">
      <strong>02</strong>
      <span>COMPLETED PROJECTS</span>
    </div>
  </div>

  <section class="projects-section">
    <div class="projects-section-kicker">01 / PRINCIPAL INVESTIGATOR</div>
    <h2>Ongoing Project</h2>

    <article class="project-featured">
      <div class="project-topline">
        <span class="project-index">PI · 2024—2026</span>
        <span class="project-status">ONGOING</span>
      </div>

      <h3>华南地区雷暴云中 ZDR 柱形态及演变特征与雷暴强度的关系研究</h3>
      <p class="project-english-title">
        Relationship between ZDR Column Morphology and Evolution and
        Thunderstorm Intensity in South China
      </p>

      <div class="project-meta">
        <div>
          <span class="project-meta-label">FUNDING AGENCY</span>
          <div class="project-meta-value">National Natural Science Foundation of China</div>
        </div>
        <div>
          <span class="project-meta-label">PROJECT PERIOD</span>
          <div class="project-meta-value">Jan 2024 – Dec 2026</div>
        </div>
        <div>
          <span class="project-meta-label">ROLE</span>
          <div class="project-meta-value">Principal Investigator</div>
        </div>
      </div>
    </article>
  </section>

  <section class="projects-section">
    <div class="projects-section-kicker">02 / PRINCIPAL INVESTIGATOR</div>
    <h2>Completed Projects</h2>

    <div class="project-completed-list">

      <article class="project-item">
        <div class="project-item-number">01</div>
        <div>
          <h3>雷暴微物理过程对闪电活动的影响机制研究</h3>
          <p class="project-english-title">
            Influence of Thunderstorm Microphysical Processes on Lightning Activity
          </p>
          <div class="project-item-meta">
            <strong>Funding:</strong> China Postdoctoral Science Foundation<br>
            <strong>Period:</strong> Dec 2022 – Dec 2024
          </div>
        </div>
        <span class="project-status completed">COMPLETED</span>
      </article>

      <article class="project-item">
        <div class="project-item-number">02</div>
        <div>
          <h3>四川盆地夏季云内 ZDR 柱形态及演变特征与降水强度的关系研究</h3>
          <p class="project-english-title">
            Relationship between In-cloud ZDR Column Morphology and Evolution
            and Precipitation Intensity in the Sichuan Basin during Summer
          </p>
          <div class="project-item-meta">
            <strong>Funding:</strong> Sichuan Science and Technology Program<br>
            <strong>Period:</strong> Jan 2024 – Dec 2025
          </div>
        </div>
        <span class="project-status completed">COMPLETED</span>
      </article>

    </div>
  </section>

  <section class="projects-note">
    <h3>Research Themes</h3>
    <p>
      These projects are connected by a common scientific interest in the
      interactions between cloud microphysics, storm electrification, and
      convective development. Polarimetric radar observations, particularly
      the morphology and evolution of ZDR columns, provide an important
      perspective for examining storm intensity and precipitation processes.
    </p>
  </section>

</div>
