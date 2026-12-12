---
layout: page
permalink: /cv/
title: CV & Contact
nav: true
nav_order: 6
description: Chuanhong Zhao studies thunderstorm dynamics, cloud microphysics, electrification, and rainfall using polarimetric radar, phased-array radar, and lightning observations.
---

<style>
/* CV & CONTACT — editorial academic layout */
body:has(.cv-hero) .post-header {
  display: none !important;
}

body:has(.cv-hero) .cv-hero {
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

.cv-page {
  width: 100vw;
  max-width: none;
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  box-sizing: border-box;
  padding: 0 clamp(75px, 10vw, 170px) 78px;
  color: #40546A;
  font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
}

.cv-hero {
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  width: 100vw;
  box-sizing: border-box;
  overflow: hidden;
  margin: -32px 0 66px;
  padding: 72px clamp(75px, 10vw, 170px) 68px;
  color: #fff;
  background:
    radial-gradient(ellipse at 88% 35%, rgba(35, 143, 184, .28), transparent 42%),
    linear-gradient(120deg, #071729, #102F4D 68%, #0B253D);
}

.cv-kicker {
  color: #78D7F5;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 3px;
  margin-bottom: 21px;
}

.cv-hero h1 {
  color: #fff !important;
  font-size: clamp(40px, 4.6vw, 60px);
  line-height: 1.12;
  letter-spacing: -1.5px;
  margin: 0 0 18px;
}

.cv-hero p {
  max-width: 760px;
  color: #D1E2EC;
  font-size: 16px;
  line-height: 1.9;
  margin: 0;
}

.cv-layout {
  display: grid;
  grid-template-columns: minmax(220px, 21vw) minmax(0, 1fr);
  gap: clamp(32px, 3.8vw, 58px);
  align-items: start;
}

.cv-sidebar {
  position: sticky;
  top: 34px;
  padding: 27px 25px;
  background: #F0F5F8;
  border-top: 3px solid #1683B8;
}

.cv-sidebar-label,
.cv-section-kicker {
  color: #1683B8;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2.2px;
  margin-bottom: 11px;
}

.cv-sidebar h2 {
  color: #123B60;
  font-size: 29px;
  line-height: 1.3;
  margin: 0 0 7px;
}

.cv-position {
  color: #60758A;
  font-size: 16px;
  line-height: 1.8;
  margin-bottom: 23px;
}

.cv-sidebar-divider {
  height: 1px;
  background: #D7E2EA;
  margin: 20px 0;
}

.cv-sidebar h3 {
  color: #123B60;
  font-size: 14px;
  font-weight: 700;
  margin: 0 0 11px;
}

.cv-sidebar p,
.cv-sidebar a {
  color: #52677A;
  font-size: 15px;
  line-height: 1.9;
  overflow-wrap: anywhere;
}

.cv-sidebar a {
  color: #167BA8;
  text-decoration: none;
}
.cv-sidebar a:hover { text-decoration: underline; }

.cv-main {
  width: calc(100% + 64px);
  margin-left: 56px;
  margin-right: -88px;
  min-width: 0;
}

.cv-main-section {
  margin: 0 0 57px;
}

.cv-top-grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(240px, 1fr);
  gap: clamp(28px, 3vw, 46px);
  align-items: start;
}

.cv-top-grid .cv-main-section {
  min-width: 0;
}

.cv-top-grid > .cv-academic-column {
  transform: translateX(-140px);
}

.cv-main-section h2 {
  color: #123B60;
  font-size: 29px;
  font-weight: 700;
  margin: 0 0 25px;
}

.cv-timeline {
  border-left: 1px solid #C9D9E4;
  margin-left: 6px;
  padding-left: 27px;
}

.cv-timeline-item {
  position: relative;
  display: block;
  width: 100%;
  padding: 0 0 32px;
}

.cv-timeline-item:last-child { padding-bottom: 0; }

.cv-timeline-item::before {
  content: "";
  position: absolute;
  left: -33px;
  top: 6px;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #1683B8;
  border: 2px solid #fff;
  box-shadow: 0 0 0 1px #1683B8;
}

.cv-timeline-date {
  color: #1683B8;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.2px;
  margin-bottom: 8px;
}

.cv-timeline-item h3 {
  color: #123B60;
  font-size: 20px;
  line-height: 1.5;
  font-weight: 700;
  margin: 0 0 5px;
}

.cv-timeline-item p {
  color: #60758A;
  font-size: 15px;
  line-height: 1.9;
  margin: 0;
}


.cv-publications {
  display: grid;
  gap: 0;
  max-width: 100%;
}

.cv-publication {
  display: grid;
  grid-template-columns: 66px minmax(0, 1fr);
  column-gap: 22px;
  padding: 25px 0 27px;
  border-bottom: 1px solid #D7E2EA;
}

.cv-publication:first-child {
  padding-top: 2px;
}

.cv-publication:last-child {
  padding-bottom: 0;
  border-bottom: none;
}

.cv-publication-year {
  color: #1683B8;
  font-size: 19px;
  font-weight: 700;
  letter-spacing: .5px;
  line-height: 1.5;
  padding-top: 1px;
}

.cv-publication-content {
  min-width: 0;
}

.cv-publication h3 {
  color: #123B60;
  font-size: 18px;
  line-height: 1.55;
  font-weight: 700;
  margin: 0 0 11px;
}

.cv-publication-authors,
.cv-publication-details {
  color: #52677A;
  font-size: 14px;
  line-height: 1.85;
  margin: 0 0 5px;
}

.cv-publication-authors strong {
  color: #123B60;
  font-weight: 700;
}

.cv-publication-details em {
  color: #40566A;
}

.cv-publication a {
  color: #167BA8;
  text-decoration: none;
  font-weight: 700;
  margin-left: 7px;
  white-space: nowrap;
}

.cv-publication a:hover {
  text-decoration: underline;
}

.cv-publication-corresponding {
  color: #718497;
  font-size: 12px;
  line-height: 1.7;
  letter-spacing: .1px;
  margin: 7px 0 0;
}

.cv-publication-corresponding span {
  color: #52677A;
  font-weight: 700;
  letter-spacing: .6px;
  text-transform: uppercase;
  font-size: 10px;
  margin-right: 7px;
}

.cv-honors {
  width: 82%;
  border-top: none;
}

.cv-honor {
  display: grid;
  grid-template-columns: 54px minmax(0, 1fr);
  gap: 15px;
  padding: 18px 0;
  border-bottom: none;
}

.cv-honor-year {
  color: #1683B8;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 1px;
}

.cv-honor p {
  color: #40566A;
  font-size: 16px;
  line-height: 1.7;
  margin: 0;
}

.cv-methods {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 300px));
  gap: 12px 14px;
  align-items: stretch;
  justify-content: start;
}

.cv-method {
  box-sizing: border-box;
  width: 100%;
  height: 68px;
  display: flex;
  align-items: center;
  padding: 9px 14px;
  background: #F0F5F8;
  border-left: 2px solid #1683B8;
  color: #40566A;
  font-size: 15.5px;
  line-height: 1.45;
}

.cv-method span {
  display: inline-block;
  transform-origin: left center;
  transition: transform 0.2s ease, color 0.2s ease, font-weight 0.2s ease;
}

@media (hover: hover) and (pointer: fine) {
  .cv-method:hover span {
    transform: scale(1.08);
    color: #123B60;
    font-weight: 600;
  }
}

.cv-contact {
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  width: 100vw;
  box-sizing: border-box;
  margin-top: 12px;
  padding: 38px clamp(75px, 10vw, 170px);
  color: #fff;
  background:
    radial-gradient(ellipse at 88% 35%, rgba(35, 143, 184, .28), transparent 42%),
    linear-gradient(120deg, #071729, #102F4D 68%, #0B253D);
}

.cv-contact .cv-section-kicker { color: #78D7F5; }
.cv-contact h2 {
  color: #fff;
  font-size: 30px;
  margin: 0 0 10px;
}
.cv-contact-intro {
  color: #C6D8E5;
  font-size: 14px;
  line-height: 1.8;
  margin: 0 0 23px;
}
.cv-contact-links {
  display: flex;
  flex-wrap: wrap;
  gap: 13px 28px;
}
.cv-contact-links a {
  color: #8DDCFB;
  font-size: 14px;
  text-decoration: none;
}
.cv-contact-links a:hover { color: #fff; text-decoration: underline; }

@media (max-width: 850px) {
  .cv-page {
    padding-left: 30px;
    padding-right: 30px;
  }
  .cv-hero {
    padding: 50px 30px;
    margin-bottom: 50px;
  }
  .cv-contact {
    padding-left: 30px;
    padding-right: 30px;
  }
  .cv-layout {
    grid-template-columns: 1fr;
    gap: 42px;
  }
  .cv-main {
    width: 100%;
    margin-left: 0;
    margin-right: 0;
  }
  .cv-top-grid {
    grid-template-columns: 1fr;
    gap: 0;
  }
  .cv-top-grid > .cv-academic-column {
    transform: none;
  }
   .cv-methods {
    grid-template-columns: repeat(2, minmax(0, 260px));
  }
  .cv-sidebar { position: static; }
  .cv-timeline-item {
    display: block;
  }
}

@media (max-width: 560px) {
  .cv-page {
    padding-left: 20px;
    padding-right: 20px;
    padding-bottom: 48px;
  }
  .cv-hero { padding: 42px 22px; }
  .cv-contact {
    padding-left: 22px;
    padding-right: 22px;
  }
  .cv-hero p { font-size: 14px; }
  .cv-main-section { margin-bottom: 45px; }
  .cv-main-section h2 { font-size: 25px; }
  .cv-timeline-item {
    display: block;
  }
  .cv-timeline-date { margin-bottom: 7px; }
  .cv-methods { grid-template-columns: 1fr; }
  .cv-contact { padding: 30px 24px; }
  .cv-publication {
    grid-template-columns: 1fr;
    row-gap: 5px;
    padding: 21px 0 23px;
  }
  .cv-publication:first-child { padding-top: 0; }
  .cv-publication-year {
    font-size: 15px;
    letter-spacing: 1px;
  }
  .cv-publication h3 { font-size: 17px; }
  .cv-publication a { margin-left: 3px; }
  .cv-honor { grid-template-columns: 43px minmax(0, 1fr); }
}
</style>

<div class="cv-page">

  <section class="cv-hero">
    <div class="cv-kicker">ACADEMIC PROFILE · CURRICULUM VITAE</div>
    <h1>Curriculum Vitae</h1>
    <p>
      Academic background, research appointments, and professional experience
      in thunderstorm physics, atmospheric electricity, and radar meteorology.
    </p>
  </section>

  <div class="cv-layout">

    <aside class="cv-sidebar">
      <div class="cv-sidebar-label">ACADEMIC PROFILE</div>
      <h2>Chuanhong Zhao</h2>
      <div class="cv-position">
        Associate Professor<br>
        School of Atmospheric Sciences<br>
        Chengdu University of Information Technology, China
      </div>

      <div class="cv-sidebar-divider"></div>

      <h3>RESEARCH FOCUS</h3>
      <p>
        Thunderstorm dynamics, cloud microphysics, atmospheric electricity,
        and radar remote sensing.
      </p>

      <div class="cv-sidebar-divider"></div>

      <h3>CONTACT</h3>
      <p><a href="mailto:zch@cuit.edu.cn">zch@cuit.edu.cn</a></p>
      <p><a href="https://orcid.org/0000-0001-6307-8647" target="_blank" rel="noopener">ORCID: 0000-0001-6307-8647</a></p>

      <div class="cv-sidebar-divider"></div>

      <h3>INSTITUTION</h3>
      <p>Chengdu University of Information Technology</p>
    </aside>

    <main class="cv-main">

      <div class="cv-top-grid">

      <section class="cv-main-section">
        <div class="cv-section-kicker">01 / PROFESSIONAL EXPERIENCE</div>
        <h2>Research Appointments</h2>
        <div class="cv-timeline">

          <article class="cv-timeline-item">
            <div class="cv-timeline-date">AUGUST 2025 – AUGUST 2027</div>
            <h3>Postdoctoral Researcher</h3>
            <p>University of Helsinki, Finland</p>
          </article>

          <article class="cv-timeline-item">
            <div class="cv-timeline-date">DECEMBER 2023 – PRESENT</div>
            <h3>Associate Professor</h3>
            <p>School of Atmospheric Sciences<br>Chengdu University of Information Technology, China</p>
          </article>

          <article class="cv-timeline-item">
            <div class="cv-timeline-date">DECEMBER 2022 – AUGUST 2027</div>
            <h3>Postdoctoral Researcher</h3>
            <p>Fudan University, China</p>
          </article>

        </div>
      </section>

      <div class="cv-academic-column">

      <section class="cv-main-section">
        <div class="cv-section-kicker">02 / ACADEMIC BACKGROUND</div>
        <h2>Education</h2>
        <div class="cv-timeline">
          <article class="cv-timeline-item">
            <div class="cv-timeline-date">SEPTEMBER 2019 – JUNE 2022</div>
            <h3>Ph.D. in Atmospheric Science</h3>
            <p>Fudan University, China</p>
          </article>
        </div>
      </section>

      <section class="cv-main-section">
        <div class="cv-section-kicker">03 / RECOGNITION</div>
        <h2>Selected Honors</h2>
        <div class="cv-honors">
          <div class="cv-honor">
            <div class="cv-honor-year">2022</div>
            <p>Outstanding Graduate of Shanghai</p>
          </div>
          <div class="cv-honor">
            <div class="cv-honor-year">2021</div>
            <p>National Scholarship for Doctoral Students, Fudan University</p>
          </div>
          <div class="cv-honor">
            <div class="cv-honor-year">2020</div>
            <p>National Scholarship for Doctoral Students, Fudan University</p>
          </div>
        </div>
      </section>
      </div>

      </div>

      <section class="cv-main-section">
        <div class="cv-section-kicker">04 / RESEARCH CONTRIBUTIONS</div>
        <h2>Selected Publications</h2>
        <div class="cv-publications">

          <article class="cv-publication">
            <div class="cv-publication-year">2026</div>
            <div class="cv-publication-content">
              <h3>Physical Interpretation and Implications of Convective Impulses in Thunderstorms Based on Lightning and Polarimetric Radar Observations</h3>
              <p class="cv-publication-authors">
                <strong>Chuanhong Zhao</strong>, Yijun Zhang, Dong Zheng, Liangtao Xu, and Wen Yao.
              </p>
              <p class="cv-publication-details">
                <em>Atmospheric Chemistry and Physics</em>, <strong>26</strong>, 11091–11110.
                <a href="https://doi.org/10.5194/acp-26-11091-2026" target="_blank" rel="noopener">Article ↗</a>
              </p>
              <p class="cv-publication-corresponding"><span>Corresponding authors</span>Chuanhong Zhao and Yijun Zhang</p>
            </div>
          </article>

          <article class="cv-publication">
            <div class="cv-publication-year">2024</div>
            <div class="cv-publication-content">
              <h3>Technical note: On the ice microphysics of isolated thunderstorms and non-thunderstorms in southern China – a radar polarimetric perspective</h3>
              <p class="cv-publication-authors">
                <strong>Chuanhong Zhao</strong>, Yijun Zhang, Dong Zheng, Haoran Li, Sai Du, Xueyan Peng, Xiantong Liu, Pengguo Zhao, Jiafeng Zheng, and Juan Shi.
              </p>
              <p class="cv-publication-details">
                <em>Atmospheric Chemistry and Physics</em>, <strong>24</strong>, 11637–11651.
                <a href="https://doi.org/10.5194/acp-24-11637-2024" target="_blank" rel="noopener">Article ↗</a>
              </p>
              <p class="cv-publication-corresponding"><span>Corresponding authors</span>Chuanhong Zhao and Yijun Zhang</p>
            </div>
          </article>

        </div>
      </section>

      <section class="cv-main-section">
        <div class="cv-section-kicker">05 / TECHNICAL EXPERTISE</div>
        <h2>Research Methods</h2>
        <div class="cv-methods">
          <div class="cv-method"><span>Polarimetric Radar Analysis</span></div>
          <div class="cv-method"><span>Rapid-Update Phased-Array Radar Observations</span></div>
          <div class="cv-method"><span>Joint Radar–Lightning Analysis</span></div>
          <div class="cv-method"><span>Hydrometeor Identification</span></div>
          <div class="cv-method"><span>Three-Dimensional Polarimetric Column Characterization</span></div>
          <div class="cv-method"><span>MATLAB-Based Scientific Data Analysis and Visualization</span></div>
        </div>
      </section>

    </main>
  </div>

  <section class="cv-contact">
    <div class="cv-section-kicker">ACADEMIC INQUIRIES · COLLABORATION</div>
    <h2>Contact</h2>
    <p class="cv-contact-intro">
      For academic collaboration, research discussion, and professional inquiries.
    </p>
    <div class="cv-contact-links">
      <a href="mailto:zch@cuit.edu.cn">zch@cuit.edu.cn</a>
      <a href="https://orcid.org/0000-0001-6307-8647" target="_blank" rel="noopener">ORCID Profile ↗</a>
    </div>
  </section>

</div>
