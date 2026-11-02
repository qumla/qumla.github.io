---
layout: about
title: Home
permalink: /
description: QuMLa is the Quantum Machine Learning and Algorithms research group at Sejong University, studying quantum machine learning, quantum algorithms, and quantum information theory.
keywords: QuMLa, quantum machine learning, quantum algorithms, quantum information theory, quantum computing, Sejong University, Department of Quantum Information Science and Engineering
og_image: https://qumla.github.io/assets/img/qumla-full.png
subtitle:
selected_papers: true
social: false
contact: true
announcements:
  enabled: true
  scrollable: false
  limit: 3
latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

<style>
  .post > .post-header {
    display: none;
  }

  .qumla-home-logo {
    margin: 0 auto 2rem;
    text-align: center;
  }

  .qumla-home-logo img {
    display: inline-block;
    width: min(700px, 92%);
    height: auto;
  }

  .qumla-home-logo .qumla-logo-dark {
    display: none;
  }

  html[data-theme="dark"] .qumla-home-logo .qumla-logo-light {
    display: none;
  }

  html[data-theme="dark"] .qumla-home-logo .qumla-logo-dark {
    display: inline-block;
  }

  .qumla-home-intro {
    position: relative;
    margin: 0 auto 2.5rem;
    max-width: 900px;
  }

  .qumla-intro-card {
    position: relative;
    overflow: hidden;
    border-radius: 8px;
    padding: 1.6rem 1.8rem;
    font-size: 1.05rem;
    line-height: 1.75;
    border: 1px solid rgba(42, 157, 159, 0.42);
    background: linear-gradient(135deg, rgba(42, 157, 159, 0.08), rgba(20, 33, 61, 0.035));
    box-shadow: 0 18px 45px rgba(20, 33, 61, 0.08);
    text-align: center;
  }

  .qumi-peek {
    display: block;
    position: absolute;
    top: -1.2rem;
    right: clamp(-112px, -9vw, -84px);
    width: clamp(112px, 12vw, 136px);
    height: auto;
    pointer-events: none;
    user-select: none;
    transform: rotate(6deg);
    filter: drop-shadow(0 12px 18px rgba(20, 33, 61, 0.2));
  }

  .qumla-intro-card p {
    margin-bottom: 0.85rem;
  }

  .qumla-intro-card p:last-child {
    margin-bottom: 0;
  }

  .qumla-intro-title {
    margin: 0 0 0.45rem;
    font-size: clamp(1.55rem, 3vw, 2.15rem);
    font-weight: 500;
    line-height: 1.2;
  }

  .qumla-intro-affiliation {
    margin-bottom: 1.15rem;
    font-size: 1.08rem;
  }

  .qumla-focus-tags {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.55rem;
    margin-top: 1.25rem;
  }

  .qumla-focus-label {
    color: var(--global-text-color);
    font-size: 0.9rem;
    font-weight: 700;
    line-height: 1.2;
  }

  .qumla-focus-tags .qumla-topic {
    border: 1px solid rgba(42, 157, 159, 0.35);
    border-radius: 999px;
    padding: 0.35rem 0.72rem;
    color: var(--global-text-color);
    font-size: 0.88rem;
    line-height: 1.2;
  }

  html[data-theme="dark"] .qumla-intro-card {
    background: linear-gradient(135deg, rgba(42, 157, 159, 0.16), rgba(235, 222, 194, 0.07));
    box-shadow: 0 18px 45px rgba(0, 0, 0, 0.25);
  }

  .qumla-contact {
    margin-top: 2.5rem;
    padding-top: 1.75rem;
    border-top: 1px solid var(--global-divider-color);
  }

  .qumla-contact address {
    font-style: normal;
  }

  .qumla-contact dl {
    display: grid;
    grid-template-columns: auto minmax(0, 1fr);
    gap: 0.65rem 1.5rem;
    margin: 1rem 0 0;
  }

  .qumla-contact dt {
    font-weight: 600;
  }

  .qumla-contact dd {
    margin: 0;
    overflow-wrap: anywhere;
  }

  .qumla-contact .qumla-office-ko {
    display: block;
    margin-top: 0.2rem;
    font-size: 0.9rem;
  }

  @media (max-width: 1080px) {
    .qumi-peek {
      display: none;
    }
  }

  @media (max-width: 575.98px) {
    .qumla-home-intro {
      margin-bottom: 1.8rem;
    }

    .qumla-intro-card {
      padding: 1.25rem;
    }

    .qumi-peek {
      display: block;
      position: static;
      width: min(180px, 48vw);
      margin: 1rem auto 0;
      transform: none;
    }
  }
</style>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "ResearchOrganization",
  "name": "QuMLa",
  "alternateName": "Quantum Machine Learning and Algorithms group",
  "url": "{{ site.url }}{{ site.baseurl }}/",
  "logo": "{{ site.url }}{{ site.baseurl }}/assets/img/qumla-full.png",
  "description": "{{ page.description }}",
  "parentOrganization": {
    "@type": "CollegeOrUniversity",
    "name": "Sejong University",
    "url": "https://www.sejong.ac.kr/"
  },
  "department": {
    "@type": "Organization",
    "name": "Department of Quantum Information Science and Engineering",
    "url": "https://dept.sejong.ac.kr/qisedpt/index.do"
  },
  "knowsAbout": [
    "Quantum machine learning",
    "Quantum algorithms",
    "Quantum information theory",
    "Quantum computing"
  ]
}
</script>

<div class="qumla-home-logo">
  <img class="qumla-logo-light" src="{{ '/assets/img/qumla-full.png' | relative_url }}" alt="QuMLa full logo">
  <img class="qumla-logo-dark" src="{{ '/assets/img/qumla-full-dark.png' | relative_url }}" alt="QuMLa full logo">
</div>

<div class="qumla-home-intro">
  <section class="qumla-intro-card" aria-labelledby="qumla-intro-title">
    <h2 class="qumla-intro-title" id="qumla-intro-title">Quantum Machine Learning and Algorithms group</h2>
    <p class="qumla-intro-affiliation"><a href="https://dept.sejong.ac.kr/qisedpt/index.do">Department of Quantum Information Science and Engineering</a>, Sejong University.</p>
    <p>How will quantum computing benefit humanity? Our primary research area is <strong>Quantum machine learning and Quantum algorithms</strong>. We explore how quantum computers can enhance machine learning and what unique advantages quantum computers hold compared to classical counterparts.</p>
    <p>Would it be capable of <em>better</em> thought if the <em>brain</em> of artificial intelligence were quantum?</p>
    <p>Not only quantum machine learning and algorithms, we study and raise questions regarding the broader field of <strong>Quantum Information Theory</strong>.</p>
    <div class="qumla-focus-tags" aria-label="Research focus areas">
      <span class="qumla-focus-label">Research Topics :</span>
      <span class="qumla-topic">Quantum Machine Learning</span>
      <span class="qumla-topic">Quantum Algorithms</span>
      <span class="qumla-topic">Quantum Information Theory</span>
    </div>
  </section>
  <img class="qumi-peek" src="{{ '/assets/img/qumi-peek.png' | relative_url }}" alt="" aria-hidden="true">
</div>
