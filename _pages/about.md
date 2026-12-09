---
layout: page
title: Home
permalink: /
---

<style>
.home-section {
  margin: 58px 0;
}

.home-section-label {
  color: #1683B8;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2.5px;
  margin-bottom: 9px;
}

.home-section-title {
  color: #123B60;
  font-size: 30px;
  font-weight: 700;
  margin-top: 0;
  margin-bottom: 24px;
}

.home-intro {
  font-size: 16px;
  line-height: 1.95;
  color: #40546A;
}

.home-card-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
  margin-top: 24px;
}

.home-card {
  background: linear-gradient(145deg, #F4F9FD, #FFFFFF);
  border: 1px solid #DCEAF4;
  border-radius: 12px;
  padding: 25px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.home-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 28px rgba(20, 65, 100, 0.09);
}

.home-card-number {
  color: #1683B8;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 2px;
}

.home-card h3 {
  color: #123B60;
  font-size: 19px;
  margin-top: 12px;
  margin-bottom: 12px;
}

.home-card p {
  color: #526477;
  font-size: 14px;
  line-height: 1.8;
  margin-bottom: 0;
}

.home-timeline {
  border-left: 2px solid #C9E3F2;
  padding-left: 25px;
  margin: 25px 0 10px 8px;
}

.home-timeline-item {
  position: relative;
  margin-bottom: 27px;
}

.home-timeline-item:before {
  content: "";
  position: absolute;
  left: -33px;
  top: 7px;
  width: 13px;
  height: 13px;
  border-radius: 50%;
  background: #1683B8;
  border: 3px solid #E8F4FA;
}

.home-timeline-item h3 {
  color: #123B60;
  font-size: 17px;
  margin: 0 0 5px;
}

.home-timeline-item p {
  color: #526477;
  font-size: 14px;
  line-height: 1.7;
  margin: 0;
}

.home-outreach {
  background: linear-gradient(120deg, #EDF7FC, #F6FAFD);
  border: 1px solid #D8EAF4;
  border-radius: 14px;
  padding: 30px;
}

.home-outreach h3 {
  color: #123B60;
  font-size: 22px;
  margin-top: 0;
}

.home-outreach p {
  color: #40546A;
  line-height: 1.9;
}

.home-links a {
  color: #8DDCFB;
  text-decoration: none;
}

.home-links a:hover {
  color: #FFFFFF;
  text-decoration: underline;
}
/* Editorial Hero */

.home-hero {
  position: relative;
  overflow: hidden;
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  align-items: center;
  gap: 35px;
  min-height: 470px;
  padding: 65px 55px;
  margin: 12px 0 65px;
  border-radius: 4px;
  color: #fff;
  background:
    radial-gradient(ellipse at 78% 48%, rgba(30, 120, 160, 0.32), transparent 48%),
    linear-gradient(120deg, #071729, #102F4D 65%, #0B253D);
}

.home-hero-content {
  position: relative;
  z-index: 2;
}

.home-hero-kicker {
  color: #78D7F5;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 3px;
  margin-bottom: 28px;
}

.home-hero h1 {
  color: #fff !important;
  font-size: clamp(36px, 5vw, 54px);
  line-height: 1.2;
  font-weight: 700;
  margin: 0 0 18px;
}

.home-hero-name-cn {
  color: #B8D9EA;
  font-size: 0.62em;
  font-weight: 400;
}

.home-hero-role {
  color: #A9DDF1;
  font-size: 19px;
  margin-bottom: 12px;
}

.home-hero-affiliation {
  color: #D1E2EC;
  font-size: 14px;
  line-height: 1.9;
}

.home-hero-divider {
  width: 55px;
  height: 2px;
  background: #46C5EA;
  margin: 28px 0;
}

.home-hero-focus-label {
  color: #78D7F5;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2.5px;
}

.home-hero-focus {
  color: #E5F2F8;
  font-size: 14px;
  line-height: 2;
  margin-top: 10px;
}

.home-hero-links {
  color: #C4D9E6;
  font-size: 13px;
  line-height: 2.2;
  margin-top: 20px;
}

.home-hero-links a {
  color: #83D8F5;
  text-decoration: none;
}

.home-hero-visual {
  position: relative;
  min-height: 320px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.home-radar {
  position: relative;
  width: min(310px, 100%);
  aspect-ratio: 1;
  border-radius: 50%;
  border: 1px solid rgba(117, 211, 244, 0.45);
  background: repeating-radial-gradient(
    circle,
    transparent 0,
    transparent 38px,
    rgba(117, 211, 244, 0.16) 39px,
    transparent 40px
  );
  box-shadow: 0 0 65px rgba(43, 164, 210, 0.12);
}

.home-radar:before,
.home-radar:after {
  content: "";
  position: absolute;
  background: rgba(117, 211, 244, 0.25);
}

.home-radar:before {
  width: 1px;
  height: 100%;
  left: 50%;
}

.home-radar:after {
  height: 1px;
  width: 100%;
  top: 50%;
}

.home-radar-center {
  position: absolute;
  width: 12px;
  height: 12px;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  border-radius: 50%;
  background: #8DE8FF;
  box-shadow: 0 0 20px #56D8FF;
}

.home-radar-point {
  position: absolute;
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: #FFD68A;
  box-shadow: 0 0 14px rgba(255, 214, 138, 0.8);
}

.home-radar-point.one {
  top: 26%;
  left: 66%;
}

.home-radar-point.two {
  top: 63%;
  left: 27%;
}

.home-radar-point.three {
  top: 73%;
  left: 68%;
}

.home-radar-caption {
  position: absolute;
  bottom: -35px;
  left: 50%;
  transform: translateX(-50%);
  color: #8DBDD2;
  font-size: 10px;
  letter-spacing: 2px;
  white-space: nowrap;
}

@media (max-width: 650px) {
  .home-hero {
    grid-template-columns: 1fr;
    padding: 42px 25px;
    gap: 10px;
  }

  .home-hero-visual {
    min-height: 260px;
  }

  .home-radar {
    width: 230px;
  }
}
@media (max-width: 650px) {
  .home-card-grid {
    grid-template-columns: 1fr;
  }

  .home-section {
    margin: 42px 0;
  }
}
  /* Dark academic navigation */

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

.navbar .dropdown-item {
  color: #D7E8F2;
}

.navbar .dropdown-item:hover {
  color: #70D8F5;
  background-color: #183D5B;
}
/* Full-width editorial hero */

.post-title {
  display: none;
}

.home-hero {
  width: 100vw;
  position: relative;
  left: 50%;
  margin-left: -50vw;
  max-width: none;

  min-height: 620px;
  grid-template-columns: minmax(0, 0.9fr) minmax(0, 1.1fr);
  gap: 50px;

  padding: 90px clamp(40px, 9vw, 160px);
  margin-bottom: 85px;

  border-radius: 0;
}

.home-hero h1 {
  font-size: clamp(42px, 4.5vw, 68px);
  white-space: normal;
}

.home-hero-visual {
  min-height: 420px;
}

.home-radar {
  width: min(430px, 90%);
}

@media (max-width: 650px) {
  .home-hero {
    width: 100vw;
    min-height: auto;
    grid-template-columns: 1fr;
    padding: 55px 25px;
    gap: 20px;
  }

  .home-hero-visual {
    min-height: 280px;
  }
}
  
/* About Me — Editorial layout */

.home-about {
  position: relative;
  left: calc((100vw - 100%) / -2);
  width: 100vw;
  max-width: none;
  margin: 110px 0 130px;
  padding: 0 clamp(45px, 7vw, 115px);
  display: grid;
  grid-template-columns: minmax(0, 0.95fr) minmax(0, 1.05fr);
  gap: clamp(55px, 7vw, 110px);
  align-items: start;
  box-sizing: border-box;
}


.home-about-left {
  position: relative;
}

.home-about-eyebrow {
  color: #1683B8;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 3px;
  margin-bottom: 20px;
}

.home-about-title {
  color: #102F4D;
  font-size: clamp(32px, 3.5vw, 43px);
  font-weight: 700;
  line-height: 1.2;
  margin: 0 0 25px;
}

.home-about-line {
  width: 52px;
  height: 3px;
  background: #28A9D2;
  margin-bottom: 28px;
}

.home-about-intro {
  color: #40546A;
  font-size: 15px;
  line-height: 2;
}

.home-about-intro p {
  margin-bottom: 18px;
}

.home-about-right {
  padding-top: 48px;
}

.home-about-focus-label {
  color: #1683B8;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2.5px;
  margin-bottom: 20px;
}

.home-about-focus {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0;
  border-top: 1px solid #DCE7EF;
}

.home-about-focus-item {
  padding: 22px 16px 22px 0;
  border-bottom: 1px solid #DCE7EF;
}

.home-about-focus-number {
  color: #1683B8;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.5px;
  margin-bottom: 10px;
}

.home-about-focus-item h3 {
  color: #123B60;
  font-size: 17px;
  font-weight: 700;
  line-height: 1.45;
  margin: 0 0 9px;
}

.home-about-focus-item p {
  color: #65788A;
  font-size: 13px;
  line-height: 1.8;
  margin: 0;
}

.home-about-method {
  margin-top: 28px;
  padding: 22px 25px;
  background: #F3F8FB;
  border-left: 3px solid #28A9D2;
}

.home-about-method-label {
  color: #1683B8;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;
  margin-bottom: 9px;
}

.home-about-method p {
  color: #40546A;
  font-size: 13px;
  line-height: 1.9;
  margin: 0;
}

@media (max-width: 768px) {
  .home-about {
    grid-template-columns: 1fr;
    gap: 20px;
    margin: 60px 0;
  }

  .home-about-right {
    padding-top: 0;
  }
}


/* About Me — Wide Editorial Layout */

.home-about {
  width: 100%;
  max-width: 1440px;
  margin: 110px auto 130px;
  padding: 0 clamp(30px, 5vw, 80px);
  display: grid;
  grid-template-columns: minmax(0, 0.95fr) minmax(0, 1.05fr);
  gap: clamp(65px, 8vw, 125px);
  align-items: start;
}

.home-about-left {
  position: relative;
}

.home-about-eyebrow {
  color: #1683B8;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 3.5px;
  margin-bottom: 25px;
}

.home-about-title {
  color: #102F4D;
  font-size: clamp(40px, 4.2vw, 58px);
  font-weight: 700;
  line-height: 1.14;
  margin: 0 0 30px;
}

.home-about-line {
  width: 65px;
  height: 3px;
  background: #28A9D2;
  margin-bottom: 35px;
}

.home-about-intro {
  color: #40546A;
  font-size: 16px;
  line-height: 2.05;
}

.home-about-intro p {
  margin-bottom: 22px;
}

.home-about-right {
  padding-top: 65px;
}

.home-about-focus-label {
  color: #1683B8;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 3px;
  margin-bottom: 25px;
}

.home-about-focus {
  display: grid;
  grid-template-columns: 1fr 1fr;
  column-gap: 35px;
  border-top: 1px solid #DCE7EF;
}

.home-about-focus-item {
  padding: 27px 5px 27px 0;
  border-bottom: 1px solid #DCE7EF;
}

.home-about-focus-number {
  color: #1683B8;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 1.5px;
  margin-bottom: 13px;
}

.home-about-focus-item h3 {
  color: #123B60;
  font-size: 19px;
  font-weight: 700;
  line-height: 1.45;
  margin: 0 0 12px;
}

.home-about-focus-item p {
  color: #65788A;
  font-size: 14px;
  line-height: 1.9;
  margin: 0;
}

.home-about-method {
  margin-top: 32px;
  padding: 25px 28px;
  background: #F3F8FB;
  border-left: 3px solid #28A9D2;
}

.home-about-method-label {
  color: #1683B8;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2.5px;
  margin-bottom: 12px;
}

.home-about-method p {
  color: #40546A;
  font-size: 14px;
  line-height: 1.9;
  margin: 0;
}

@media (max-width: 900px) {
  .home-about {
    grid-template-columns: 1fr;
    gap: 30px;
    margin: 75px auto;
  }

  .home-about-right {
    padding-top: 0;
  }
}

@media (max-width: 520px) {
  .home-about {
    padding: 0 22px;
  }

  .home-about-focus {
    grid-template-columns: 1fr;
  }
}


</style>

<!-- HERO -->

<div class="home-hero">

  <div class="home-hero-content">

    <div class="home-hero-kicker">
      ATMOSPHERIC SCIENCE · RESEARCH
    </div>

    <h1>
      Chuanhong Zhao
      <span class="home-hero-name-cn">赵川鸿</span>
    </h1>

    <div class="home-hero-role">
      Associate Professor
    </div>

    <div class="home-hero-affiliation">
      School of Atmospheric Sciences<br>
      Chengdu University of Information Technology, China
    </div>

    <div class="home-hero-divider"></div>

    <div class="home-hero-focus-label">
      RESEARCH FOCUS
    </div>

    <div class="home-hero-focus">
      Thunderstorm Electricity<br>
      Cloud Microphysics<br>
      Radar Meteorology
    </div>

    <div class="home-hero-links">
      Email: <a href="mailto:zch@cuit.edu.cn">zch@cuit.edu.cn</a><br>
      ORCID:
      <a href="https://orcid.org/0000-0001-6307-8647"
         target="_blank" rel="noopener">
        0000-0001-6307-8647
      </a>
    </div>

  </div>

  <div class="home-hero-visual">
    <div class="home-radar">
      <div class="home-radar-center"></div>
      <div class="home-radar-point one"></div>
      <div class="home-radar-point two"></div>
      <div class="home-radar-point three"></div>
      <div class="home-radar-caption">
        ATMOSPHERIC OBSERVATION
      </div>
    </div>
  </div>

</div>

<!-- ABOUT ME -->

<section class="home-about">

  <div class="home-about-left">

    <div class="home-about-eyebrow">
      ABOUT ME / 01
    </div>

    <h2 class="home-about-title">
      Understanding the<br>
      Physics of<br>
      Thunderstorms.
    </h2>

    <div class="home-about-line"></div>

    <div class="home-about-intro">

      <p>
        I am an Associate Professor in the School of Atmospheric Sciences
        at Chengdu University of Information Technology. My research focuses
        on the physical processes governing the formation and evolution of
        thunderstorms, particularly the interactions among storm dynamics,
        cloud microphysics, and atmospheric electricity.
      </p>

      <p>
        I combine advanced weather radar observations, lightning measurements,
        and surface-based observations to investigate convective storm
        structures, precipitation processes, and electrical activity.
      </p>

      <p>
        I received my Ph.D. in Atmospheric Science from Fudan University
        in June 2022 and subsequently conducted postdoctoral research
        at Fudan University and the University of Helsinki.
      </p>

    </div>

  </div>

  <div class="home-about-right">

    <div class="home-about-focus-label">
      RESEARCH DIMENSIONS
    </div>

    <div class="home-about-focus">

      <div class="home-about-focus-item">
        <div class="home-about-focus-number">01 / ELECTRICITY</div>
        <h3>Thunderstorm Electricity</h3>
        <p>
          Electrical charge structures, lightning activity,
          and electrification processes in thunderstorms.
        </p>
      </div>

      <div class="home-about-focus-item">
        <div class="home-about-focus-number">02 / MICROPHYSICS</div>
        <h3>Cloud Microphysics</h3>
        <p>
          Mixed-phase processes, ice particles,
          and the formation of precipitation.
        </p>
      </div>

      <div class="home-about-focus-item">
        <div class="home-about-focus-number">03 / RADAR</div>
        <h3>Radar Meteorology</h3>
        <p>
          Polarimetric radar signatures, ZDR and KDP columns,
          and convective storm observations.
        </p>
      </div>

      <div class="home-about-focus-item">
        <div class="home-about-focus-number">04 / ICE PHYSICS</div>
        <h3>Ice-Particle Physics</h3>
        <p>
          Particle orientation, cloud radar observations,
          and electromagnetic scattering simulations.
        </p>
      </div>

    </div>

    <div class="home-about-method">
      <div class="home-about-method-label">
        RESEARCH APPROACH
      </div>
      <p>
        Combining atmospheric observations and physical interpretation
        to understand the evolving structures and processes of convective storms.
      </p>
    </div>

  </div>

</section>



<!-- RESEARCH INTERESTS -->

<div class="home-section">

  <div class="home-section-label">02 / RESEARCH</div>
  <h2 class="home-section-title">Research Interests</h2>

  <div class="home-card-grid">

    <div class="home-card">
      <div class="home-card-number">01 — ATMOSPHERIC ELECTRICITY</div>
      <h3>Thunderstorm Dynamics and Electrification</h3>
      <p>
        Thunderstorm development and evolution, electrical charge structures, lightning activity, and the interactions between storm dynamics and electrical processes.
      </p>
    </div>

    <div class="home-card">
      <div class="home-card-number">02 — CLOUD PHYSICS</div>
      <h3>Cloud Microphysics and Precipitation</h3>
      <p>
        Mixed-phase microphysics, minute-scale rainfall variability, precipitation formation, and microphysical processes governing convective precipitation.
      </p>
    </div>

    <div class="home-card">
      <div class="home-card-number">03 — RADAR METEOROLOGY</div>
      <h3>Polarimetric Radar Meteorology</h3>
      <p>
        ZDR and KDP columns, rapid-update phased-array radar observations, and polarimetric signatures of convective updrafts and microphysical processes.
      </p>
    </div>

    <div class="home-card">
      <div class="home-card-number">04 — ICE-PARTICLE PHYSICS</div>
      <h3>Ice-Particle Scattering and Orientation</h3>
      <p>
        Ice-particle orientation, cloud radar observations, and electromagnetic scattering simulations for interpreting radar measurements in ice clouds.
      </p>
    </div>

  </div>
</div>

<!-- ACADEMIC EXPERIENCE -->

<div class="home-section">

  <div class="home-section-label">03 / ACADEMIC BACKGROUND</div>
  <h2 class="home-section-title">Education & Academic Experience</h2>

  <div class="home-timeline">

    <div class="home-timeline-item">
      <h3>Postdoctoral Research</h3>
      <p>University of Helsinki, Finland</p>
      <p>Ice-particle orientation, cloud radar observations, and electromagnetic scattering simulations.</p>
    </div>

    <div class="home-timeline-item">
      <h3>Postdoctoral Research</h3>
      <p>Fudan University, China</p>
    </div>

    <div class="home-timeline-item">
      <h3>Ph.D. in Atmospheric Science</h3>
      <p>Fudan University, China · June 2022</p>
    </div>

  </div>
</div>

<!-- TEACHING AND OUTREACH -->

<div class="home-section">

  <div class="home-section-label">04 / TEACHING & OUTREACH</div>
  <h2 class="home-section-title">Teaching & Science Communication</h2>

  <div class="home-outreach">

    <h3>雷暴圈 | Thunderstorm Circle</h3>

    <p>
      I am also interested in atmospheric science education and scientific communication. Through <strong>雷暴圈 (Thunderstorm Circle)</strong>, I participate in communicating research advances in thunderstorm electricity and atmospheric physics, while exploring new approaches to student learning and research training.
    </p>

    <p style="font-size: 13px; color: #1683B8; font-weight: 600; margin-bottom: 0;">
      Atmospheric Science · Thunderstorm Electricity · Science Communication
    </p>

  </div>
</div>
---
