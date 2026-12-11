---
layout: page
title: Home
permalink: /
---

<style>
.home-section {
  width: 100vw;
  max-width: none;
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  box-sizing: border-box;

  padding-left: clamp(75px, 10vw, 170px);
  padding-right: clamp(75px, 10vw, 170px);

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


/* RESEARCH INTERESTS — Editorial Grid */

.home-card-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
  margin-top: 34px;
  align-items: stretch;
}

.home-card {
  position: relative;
  min-height: 235px;
  padding: 32px 34px;
  background: #FFFFFF;
  border: 1px solid #D8E5EE;
  border-top: 3px solid #1683B8;
  border-radius: 4px;
  box-shadow: 0 4px 18px rgba(20, 65, 100, 0.035);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.home-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 30px rgba(20, 65, 100, 0.09);
}

.home-card-number {
  color: #1683B8;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 2px;
  line-height: 1.6;
}

.home-card h3 {
  color: #123B60;
  font-size: 21px;
  font-weight: 700;
  line-height: 1.4;
  margin: 17px 0 13px;
}

.home-card p {
  color: #526477;
  font-size: 15px;
  font-weight: 400;
  line-height: 1.9;
  margin: 0;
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
  flex-direction: column;
  align-items: stretch;
  justify-content: center;
  gap: 18px;
}

.home-observation-label {
  color: #8DDCFB;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 3px;
  line-height: 1.5;
  padding-left: 2px;
  display: flex;
  align-items: center;
  gap: 14px;
}

.home-observation-label::after {
  content: "";
  display: block;
  height: 1px;
  flex: 1;
  background: linear-gradient(90deg, rgba(141, 220, 251, 0.55), transparent);
}

.home-observation-frame {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 9;
  overflow: hidden;
  border: 1px solid rgba(141, 216, 245, 0.34);
  border-radius: 5px;
  box-shadow: 0 22px 55px rgba(0, 0, 0, 0.28);
  background: #102F4D;
}

.home-observation-frame::after {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  background:
    linear-gradient(120deg,
      rgba(7, 23, 41, 0.28) 0%,
      rgba(16, 47, 77, 0.14) 48%,
      rgba(7, 23, 41, 0.24) 100%);
}

.home-observation-image {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: saturate(0.86) brightness(0.88) contrast(1.04);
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
  width: 100vw;
  max-width: none;
  position: relative;
  left: 50%;
  transform: translateX(-50%);
  margin: 80px 0 100px;
  padding: 75px clamp(45px, 8vw, 130px);
  display: grid;
  grid-template-columns: minmax(0, 0.95fr) minmax(0, 1.05fr);
  gap: clamp(55px, 7vw, 110px);
  align-items: start;
  box-sizing: border-box;
  background: #EDF4F8;
}


.home-about-left {
  position: relative;
}

.home-about-eyebrow {
  color: #1683B8;
  font-size: 18px;
  font-weight: 700;
  letter-spacing: 3.5px;
  margin-bottom: 26px;
}

.home-about-title {
  color: #123B60;
  font-size: clamp(30px, 3vw, 42px);
  font-weight: 650;
  line-height: 1.3;
  letter-spacing: -0.8px;
  margin: 0 0 28px;
}

.home-about-line {
  width: 62px;
  height: 3px;
  background: #28A9D2;
  margin-bottom: 30px;
}

.home-about-intro {
  color: #344B60;
  font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
  font-size: 17px;
  font-weight: 400;
  line-height: 1.95;
  letter-spacing: 0.1px;
  text-align: left;
}

.home-about-intro p {
  margin-bottom: 24px;
}

.home-about-intro p {
  margin-bottom: 18px;
}


/* ABOUT ME — Academic Background */

.home-about-right {
  padding-top: 0;
}

.home-about-focus-label {
  color: #1683B8;
  font-size: 18px;
  font-weight: 700;
  letter-spacing: 3.5px;
  margin-bottom: 26px;
}

.home-about-academic-title {
  color: #123B60;
  font-size: clamp(30px, 3vw, 42px);
  font-weight: 650;
  line-height: 1.3;
  letter-spacing: -0.8px;
  margin: 0 0 28px;
}

.home-timeline {
  border-left: 2px solid #C9E3F2;
  padding-left: 28px;
  margin: 25px 0 10px 28px;
}

.home-timeline-item {
  position: relative;
  margin-bottom: 30px;
}

.home-timeline-item h3 {
  color: #123B60;
  font-size: 20px;
  font-weight: 700;
  line-height: 1.45;
  margin: 0 0 9px;
}

.home-timeline-item p {
  color: #526477;
  font-size: 16px;
  line-height: 1.8;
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
/* About Me — spacing refinement */

/* Remove the white gap between Hero and About Me */
.home-hero {
  margin-bottom: 0 !important;
}

.home-about {
  margin-top: 0 !important;
  padding-left: clamp(75px, 10vw, 170px);
  padding-right: clamp(75px, 10vw, 170px);
}

/* HOME HERO — Typography Refinement */

.home-hero {
  font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
}

.home-hero-kicker {
  font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 3.5px;
  line-height: 1.6;
}

.home-hero h1 {
  font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
  font-size: clamp(46px, 5vw, 64px);
  font-weight: 750;
  line-height: 1.12;
  letter-spacing: -1.8px;
}

.home-hero-name-cn {
  font-size: 25px;
  font-weight: 500;
  letter-spacing: 3px;
  line-height: 1.5;
}

.home-hero-role {
  font-size: 23px;
  font-weight: 600;
  line-height: 1.5;
  letter-spacing: 0.2px;
}

.home-hero-affiliation {
  font-size: 17px;
  font-weight: 400;
  line-height: 1.8;
  letter-spacing: 0.2px;
}

.home-hero-focus-label {
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 2.5px;
}

.home-hero-focus {
  font-size: 17px;
  font-weight: 400;
  line-height: 1.9;
  letter-spacing: 0.2px;
}

.home-hero-links {
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 0.4px;
}
/* HOME — Reduce the white gap below navigation, matching Publications */

body:has(.home-hero) .home-hero {
  margin-top: -32px !important;
}

body:has(.home-hero) .post-header {
  display: none !important;
}
  /* =========================================
   TEACHING & OUTREACH
========================================= */

.home-teaching-section {
  background: #F0F4F7;
  padding-top: 46px;
  padding-bottom: 46px;
}

.teaching-layout {
  display: grid;
  grid-template-columns: minmax(0, 0.85fr) minmax(0, 1.15fr);
  gap: 30px;
  align-items: stretch;
  margin-top: 32px;
}

/* LEFT: COURSES */

.teaching-courses {
  padding: 30px 12px 24px 50px;
}

.teaching-column-label {
  color: #1683B8;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2.2px;
  margin-bottom: 16px;
}

.teaching-heading {
  color: #123B60;
  font-size: 27px;
  font-weight: 700;
  margin: 0 0 24px;
}

.teaching-course-list {
  border-top: none;
  max-width: 470px;
}

.teaching-course-item {
  display: grid;
  grid-template-columns: 42px minmax(0, 1fr);
  align-items: center;
  gap: 12px;
  min-height: 64px;
  border-bottom: 1px solid #CBD8E2;
  color: #29445D;
  font-size: 17px;
  font-weight: 500;
  line-height: 1.5;
}

.teaching-course-number {
  color: #1683B8;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 1px;
}

/* RIGHT: SCIENCE COMMUNICATION */

.teaching-outreach {
  background: #0B1E3A;
  color: #FFFFFF;
  padding: 36px 38px;
  min-width: 0;
}

.teaching-outreach .teaching-column-label {
  color: #55C7E8;
}

.teaching-brand-title {
  color: #FFFFFF;
  font-size: clamp(34px, 3.5vw, 48px);
  font-weight: 700;
  line-height: 1.08;
  letter-spacing: -1px;
  margin: 18px 0 12px;
}

.teaching-brand-subtitle {
  color: #8FCDE0;
  font-size: 13px;
  line-height: 1.7;
  margin-bottom: 24px;
}

.teaching-brand-description {
  color: #D5E1EC;
  font-size: 15px;
  line-height: 1.9;
}

.teaching-brand-description strong {
  color: #FFFFFF;
}

.teaching-featured-series {
  border-top: 1px solid rgba(255,255,255,0.2);
  margin-top: 28px;
  padding-top: 22px;
}

.teaching-series-label {
  color: #55C7E8;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;
  margin-bottom: 12px;
}

.teaching-featured-series h4 {
  color: #FFFFFF;
  font-size: 20px;
  font-weight: 650;
  margin: 0 0 10px;
}

.teaching-featured-series p {
  color: #C2D0DF;
  font-size: 14px;
  line-height: 1.8;
  margin-bottom: 0;
}

.teaching-qr-area {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  border-top: 1px solid rgba(255,255,255,0.2);
  margin-top: 26px;
  padding-top: 20px;
}

.teaching-qr-caption {
  color: #8FCDE0;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.8px;
}

.teaching-qr-image {
  display: block;
  width: 140px;
  height: 140px;
  flex: 0 0 140px;
  object-fit: contain;
  padding: 5px;
  box-sizing: border-box;
  background: #FFFFFF;
  image-rendering: pixelated;
  transition: transform 0.25s ease;
  transform-origin: center center;
}

@media (hover: hover) and (pointer: fine) {
  .teaching-qr-image:hover {
    transform: scale(1.12);
  }
}

/* RESPONSIVE */

@media (max-width: 800px) {
  .teaching-layout {
    grid-template-columns: 1fr;
    gap: 22px;
  }

  .teaching-courses {
    padding-right: 0;
  }

  .teaching-outreach {
    padding: 30px 26px;
  }
}

@media (max-width: 500px) {
  .teaching-outreach {
    padding: 26px 20px;
  }

  .teaching-course-item {
    font-size: 14px;
  }

  .teaching-qr-image {
    width: 112px;
    height: 112px;
    flex-basis: 112px;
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
    <div class="home-observation-label">
      ATMOSPHERIC OBSERVATION
    </div>
    <div class="home-observation-frame">
      <img
        class="home-observation-image"
        src="/assets/img/atmospheric_observation.jpg"
        alt="Atmospheric observation and research"
      >
    </div>
  </div>

</div>

<!-- ABOUT ME -->

<section class="home-about">

  <div class="home-about-left">

    <div class="home-about-eyebrow">
      ABOUT ME
    </div>

 <h2 class="home-about-title">
  Researcher in<br>
  Atmospheric Physics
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
    ACADEMIC BACKGROUND
  </div>

  <h2 class="home-about-academic-title">
    Education<br>
    & Academic Experience
  </h2>

  <div class="home-timeline">

    <div class="home-timeline-item">
      <h3>Ph.D. in Atmospheric Science</h3>
      <p>Fudan University · June 2022</p>
    </div>

    <div class="home-timeline-item">
      <h3>Postdoctoral Research</h3>
      <p>Fudan University and University of Helsinki</p>
    </div>

    <div class="home-timeline-item">
      <h3>Associate Professor</h3>
      <p>
        School of Atmospheric Sciences<br>
        Chengdu University of Information Technology
      </p>
    </div>

  </div>

  </div>

</section>



<!-- RESEARCH INTERESTS -->

<div class="home-section">

  <div class="home-section-label">RESEARCH</div>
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

<!-- TEACHING AND OUTREACH -->

<div class="home-section home-teaching-section">

  <div class="home-section-label">
    TEACHING & OUTREACH
  </div>

  <h2 class="home-section-title">
    Teaching & Science Communication
  </h2>

  <div class="teaching-layout">

    <!-- LEFT: TEACHING -->

    <div class="teaching-courses">

      <div class="teaching-column-label">
        01 / TEACHING
      </div>

      <h3 class="teaching-heading">
        Courses Taught
      </h3>

      <div class="teaching-course-list">

        <div class="teaching-course-item">
          <span class="teaching-course-number">01</span>
          <span>Cloud and Precipitation Physics</span>
        </div>

        <div class="teaching-course-item">
          <span class="teaching-course-number">02</span>
          <span>Fundamentals of Atmospheric Electricity</span>
        </div>

        <div class="teaching-course-item">
          <span class="teaching-course-number">03</span>
          <span>Satellite Meteorology</span>
        </div>

        <div class="teaching-course-item">
          <span class="teaching-course-number">04</span>
          <span>Atmospheric Observation</span>
        </div>

        <div class="teaching-course-item">
          <span class="teaching-course-number">05</span>
          <span>Radar Meteorology</span>
        </div>

        <div class="teaching-course-item">
          <span class="teaching-course-number">06</span>
          <span>Advanced Atmospheric Physics</span>
        </div>

      </div>

    </div>

    <!-- RIGHT: SCIENCE COMMUNICATION -->

    <div class="teaching-outreach">

      <div class="teaching-column-label">
        02 / ACADEMIC OUTREACH
      </div>

      <h3 class="teaching-brand-title">
        Thunderstorm Science
      </h3>

      <div class="teaching-brand-subtitle">
        雷暴圈 · Chinese-language Science Communication Platform
      </div>

      <div class="teaching-brand-description">
        Through my Chinese-language science communication platform,
        <strong>雷暴圈 (Thunderstorm Science)</strong>, I share discussions
        of thunderstorm science, radar observations, and atmospheric electricity.
      </div>

      <div class="teaching-featured-series">

        <div class="teaching-series-label">
          FEATURED SERIES
        </div>

        <h4>Classic Rereading</h4>

        <p>
          Revisiting influential studies and field experiments,
          examining how observations shaped our understanding of storms
          and which questions remain open.
        </p>

      </div>

      <div class="teaching-qr-area">

        <div class="teaching-qr-caption">
          FOLLOW ON WECHAT
        </div>

        <img
          class="teaching-qr-image"
          src="/assets/img/wechat_qr.png"
          alt="WeChat QR code for following Thunderstorm Science"
        >

      </div>

    </div>
  </div>

</div>
---
