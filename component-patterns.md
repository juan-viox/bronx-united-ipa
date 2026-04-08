# Cinematic Component Patterns Reference

Shared CDN dependencies across all GSAP-powered components:

```html
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
```

---

## 1. Text Mask Reveal

**HTML Structure**
```html
<section class="mask-section">
  <div class="mask-sticky">
    <div class="mask-video"></div>          <!-- bg video or gradient -->
    <div class="mask-overlay">
      <div class="mask-text">HEADLINE</div> <!-- outlined text layer -->
    </div>
    <div class="mask-reveal">
      <div class="mask-text-filled">HEADLINE</div> <!-- filled text layer -->
    </div>
    <div class="mask-subtext">
      <p>Subtext that fades in after reveal</p>
    </div>
  </div>
</section>
```

**Key CSS**
```css
.mask-section { position: relative; min-height: 300vh; }
.mask-sticky {
  position: sticky; top: 0; min-height: 100dvh;
  display: flex; align-items: center; justify-content: center; overflow: hidden;
}
.mask-video { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; opacity: 0.7; }
.mask-overlay { position: absolute; inset: 0; background: var(--bg); display: flex; align-items: center; justify-content: center; }
.mask-text {
  font-size: clamp(60px, 15vw, 220px); font-weight: 800; text-transform: uppercase;
  letter-spacing: -0.04em; line-height: 0.9;
  color: transparent; -webkit-text-stroke: 2px rgba(240,237,232,0.15);
}
.mask-reveal {
  position: absolute; inset: 0; z-index: 3;
  display: flex; align-items: center; justify-content: center;
  clip-path: inset(100% 0 0 0); /* starts fully clipped */
}
.mask-text-filled {
  font-size: clamp(60px, 15vw, 220px); font-weight: 800; text-transform: uppercase;
  -webkit-background-clip: text; background-clip: text; color: transparent;
  background-image: linear-gradient(135deg, #c8a97e, #e8d5b5, #a07850);
  background-size: cover;
}
.mask-subtext { position: absolute; bottom: 15%; left: 50%; transform: translateX(-50%); opacity: 0; z-index: 4; }
```

**JS (GSAP ScrollTrigger)**
```js
gsap.registerPlugin(ScrollTrigger);

gsap.to('.mask-reveal', {
  clipPath: 'inset(0% 0 0 0)',
  ease: 'none',
  scrollTrigger: { trigger: '.mask-section', start: 'top top', end: '60% bottom', scrub: 0.3 }
});

gsap.to('.mask-subtext', {
  opacity: 1, y: 0,
  scrollTrigger: { trigger: '.mask-section', start: '55% top', end: '70% top', scrub: true }
});
```

---

## 2. Kinetic Marquee

**HTML Structure**
```html
<div class="marquee-row marquee-giant" data-speed="1" data-direction="left">
  <div class="marquee-content">
    <span class="marquee-item">WORD<span class="dot"></span></span>
    <!-- repeat items -->
  </div>
</div>
```

**Marquee Style Variants**
| Class | Style |
|---|---|
| `.marquee-giant` | Large filled text, 120px, weight 800 |
| `.marquee-outline` | Same size, `color: transparent; -webkit-text-stroke: 2px` |
| `.marquee-tags` | Pill buttons: `border-radius: 100px; background: var(--text); color: var(--bg)` |
| `.marquee-tags-outline` | Pill outlines: `border: 1px solid var(--border)` |
| `.marquee-dark` | Dark band wrapper: `background: var(--text)` with light text |

**Key CSS**
```css
.marquee-row { display: flex; white-space: nowrap; will-change: transform; padding: 12px 0; }
.marquee-item { display: inline-flex; align-items: center; padding: 0 32px; flex-shrink: 0; }
.dot { width: 16px; height: 16px; border-radius: 50%; background: var(--muted); margin: 0 32px; opacity: 0.3; }
```

**JS (requestAnimationFrame + ScrollTrigger velocity)**
```js
gsap.registerPlugin(ScrollTrigger);

// Clone content for seamless loop
document.querySelectorAll('.marquee-row').forEach(function(row) {
  var content = row.querySelector('.marquee-content');
  row.appendChild(content.cloneNode(true));
});

var scrollVelocity = 0;
ScrollTrigger.create({
  onUpdate: function(self) { scrollVelocity = Math.abs(self.getVelocity()); }
});

rows.forEach(function(row) {
  var content = row.querySelector('.marquee-content');
  var direction = row.dataset.direction === 'right' ? 1 : -1;
  var speedMult = parseFloat(row.dataset.speed) || 1;
  var contentWidth = content.offsetWidth;
  var x = direction === -1 ? 0 : -contentWidth;

  function animate() {
    var speed = (80 + scrollVelocity * 0.15) * speedMult;
    x += direction * -1 * speed / 60;
    if (direction === -1 && x <= -contentWidth) x += contentWidth;
    if (direction === 1 && x >= 0) x -= contentWidth;
    row.style.transform = 'translateX(' + x + 'px)';
    requestAnimationFrame(animate);
  }
  animate();
});
```

---

## 3. Accordion Image Slider

**HTML Structure (Horizontal)**
```html
<div class="accordion">
  <div class="accordion-panel active">
    <div class="panel-bg" style="background: url('IMG') center/cover;"></div>
    <div class="panel-overlay"></div>
    <div class="panel-title">Label</div>
    <div class="panel-content">
      <div class="panel-num">01</div>
      <div class="panel-h3">Title</div>
      <div class="panel-desc">Description text.</div>
    </div>
  </div>
  <!-- more panels -->
</div>
```

**Key CSS**
```css
.accordion { display: flex; gap: 8px; height: 70vh; min-height: 400px; max-height: 600px; }
.accordion-panel {
  flex: 1; border-radius: 16px; overflow: hidden; position: relative; cursor: pointer;
  transition: flex 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}
.accordion-panel:hover, .accordion-panel.active { flex: 5; }
.panel-bg { position: absolute; inset: 0; transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1); }
.accordion-panel:hover .panel-bg { transform: scale(1.05); }
.panel-overlay {
  position: absolute; inset: 0;
  background: linear-gradient(to top, rgba(10,10,11,0.85) 0%, transparent 60%);
}
.panel-content { position: absolute; bottom: 0; left: 0; right: 0; padding: 28px 24px; z-index: 2; }
/* Content items fade up on hover */
.panel-num, .panel-h3, .panel-desc { opacity: 0; transform: translateY(10px); transition: all 0.4s cubic-bezier(0.16,1,0.3,1); }
.accordion-panel:hover .panel-num,
.accordion-panel:hover .panel-h3,
.accordion-panel:hover .panel-desc { opacity: 1; transform: translateY(0); }
/* Collapsed vertical label */
.panel-title { writing-mode: vertical-rl; position: absolute; bottom: 28px; left: 16px; }
.accordion-panel:hover .panel-title { opacity: 0; }
```

**JS (click to lock on mobile)**
```js
document.querySelectorAll('.accordion-panel').forEach(function(panel) {
  panel.addEventListener('click', function() {
    var siblings = panel.parentElement.children;
    for (var i = 0; i < siblings.length; i++) siblings[i].classList.remove('active');
    panel.classList.add('active');
  });
});
```

**Mobile breakpoint:** At 768px, switch to `flex-direction: column` with fixed heights.

---

## 4. Odometer Counter

**CDN Extra:** `JetBrains Mono` font for the digits.

```html
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
```

**HTML Structure**
```html
<div class="stats-grid">
  <div class="stat-item">
    <div class="odometer" data-value="2847" data-suffix="%"></div>
    <div class="stat-label">Projects delivered</div>
  </div>
</div>
```

**Key CSS**
```css
.stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 32px; text-align: center; }
.stat-item { padding: 40px 20px; background: #111114; border: 1px solid var(--border); border-radius: 20px; }
.odometer {
  font-family: 'JetBrains Mono', monospace; font-size: clamp(36px, 6vw, 64px);
  font-weight: 700; color: var(--accent); overflow: hidden;
  height: 1.15em; display: flex; justify-content: center;
}
.odo-digit { display: inline-block; overflow: hidden; height: 1.15em; position: relative; }
.odo-strip {
  display: flex; flex-direction: column;
  transition: transform 1.5s cubic-bezier(0.16, 1, 0.3, 1);
}
.odo-strip span { display: block; height: 1.15em; line-height: 1.15; }
.stat-suffix { font-family: 'JetBrains Mono', monospace; font-size: clamp(24px, 4vw, 40px); font-weight: 700; }
.stat-label { font-size: 14px; color: var(--muted); margin-top: 8px; }
```

**JS (ScrollTrigger once-trigger)**
```js
gsap.registerPlugin(ScrollTrigger);

document.querySelectorAll('.odometer').forEach(function(odo) {
  var val = odo.dataset.value;
  var suffix = odo.dataset.suffix || '';
  var digits = val.split('');
  odo.innerHTML = '';

  // Build digit strips (0-9 column per digit)
  digits.forEach(function(d) {
    var digit = document.createElement('div'); digit.className = 'odo-digit';
    var strip = document.createElement('div'); strip.className = 'odo-strip';
    for (var i = 0; i <= 9; i++) {
      var s = document.createElement('span'); s.textContent = i; strip.appendChild(s);
    }
    digit.appendChild(strip); odo.appendChild(digit);
  });

  if (suffix) {
    var s = document.createElement('span'); s.className = 'stat-suffix';
    s.textContent = suffix; odo.appendChild(s);
  }

  // Trigger roll on scroll into view
  ScrollTrigger.create({
    trigger: odo, start: 'top 85%', once: true,
    onEnter: function() {
      odo.querySelectorAll('.odo-strip').forEach(function(strip, i) {
        var target = parseInt(digits[i]);
        var h = strip.children[0].offsetHeight;
        strip.style.transform = 'translateY(-' + (target * h) + 'px)';
        strip.style.transitionDelay = (i * 0.12) + 's';
      });
    }
  });
});
```

---

## 5. Flip Cards

**Dependencies:** None beyond Outfit font. Pure CSS, no GSAP needed.

**HTML Structure**
```html
<div class="flip-grid">
  <div class="flip-card" onclick="this.classList.toggle('flipped')">
    <div class="flip-inner">
      <div class="flip-front">
        <div class="icon">&#9650;</div>
        <h3>Title</h3>
        <p>Subtitle</p>
      </div>
      <div class="flip-back">
        <h3>Title</h3>
        <p>Detail text</p>
        <div class="back-link">Learn more</div>
      </div>
    </div>
  </div>
</div>
```

**Key CSS**
```css
.flip-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 20px; }
.flip-card { perspective: 800px; height: 320px; cursor: pointer; }
.flip-inner {
  position: relative; width: 100%; height: 100%;
  transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
  transform-style: preserve-3d;
}
.flip-card:hover .flip-inner,
.flip-card.flipped .flip-inner { transform: rotateY(180deg); }
.flip-front, .flip-back {
  position: absolute; inset: 0; backface-visibility: hidden;
  border-radius: 20px; display: flex; flex-direction: column;
  justify-content: flex-end; padding: 32px;
}
.flip-front { background: var(--surface); border: 1px solid var(--border); box-shadow: 0 8px 30px rgba(0,0,0,0.04); }
.flip-back { background: var(--accent); color: white; transform: rotateY(180deg); }
.flip-front .icon { font-size: 32px; margin-bottom: auto; padding-top: 8px; }
```

**JS:** Only the inline `onclick="this.classList.toggle('flipped')"` for mobile tap support.

---

## 6. Sticky Cards

**HTML Structure**
```html
<section class="cards-section">
  <div class="stack-card">
    <div class="card-num">Step 01</div>
    <h3>Title</h3>
    <p>Description</p>
  </div>
  <!-- more cards -->
</section>
```

**Key CSS**
```css
.cards-section { max-width: 720px; margin: 0 auto; padding: 0 24px 200px; }
.stack-card {
  position: sticky; top: 100px;
  border-radius: 24px; padding: 48px 40px; margin-bottom: 32px;
  min-height: 320px; display: flex; flex-direction: column; justify-content: flex-end;
  box-shadow: 0 20px 60px rgba(0,0,0,0.06); will-change: transform;
}
/* Stagger the top offset and z-index per card */
.stack-card:nth-child(1) { top: 80px;  z-index: 1; background: #1a1a1f; color: #eae7e2; }
.stack-card:nth-child(2) { top: 100px; z-index: 2; background: #2d4a3e; color: #e8f0ec; }
.stack-card:nth-child(3) { top: 120px; z-index: 3; background: #4a3a2d; color: #f0ece8; }
.stack-card:nth-child(4) { top: 140px; z-index: 4; background: #2d3a4a; color: #e8ecf0; }
.stack-card:nth-child(5) { top: 160px; z-index: 5; background: #fff; color: #1a1a1f; }
.card-num { font-size: 11px; letter-spacing: 0.12em; text-transform: uppercase; opacity: 0.5; margin-bottom: 16px; }
.stack-card h3 { font-size: clamp(24px, 4vw, 36px); font-weight: 600; margin-bottom: 12px; }
.stack-card p { font-size: 16px; opacity: 0.7; line-height: 1.6; max-width: 50ch; }
```

**JS (GSAP -- optional scale-down on covered cards)**
```js
gsap.registerPlugin(ScrollTrigger);

var cards = document.querySelectorAll('.stack-card');
cards.forEach(function(card, i) {
  if (i < cards.length - 1) {
    gsap.to(card, {
      scale: 0.95, opacity: 0.6,
      scrollTrigger: {
        trigger: cards[i + 1],
        start: 'top 80%',
        end: 'top 20%',
        scrub: true
      }
    });
  }
});
```

---

## Quick Reference: Shared Easing

All components use the same spring-like cubic bezier:
```
cubic-bezier(0.16, 1, 0.3, 1)
```

## Shared Utility Class

```css
.fade-up { opacity: 0; transform: translateY(30px); }
```
Animated with GSAP:
```js
gsap.utils.toArray('.fade-up').forEach(function(el) {
  gsap.to(el, { opacity: 1, y: 0, duration: 0.8, ease: 'power2.out',
    scrollTrigger: { trigger: el, start: 'top 85%' }
  });
});
```
