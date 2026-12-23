---
layout: page
title: "Software/Packages"
permalink: /Software/
---

<style>
  /* Page wrapper */
  .software-page{max-width:980px;margin:0 auto;padding:0.5rem 0;}

  /* Top tagline */
  .software-tagline{margin:0 0 0.45rem 0;font-size:0.85rem;line-height:1.5}

  /* Quick nav */
  .software-nav{display:flex;flex-wrap:wrap;gap:.5rem;margin:.25rem 0 1.25rem 0}
  .software-nav a{
    display:inline-block;
    padding:.35rem .6rem;
    border:1px solid rgba(0,0,0,.15);
    border-radius:999px;
    text-decoration:none;
    font-size:.75rem;
    color: rgba(255,95,5,.92);          /* text color */
    background: rgba(128,128,128,.08);     /* optional */
    border-color: rgba(128,128,128,.4);   /* optional */
  }
.software-nav a:hover{
  color: inherit;
  border-color: rgba(128,128,128,.75);
  border:1.5px;
}
.software-nav a:visited{ color: rgba(255,95,5,.92); } /* avoid purple */
  /* Section titles */
  .software-section{margin:1.25rem 0}
  .software-section h1,
  .software-section h2,
  .software-section h3{margin:.3rem 0 .6rem 0}

  /* Divider */
  .software-divider{margin:1.25rem 0;border:none;border-top:1px solid rgba(0,0,0,.15)}

  /* Lists -> cards */
  .software-list{list-style:none;padding:0;margin:0;display:grid;gap:.45rem}
  .software-card{
    border:0.8px solid rgba(0,0,0,.15);
    border-radius:11px;
    padding:.85rem .9rem;
    background:rgba(0,0,0,.01);
    font-size:.8rem;
  }
  .software-title{margin:0;font-size:.9rem;font-weight:500;line-height:1.35}
  .software-title span{font-weight:400}
  .software-meta{margin:.25rem 0 0 0;opacity:.85;line-height:1.35}
  .software-links{margin:.55rem 0 0 0;display:flex;flex-wrap:wrap;gap:.45rem;align-items:center}
  .pill{
    display:inline-flex;
    align-items:center;
    padding:.28rem .6rem;
    border:1px solid rgba(128,128,128,.4);
    border-radius:999px;
    text-decoration:none;
    font-size:.9rem;
    background:rgba(128,128,128,.08);
  }
  .pill:hover{border-color:rgba(128,128,128,.75)}

  /* info button (details/summary); its text follows the buttons, so opening it does not move them */
  details.software-details > summary{
    list-style:none;
    cursor:pointer;
    color: rgba(255,95,5,.92);
    user-select:none;
  }
  details.software-details > summary::-webkit-details-marker{display:none}
  .software-info{
    display:none;
    flex:0 0 100%;
    box-sizing:border-box;
    font-size: 0.85rem;
    line-height: 1.3;
    padding:.65rem .5rem;
    border-left:3px solid rgba(128,128,128,.4);
    background:rgba(128,128,128,.08);
    border-radius:10px;
  }
  .software-details[open] ~ .software-info{display:block}

  /* icons */
  .icon-link + .icon-link{display:inline-flex;align-items:center;gap:.4rem;margin-left:1.1rem;}
  .icon{width:1em;height:1em;vertical-align:-.12em}

  /* Small screens */
  @media (max-width:600px){
    .software-card{padding:.8rem}
  }
</style>

<div class="software-page">

<a class="icon-link" href="https://github.com/mehrdadmhmdi" target="_blank" rel="noopener">
  <svg class="icon" aria-hidden="true">
    <use href="{{ '/assets/fontawesome/icons.svg#github' | relative_url }}"></use>
  </svg>
  GitHub
</a>

<section id="software-packages" class="software-section">
  <ul class="software-list">
    <li class="software-card">
      <p class="software-title"><b>KE-DRL <span>[python]</span>: Kernel Embedding Distributional Reinforcement Learning</b></p>

      <div class="software-links">
        <details class="software-details">
          <summary class="pill">Info</summary>
        </details>
        <a class="pill" href="https://github.com/mehrdadmhmdi/ke-drl" target="_blank" rel="noopener noreferrer">KE-DRL Repository</a>
        <div class="software-info">Works on Linux/macOS/Windows (requires GPU, Python ≥3.10, git, and pip).</div>
      </div>
    </li>
    <li class="software-card">
      <p class="software-title"><b>DReg <span>[R]</span>: Distributional Registration for Dynamic Risk Prediction</b></p>

      <div class="software-links">
        <details class="software-details">
          <summary class="pill">Info</summary>
        </details>
        <a class="pill" href="https://github.com/mehrdadmhmdi/DReg" target="_blank" rel="noopener noreferrer">DReg Repository</a>
        <div class="software-info">R package (requires R ≥3.5.0).</div>
      </div>
    </li>
  </ul>
</section>

