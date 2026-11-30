---
permalink: /
title: "Tingji Tao"
excerpt: "Applied statistics, data science, and reproducible analysis."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>
.page__content .tt-home { width: 100%; }
.tt-home .tt-hero {
  position: relative; isolation: isolate; overflow: hidden;
  padding: clamp(1.45rem, 4vw, 3rem); margin: .9rem 0 2rem;
  border: 1px solid #36506b; border-radius: 1.15rem;
  color: #eef7ff; background: linear-gradient(125deg, #101c34 27%, #123452 100%);
}
.tt-home .tt-hero-copy { position: relative; z-index: 1; max-width: 33rem; }
.tt-home .tt-kicker {
  display: inline-flex; align-items: center; gap: .55rem;
  color: #a4e8ea; font: 650 .74rem/1.4 ui-monospace, monospace;
  letter-spacing: .11em; text-transform: uppercase;
}
.tt-home .tt-kicker::before { content: ""; width: .45rem; height: .45rem; border-radius: 50%; background: #8cf5df; box-shadow: 0 0 .72rem #71f5df; }
.tt-home .tt-statement {
  margin: .65rem 0 .85rem; font-size: clamp(1.7rem, 4.15vw, 3.15rem);
  font-weight: 740; letter-spacing: -.055em; line-height: 1.06; text-wrap: balance;
}
.tt-home .tt-intro { margin: 0; max-width: 29rem; color: #dbeafb; font-size: .95rem; line-height: 1.65; }
.tt-home .tt-orbit {
  position: absolute; inset: auto -9% -12% auto; width: min(78%, 37rem);
  height: auto; opacity: .47; pointer-events: none; z-index: 0;
  transform: translateY(var(--tt-drift, 0px));
}
.tt-home .tt-trace { stroke-dasharray: 34 910; animation: tt-sweep 3.8s ease-out both; }
.tt-home .tt-stars { animation: tt-spark 2.25s ease-in-out 2 alternate both; }
@keyframes tt-sweep { from { stroke-dashoffset: 120; opacity: 0; } 22%, 70% { opacity: .9; } to { stroke-dashoffset: -810; opacity: 0; } }
@keyframes tt-spark { from { opacity: .55; } to { opacity: 1; } }
.tt-home .tt-actions { display: flex; flex-wrap: wrap; gap: .65rem; margin-top: 1.3rem; }
.page__content .tt-home .tt-button {
  padding: .55rem .9rem; border: 1px solid #a3e0e9; border-radius: .55rem;
  color: #e6fbff; text-decoration: none; font-size: .86rem; font-weight: 700;
}
.page__content .tt-home .tt-button-main { color: #102038; background: #baf7ec; border-color: #baf7ec; }
.page__content .tt-home .tt-button:hover { color: #102038; background: #dcfff7; border-color: #dcfff7; }
.tt-home .tt-button:focus-visible, .tt-home .tt-card:focus-visible { outline: .16rem solid #48a6b4; outline-offset: .2rem; }
.tt-home .tt-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: .75rem; margin-block: 1rem 2rem; }
.page__content .tt-home .tt-card {
  display: flex; flex-direction: column; gap: .55rem; min-width: 0;
  padding: 1rem; color: inherit; text-decoration: none; border: 1px solid;
  border-color: rgba(115, 142, 161, .48); border-radius: .78rem;
  background: linear-gradient(145deg, rgba(69, 167, 170, .08), transparent 64%);
  transition: border-color .16s ease, background-color .16s ease;
}
.page__content .tt-home .tt-card:hover { border-color: #479da2; background-color: rgba(69, 167, 170, .07); }
.tt-home .tt-card-top { display: flex; align-items: center; justify-content: space-between; gap: .35rem; font: .77rem/1.2 ui-monospace, monospace; }
.tt-home .tt-index { opacity: .76; }
.tt-home .tt-arrow { transition: transform .16s ease; }
.tt-home .tt-card:hover .tt-arrow, .tt-home .tt-card:focus-visible .tt-arrow { transform: translate(.15rem, -.15rem); }
.tt-home .tt-card strong { font-size: .97rem; line-height: 1.3; }
.tt-home .tt-card small { font-size: .8rem; line-height: 1.5; }
.tt-home .tt-in { animation: tt-arrive .5s cubic-bezier(.2,.65,.3,1) both; }
.tt-home .tt-in:nth-child(2) { animation-delay: .06s; }
.tt-home .tt-in:nth-child(3) { animation-delay: .12s; }
@keyframes tt-arrive { from { opacity: .62; transform: translateY(.65rem); } to { opacity: 1; transform: translateY(0); } }
@media (max-width: 720px) {
  .tt-home .tt-grid { grid-template-columns: 1fr; }
  .tt-home .tt-orbit { width: 96%; opacity: .27; inset: auto -13% -5% auto; transform: none; }
}
@media (prefers-reduced-motion: reduce) {
  .tt-home .tt-orbit, .tt-home .tt-arrow, .tt-home .tt-card { transform: none !important; transition: none !important; }
  .tt-home .tt-trace, .tt-home .tt-stars, .tt-home .tt-in { animation: none !important; }
  .tt-home .tt-trace { opacity: 0; }
}
</style>

<div class="tt-home" id="tt-home">
  <section class="tt-hero" aria-labelledby="tt-statement">
    <svg class="tt-orbit" viewBox="0 0 560 300" aria-hidden="true" focusable="false">
      <defs>
        <pattern id="tt-grid-lines" width="27" height="27" patternUnits="userSpaceOnUse">
          <path d="M27 0H0V27" fill="none" stroke="#88b8d6" stroke-opacity=".23"/>
        </pattern>
        <linearGradient id="tt-fade"><stop stop-color="#6af2e1" stop-opacity=".04"/><stop offset=".55" stop-color="#6af2e1" stop-opacity=".75"/><stop offset="1" stop-color="#96c6ff" stop-opacity=".25"/></linearGradient>
        <radialGradient id="tt-glow"><stop stop-color="#67e8df" stop-opacity=".36"/><stop offset="1" stop-color="#67e8df" stop-opacity="0"/></radialGradient>
      </defs>
      <ellipse cx="375" cy="152" rx="190" ry="137" fill="url(#tt-glow)"/>
      <rect x="120" y="28" width="406" height="244" fill="url(#tt-grid-lines)"/>
      <path d="M16 272 C90 276 168 222 215 230 S310 228 342 173 S423 72 524 40" fill="none" stroke="url(#tt-fade)" stroke-width="1.6"/>
      <path d="M10 259 C104 285 152 254 232 248 S326 248 372 184 S441 120 534 73" fill="none" stroke="#a3c8f2" stroke-opacity=".45" stroke-width="1"/>
      <path class="tt-trace" d="M16 272 C90 276 168 222 215 230 S310 228 342 173 S423 72 524 40" fill="none" stroke="#defef8" stroke-width="3" stroke-linecap="round"/>
      <g class="tt-stars" fill="#c5fef4">
        <circle cx="178" cy="239" r="2"/><circle cx="215" cy="230" r="3"/><circle cx="232" cy="207" r="1.8"/>
        <circle cx="268" cy="222" r="2.3"/><circle cx="292" cy="251" r="1.8"/><circle cx="314" cy="191" r="2"/>
        <circle cx="342" cy="173" r="3.4"/><circle cx="372" cy="184" r="2.6"/><circle cx="389" cy="109" r="2.2"/>
        <circle cx="428" cy="101" r="3"/><circle cx="449" cy="139" r="2"/><circle cx="481" cy="83" r="2.4"/>
        <circle cx="509" cy="51" r="2.7"/><circle cx="530" cy="106" r="1.7"/><circle cx="365" cy="82" r="1.6"/>
        <circle cx="451" cy="57" r="1.6"/><circle cx="225" cy="162" r="1.5"/>
      </g>
    </svg>
    <div class="tt-hero-copy">
      <div class="tt-kicker">Applied statistics · Data science</div>
      <h2 id="tt-statement" class="tt-statement">What can the data actually tell us?</h2>
      <p class="tt-intro">I’m a graduate student in Statistical Practice at Boston University. I studied mathematics and statistics at the University of Toronto. I’m interested in checking that the data, models, and assumptions support a conclusion someone can act on.</p>
      <div class="tt-actions">
        <a class="tt-button tt-button-main" href="{{ '/portfolio/' | relative_url }}">Selected projects <span aria-hidden="true">↗</span></a>
        <a class="tt-button" href="{{ '/cv/' | relative_url }}">View CV</a>
      </div>
    </div>
  </section>
  <p>My recent work includes building reproducible R reports for healthcare analytics, reviewing statistical analyses for research teams, and comparing models with public and simulated data. At BU, I also teach discussion sections in elementary statistics and calculus.</p>
  <h2>Selected work</h2>
  <div class="tt-grid">
    <a class="tt-card" href="{{ '/portfolio/' | relative_url }}#nantucket">
      <span class="tt-card-top" aria-hidden="true"><span class="tt-index">01 / Public data</span><span class="tt-arrow">↗</span></span>
      <strong>Nantucket housing affordability</strong>
      <small>An R Shiny dashboard for housing costs, seasonal housing, and demographics.</small>
    </a>
    <a class="tt-card" href="{{ '/portfolio/' | relative_url }}#nyc">
      <span class="tt-card-top" aria-hidden="true"><span class="tt-index">02 / Modeling</span><span class="tt-arrow">↗</span></span>
      <strong>NYC collision modeling</strong>
      <small>Crash severity models and out-of-sample forecasting of monthly counts.</small>
    </a>
    <a class="tt-card" href="{{ '/portfolio/' | relative_url }}#did">
      <span class="tt-card-top" aria-hidden="true"><span class="tt-index">03 / Simulation</span><span class="tt-arrow">↗</span></span>
      <strong>Marketing effect estimation</strong>
      <small>How selection and nonlinear trends affect difference-in-differences.</small>
    </a>
  </div>
  <h2>Contact</h2>
  <p><a href="mailto:tao021212@hotmail.com">Email</a> · <a href="https://www.linkedin.com/in/tingji-tao-95508a251/">LinkedIn</a> · <a href="https://github.com/Taotingji">GitHub</a></p>
</div>

<script>
(() => {
  const root = document.getElementById('tt-home');
  if (!root || !window.matchMedia) return;
  const reduce = window.matchMedia('(prefers-reduced-motion: reduce)');
  const wide = window.matchMedia('(min-width: 721px)');
  if ('IntersectionObserver' in window && !reduce.matches) {
    const cards = new IntersectionObserver((entries, observer) => {
      for (const entry of entries) {
        if (!entry.isIntersecting) continue;
        if (!reduce.matches) entry.target.classList.add('tt-in');
        observer.unobserve(entry.target);
      }
    }, { threshold: .16 });
    root.querySelectorAll('.tt-card').forEach(card => cards.observe(card));
  }
  const hero = root.querySelector('.tt-hero');
  if (!hero) return;
  let frame = 0;
  let active = false;
  function update() {
    frame = 0;
    if (!active) return;
    const y = Math.min(28, Math.max(0, -hero.getBoundingClientRect().top * .15));
    hero.style.setProperty('--tt-drift', y.toFixed(1) + 'px');
  }
  function tick() {
    if (!frame) frame = window.requestAnimationFrame(update);
  }
  function configure() {
    const next = wide.matches && !reduce.matches;
    if (next === active) return;
    active = next;
    if (active) {
      window.addEventListener('scroll', tick, { passive: true });
      tick();
    } else {
      window.removeEventListener('scroll', tick);
      if (frame) window.cancelAnimationFrame(frame);
      frame = 0;
      hero.style.removeProperty('--tt-drift');
    }
  }
  configure();
  for (const query of [wide, reduce]) {
    if (query.addEventListener) query.addEventListener('change', configure);
    else if (query.addListener) query.addListener(configure);
  }
})();
</script>
