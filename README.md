<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f5f5f7">
<meta name="description" content="Ayush Dubey — Photographer, Videographer and Visual Storyteller based in Bhopal, India.">
<title>Ayush Dubey | Visual Storyteller</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root{
 --bg:#f5f5f7;
 --white:#fff;
 --text:#1d1d1f;
 --muted:#77777e;
 --blue:#0071e3;
 --line:rgba(0,0,0,.09);
 --radius:28px;
 --max:1160px;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:85px}
body{
 background:var(--bg);color:var(--text);
 font-family:"DM Sans",sans-serif;
 -webkit-font-smoothing:antialiased;
 overflow-x:hidden;
}
body.lock{overflow:hidden}
a{text-decoration:none;color:inherit}
img{display:block;width:100%}
.container{width:min(var(--max),calc(100% - 48px));margin:auto}
section{padding:110px 0}
.blue{color:var(--blue)}
.eyebrow{
 color:var(--muted);font-size:12px;font-weight:700;
 letter-spacing:2px;text-transform:uppercase;
 display:flex;align-items:center;gap:9px
}
.eyebrow:before{
 content:"";width:7px;height:7px;
 border-radius:50%;background:var(--blue)
}
.heading{
 font-family:Manrope,sans-serif;
 font-size:clamp(42px,7vw,82px);
 line-height:.99;letter-spacing:-.075em;
 margin-top:20px;font-weight:800
}
.description{
 max-width:600px;color:var(--muted);
 line-height:1.85;margin-top:22px;font-size:16px
}
.btn{
 display:inline-flex;align-items:center;justify-content:center;
 gap:8px;padding:14px 23px;border-radius:50px;
 background:var(--blue);color:white;
 font-size:14px;font-weight:600;
 transition:.3s
}
.btn:hover{transform:translateY(-3px);background:#0062c4}
.btn.light{background:#e9e9ed;color:var(--text)}
.btn.light:hover{background:#dedee3}

/* Navigation */
.nav{
 height:70px;position:fixed;inset:0 0 auto;z-index:1000;
 background:rgba(245,245,247,.83);
 backdrop-filter:blur(22px);
 border-bottom:1px solid var(--line)
}
.nav-inner{
 height:100%;display:flex;align-items:center;
 justify-content:space-between
}
.brand{font-family:Manrope;font-weight:800;font-size:18px;letter-spacing:-1px}
.brand span{color:var(--blue)}
.nav-links{display:flex;gap:30px;align-items:center}
.nav-links a{font-size:13px;color:#555;transition:.2s}
.nav-links a:hover,.nav-links a.active{color:var(--blue)}
.menu-btn{
 display:none;border:0;background:#e9e9ed;
 width:42px;height:42px;border-radius:50%;
 font-size:20px;cursor:pointer
}

/* Hero */
.hero{padding-top:160px;min-height:790px;display:flex;align-items:center}
.hero-grid{
 display:grid;grid-template-columns:1.05fr .95fr;
 align-items:center;gap:55px
}
.availability{
 display:flex;align-items:center;gap:10px;
 color:var(--muted);font-size:13px;margin-bottom:28px
}
.dot{
 width:8px;height:8px;border-radius:50%;
 background:#30b56b;box-shadow:0 0 0 5px #30b56b20
}
.hero h1{
 font-family:Manrope;font-size:clamp(60px,8vw,110px);
 letter-spacing:-.09em;line-height:.87;font-weight:800
}
.hero h1 span{display:block;color:#898990}
.hero-text{
 max-width:490px;margin-top:30px;
 color:var(--muted);font-size:17px;line-height:1.8
}
.hero-buttons{display:flex;gap:12px;flex-wrap:wrap;margin-top:30px}
.hero-stats{display:flex;gap:35px;margin-top:55px;flex-wrap:wrap}
.stat strong{display:block;font:800 22px Manrope;letter-spacing:-1px}
.stat small{font-size:12px;color:var(--muted)}
.hero-image{
 height:550px;position:relative;
 border-radius:35px;overflow:hidden;
 background:#ddd;box-shadow:0 25px 70px #00000012
}
.hero-image img{height:100%;object-fit:cover;object-position:center 25%}
.photo-label{
 position:absolute;bottom:20px;left:20px;
 background:#ffffffdf;backdrop-filter:blur(15px);
 padding:15px 20px;border-radius:17px
}
.photo-label strong{font-size:14px;display:block}
.photo-label small{color:var(--muted);font-size:11px}

/* About */
.about-grid{
 display:grid;grid-template-columns:.8fr 1.2fr;
 gap:75px;align-items:center;margin-top:55px
}
.about-photo{height:510px;border-radius:var(--radius);overflow:hidden;background:#ddd}
.about-photo img{height:100%;object-fit:cover;object-position:center 25%}
.about-copy h3{
 font:700 clamp(28px,4vw,43px)/1.15 Manrope;
 letter-spacing:-2px;margin-bottom:23px
}
.about-copy p{
 color:var(--muted);line-height:1.9;
 font-size:15px;margin-bottom:15px
}
.tags{display:flex;gap:9px;flex-wrap:wrap;margin-top:25px}
.tag{
 padding:9px 14px;border:1px solid var(--line);
 border-radius:50px;font-size:12px;color:#555
}

/* Skills */
.skills{background:white}
.skill-grid{
 display:grid;grid-template-columns:repeat(3,1fr);
 gap:17px;margin-top:55px
}
.skill{
 background:var(--bg);padding:30px;
 border-radius:24px;min-height:220px;
 transition:.3s
}
.skill:hover{transform:translateY(-6px);box-shadow:0 15px 40px #0000000c}
.skill-icon{
 width:46px;height:46px;border-radius:15px;
 display:grid;place-items:center;
 background:white;color:var(--blue);font-size:22px
}
.skill h3{font:700 19px Manrope;margin:25px 0 10px;letter-spacing:-.7px}
.skill p{font-size:14px;color:var(--muted);line-height:1.7}

/* Work */
.work-grid{
 display:grid;grid-template-columns:repeat(2,1fr);
 gap:22px;margin-top:55px
}
.work-card{
 border-radius:26px;overflow:hidden;background:white;
 transition:.3s
}
.work-card:hover{transform:translateY(-6px);box-shadow:0 20px 55px #00000010}
.work-img{height:350px;overflow:hidden;background:#ddd}
.work-img img{height:100%;object-fit:cover;transition:.7s}
.work-card:hover img{transform:scale(1.05)}
.work-info{padding:24px;display:flex;justify-content:space-between;align-items:center}
.work-info small{font-size:11px;color:var(--muted);letter-spacing:1px;text-transform:uppercase}
.work-info h3{font:700 23px Manrope;margin-top:7px;letter-spacing:-1px}
.arrow{
 width:42px;height:42px;border-radius:50%;
 display:grid;place-items:center;background:var(--bg);
 color:var(--blue);font-size:20px
}

/* Journey */
.journey{background:#1d1d1f;color:white}
.journey .eyebrow,.journey .description{color:#a1a1a6}
.journey .heading{color:white}
.journey-list{margin-top:55px;border-top:1px solid #ffffff25}
.journey-item{
 display:grid;grid-template-columns:160px 1fr auto;
 gap:25px;align-items:center;padding:30px 0;
 border-bottom:1px solid #ffffff25
}
.journey-date{color:#a1a1a6;font-size:12px;text-transform:uppercase;letter-spacing:1px}
.journey-item h3{font:700 25px Manrope;letter-spacing:-1px}
.journey-item p{color:#a1a1a6;font-size:14px;line-height:1.7;margin-top:8px}
.journey-arrow{font-size:22px;color:#888}

/* Gallery */
.gallery-grid{
 display:grid;grid-template-columns:1.1fr .9fr .9fr;
 grid-auto-rows:240px;gap:14px;margin-top:55px
}
.gallery-item{
 position:relative;border-radius:21px;overflow:hidden;
 cursor:zoom-in;background:#ddd
}
.gallery-item:first-child{grid-row:span 2}
.gallery-item img{
 width:100%;height:100%;object-fit:cover;
 transition:transform .6s
}
.gallery-item:hover img{transform:scale(1.06)}
.gallery-caption{
 position:absolute;inset:auto 0 0;padding:40px 17px 17px;
 color:white;font-size:14px;font-weight:700;
 background:linear-gradient(transparent,#0009);
 opacity:0;transition:.3s
}
.gallery-caption small{display:block;font-size:10px;font-weight:400;margin-top:5px;letter-spacing:1px}
.gallery-item:hover .gallery-caption{opacity:1}

/* Contact */
.contact-card{
 padding:clamp(35px,7vw,85px);
 border-radius:35px;background:#e7e8ed;
 position:relative;overflow:hidden
}
.contact-card:after{
 content:"";position:absolute;width:400px;height:400px;
 right:-120px;top:-180px;border-radius:50%;
 background:radial-gradient(circle,#0071e32c,transparent 70%)
}
.contact-card h2{
 font:800 clamp(45px,8vw,95px)/.95 Manrope;
 letter-spacing:-.085em;margin:22px 0
}
.contact-card p{max-width:520px;color:var(--muted);line-height:1.8}
.contact-actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:30px}
.contact-details{display:flex;flex-wrap:wrap;gap:24px;margin-top:30px}
.contact-details a{font-size:13px;color:#555;word-break:break-word}
.contact-details a:hover{color:var(--blue)}
.socials{display:flex;gap:20px;margin-top:24px;flex-wrap:wrap}
.socials a{font-size:13px;color:var(--blue);font-weight:600}

/* Footer */
footer{padding:28px 0;border-top:1px solid var(--line)}
.footer{
 display:flex;justify-content:space-between;
 align-items:center;gap:15px;color:var(--muted);font-size:12px
}
.footer a{color:var(--blue)}

/* Lightbox */
.lightbox{
 position:fixed;inset:0;z-index:2000;
 background:#000e;display:none;
 align-items:center;justify-content:center;padding:25px
}
.lightbox.open{display:flex}
.lightbox img{
 max-width:95%;max-height:85vh;width:auto;
 object-fit:contain;border-radius:10px
}
.close{
 position:absolute;right:25px;top:20px;
 width:45px;height:45px;border:0;border-radius:50%;
 background:#ffffff25;color:white;font-size:25px;cursor:pointer
}

/* Animation */
.reveal{opacity:0;transform:translateY(25px);transition:.8s ease}
.reveal.visible{opacity:1;transform:none}

@media(max-width:900px){
 .hero-grid{grid-template-columns:1fr;gap:40px}
 .hero{min-height:auto}
 .hero-image{height:580px}
 .about-grid{grid-template-columns:1fr 1fr;gap:35px}
 .skill-grid{grid-template-columns:repeat(2,1fr)}
 .gallery-grid{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:650px){
 .container{width:calc(100% - 34px)}
 section{padding:75px 0}
 .nav{height:64px}
 .menu-btn{display:block}
 .nav-links{
  position:fixed;top:64px;right:0;bottom:0;
  width:min(330px,85vw);padding:30px;
  background:#f5f5f7;
  display:flex;flex-direction:column;align-items:stretch;
  gap:0;transform:translateX(110%);transition:.3s
 }
 .nav-links.open{transform:translateX(0)}
 .nav-links a{padding:18px 0;border-bottom:1px solid var(--line)}
 .hero{padding-top:125px}
 .hero h1{font-size:clamp(58px,16vw,85px)}
 .hero-image{height:440px;border-radius:25px}
 .hero-text{font-size:15px}
 .hero-stats{gap:22px;margin-top:38px}
 .about-grid{grid-template-columns:1fr;gap:28px}
 .about-photo{height:440px}
 .skill-grid,.work-grid{grid-template-columns:1fr}
 .work-img{height:270px}
 .journey-item{grid-template-columns:1fr auto;gap:12px}
 .journey-date{grid-column:1/-1}
 .journey-item h3{font-size:21px}
 .gallery-grid{grid-template-columns:1fr 1fr;grid-auto-rows:165px;gap:9px}
 .contact-card{border-radius:25px}
 .footer{flex-direction:column;align-items:flex-start}
 .gallery-caption{opacity:1}
}
@media(prefers-reduced-motion:reduce){
 *,*:before,*:after{scroll-behavior:auto!important;transition:none!important}
 .reveal{opacity:1;transform:none}
}
</style>
</head>

<body>

<header class="nav">
 <nav class="container nav-inner">
  <a href="#home" class="brand">AYUSH<span>.</span> DUBEY</a>
  <div class="nav-links" id="navLinks">
   <a href="#about">About</a>
   <a href="#skills">Expertise</a>
   <a href="#work">Work</a>
   <a href="#journey">Journey</a>
   <a href="#journal">Journal</a>
   <a href="#contact">Contact</a>
  </div>
  <button class="menu-btn" id="menuBtn" aria-label="Toggle menu" aria-expanded="false">☰</button>
 </nav>
</header>

<main>

<!-- HERO -->
<section class="hero" id="home">
 <div class="container hero-grid">
  <div class="reveal">
   <div class="availability">
    <span class="dot"></span>
    Bhopal, India · Available across India
   </div>
   <h1>Creating<br><span>what you</span> feel.</h1>
   <p class="hero-text">
    I'm Ayush Dubey — a photographer, videographer and visual storyteller.
    I turn real moments into thoughtful visuals, with a focus on emotion,
    detail and cinematic storytelling.
   </p>
   <div class="hero-buttons">
    <a href="#work" class="btn">Explore my work ↗</a>
    <a href="#contact" class="btn light">Get in touch</a>
   </div>
   <div class="hero-stats">
    <div class="stat"><strong>01–02</strong><small>Years experience</small></div>
    <div class="stat"><strong>All</strong><small>Creative work</small></div>
    <div class="stat"><strong>India</strong><small>Project availability</small></div>
   </div>
  </div>
  <div class="hero-image reveal">
   <img src="images/hero.jpg" alt="Ayush Dubey portrait">
   <div class="photo-label">
    <strong>Frames with feeling.</strong>
    <small>Photography · Film · Stories</small>
   </div>
  </div>
 </div>
</section>

<!-- ABOUT -->
<section id="about">
 <div class="container">
  <div class="eyebrow reveal">01 / About</div>
  <h2 class="heading reveal">A little about<br>the <span class="blue">person behind</span><br>the frame.</h2>
  <div class="about-grid">
   <div class="about-photo reveal">
    <img src="images/about.jpg" alt="Ayush Dubey at a developer community event" loading="lazy">
   </div>
   <div class="about-copy reveal">
    <h3>Curious by nature.<br>Creative by choice.</h3>
    <p>
     I'm Ayush Dubey, a B.Tech Electronics & Communication student
     and visual creative with 1–2 years of experience across
     photography, videography and editing.
    </p>
    <p>
     I work with both smartphone and DSLR/mirrorless cameras,
     documenting people, places, events and experiences.
     I also edit in DaVinci Resolve at an intermediate level.
    </p>
    <p>
     Based in Bhopal and available for creative projects across India,
     my approach is simple: keep it intentional, keep it honest,
     and make every frame mean something.
    </p>
    <div class="tags">
     <span class="tag">Photographer</span>
     <span class="tag">Videographer</span>
     <span class="tag">DaVinci Resolve</span>
     <span class="tag">Smartphone + DSLR</span>
     <span class="tag">Visual Storyteller</span>
    </div>
   </div>
  </div>
 </div>
</section>

<!-- EXPERTISE -->
<section class="skills" id="skills">
 <div class="container">
  <div class="eyebrow reveal">02 / Expertise</div>
  <h2 class="heading reveal">The craft behind<br>the <span class="blue">visuals.</span></h2>
  <p class="description reveal">
   A mix of creative instinct, technical curiosity and attention
   to detail — from the first frame to the final edit.
  </p>
  <div class="skill-grid">
   <article class="skill reveal">
    <div class="skill-icon">📷</div>
    <h3>Photography</h3>
    <p>Portraits, events, travel and candid moments captured with intention.</p>
   </article>
   <article class="skill reveal">
    <div class="skill-icon">🎥</div>
    <h3>Videography</h3>
    <p>Visual coverage and cinematic sequences that bring moments to life.</p>
   </article>
   <article class="skill reveal">
    <div class="skill-icon">✂️</div>
    <h3>Video Editing</h3>
    <p>Story-led editing, pacing, transitions and visual rhythm using DaVinci Resolve.</p>
   </article>
   <article class="skill reveal">
    <div class="skill-icon">✦</div>
    <h3>Storytelling</h3>
    <p>Finding the narrative in people, places, communities and experiences.</p>
   </article>
   <article class="skill reveal">
    <div class="skill-icon">◉</div>
    <h3>Event Coverage</h3>
    <p>Documenting the energy, people and details that define an event.</p>
   </article>
   <article class="skill reveal">
    <div class="skill-icon">✧</div>
    <h3>Creative Direction</h3>
    <p>Planning visual ideas and shaping a consistent look for every story.</p>
   </article>
  </div>
 </div>
</section>

<!-- SELECTED WORK -->
<section id="work">
 <div class="container">
  <div class="eyebrow reveal">03 / Selected work</div>
  <h2 class="heading reveal">A few things<br>I've <span class="blue">created.</span></h2>
  <p class="description reveal">
   A selection of visual work across photography, heritage details,
   travel frames and event storytelling.
  </p>
  <div class="work-grid">
   <article class="work-card reveal">
    <div class="work-img"><img src="images/project1.jpg" alt="Royal architecture photography" loading="lazy"></div>
    <div class="work-info"><div><small>01 / Architecture</small><h3>Royal Perspectives</h3></div><span class="arrow">↗</span></div>
   </article>
   <article class="work-card reveal">
    <div class="work-img"><img src="images/project2.jpg" alt="Heritage architecture photography" loading="lazy"></div>
    <div class="work-info"><div><small>02 / Heritage</small><h3>Details in Time</h3></div><span class="arrow">↗</span></div>
   </article>
   <article class="work-card reveal">
    <div class="work-img"><img src="images/project3.jpg" alt="Architectural details" loading="lazy"></div>
    <div class="work-info"><div><small>03 / Visual Study</small><h3>Patterns & Places</h3></div><span class="arrow">↗</span></div>
   </article>
   <article class="work-card reveal">
    <div class="work-img"><img src="images/project4.jpg" alt="Travel photography" loading="lazy"></div>
    <div class="work-info"><div><small>04 / Travel</small><h3>Chasing the Light</h3></div><span class="arrow">↗</span></div>
   </article>
  </div>
 </div>
</section>

<!-- JOURNEY -->
<section class="journey" id="journey">
 <div class="container">
  <div class="eyebrow reveal">04 / Creative journey</div>
  <h2 class="heading reveal">People, projects<br>& <span style="color:#8ebfff">experiences.</span></h2>
  <p class="description reveal">
   Every collaboration adds a new perspective.
   Here are a few experiences that have shaped my journey.
  </p>
  <div class="journey-list">
   <article class="journey-item reveal">
    <div class="journey-date">2026 · Community</div>
    <div>
     <h3>GDG Bhopal</h3>
     <p>Volunteered as part of the event community, capturing the energy and people behind the event.</p>
    </div>
    <span class="journey-arrow">↗</span>
   </article>
   <article class="journey-item reveal">
    <div class="journey-date">2026 · Community</div>
    <div>
     <h3>WordCamp Bhopal</h3>
     <p>Participated as a volunteer and explored the people, ideas and stories of the WordPress community.</p>
    </div>
    <span class="journey-arrow">↗</span>
   </article>
   <article class="journey-item reveal">
    <div class="journey-date">Ongoing · Education</div>
    <div>
     <h3>Oriental College of Technology</h3>
     <p>B.Tech in Electronics & Communication — learning, experimenting and building beyond the classroom.</p>
    </div>
    <span class="journey-arrow">↗</span>
   </article>
  </div>
 </div>
</section>

<!-- PHOTOGRAPHY GALLERY -->
<section id="journal">
 <div class="container">
  <div class="eyebrow reveal">05 / Visual journal</div>
  <h2 class="heading reveal">Frames from<br><span class="blue">my perspective.</span></h2>
  <p class="description reveal">
   A visual collection of places, heritage and little details worth remembering.
  </p>
  <div class="gallery-grid">
   <a class="gallery-item reveal" href="images/gallery1.jpg">
    <img src="images/gallery1.jpg" alt="Golden Hour — sunset framed by heritage architecture" loading="lazy">
    <span class="gallery-caption">Golden Hour<small>Light · Architecture</small></span>
   </a>
   <a class="gallery-item reveal" href="images/gallery2.jpg">
    <img src="images/gallery2.jpg" alt="Royal architecture archway" loading="lazy">
    <span class="gallery-caption">Royal Architecture<small>Heritage · Perspective</small></span>
   </a>
   <a class="gallery-item reveal" href="images/gallery3.jpg">
    <img src="images/gallery3.jpg" alt="Traditional green heritage doors" loading="lazy">
    <span class="gallery-caption">Heritage Details<small>Texture · Craft</small></span>
   </a>
   <a class="gallery-item reveal" href="images/gallery4.jpg">
    <img src="images/gallery4.jpg" alt="Vintage carved doorway" loading="lazy">
    <span class="gallery-caption">Timeless Textures<small>Detail · Symmetry</small></span>
   </a>
   <a class="gallery-item reveal" href="images/gallery5.jpg">
    <img src="images/gallery5.jpg" alt="White heritage palace dome" loading="lazy">
    <span class="gallery-caption">Architectural Elegance<small>Form · Heritage</small></span>
   </a>
  </div>
 </div>
</section>

<!-- CONTACT -->
<section id="contact">
 <div class="container">
  <div class="contact-card reveal">
   <div class="eyebrow">06 / Contact</div>
   <h2>Have a story<br>to <span class="blue">create?</span></h2>
   <p>
    I'm open to creative collaborations, photography and videography
    projects, event coverage and new opportunities.
    Let's make something meaningful.
   </p>
   <div class="contact-actions">
    <a class="btn" href="mailto:ayushkumardubey849@gmail.com">Email me ↗</a>
    <a class="btn light" href="tel:+917987676941">Call me ↗</a>
   </div>
   <div class="contact-details">
    <a href="mailto:ayushkumardubey849@gmail.com">✉ ayushkumardubey849@gmail.com</a>
    <a href="tel:+917987676941">☎ +91 79876 76941</a>
   </div>
   <div class="socials">
    <a href="https://www.instagram.com/ayushdubey.849/" target="_blank" rel="noopener noreferrer">Instagram ↗</a>
    <!-- Add your LinkedIn URL here when ready -->
   </div>
  </div>
 </div>
</section>

</main>

<footer>
 <div class="container footer">
  <span>© <span id="year"></span> Ayush Dubey. Made with intention.</span>
  <a href="#home">Back to top ↑</a>
 </div>
</footer>

<!-- IMAGE LIGHTBOX -->
<div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-label="Image preview">
 <button class="close" id="closeLightbox" aria-label="Close image">×</button>
 <img src="" alt="Expanded photograph" id="lightboxImage">
</div>

<script>
"use strict";

// Current year
document.getElementById("year").textContent = new Date().getFullYear();

// Mobile navigation
const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

function closeMenu(){
 navLinks.classList.remove("open");
 document.body.classList.remove("lock");
 menuBtn.setAttribute("aria-expanded","false");
}

menuBtn.addEventListener("click",()=>{
 const open = navLinks.classList.toggle("open");
 document.body.classList.toggle("lock",open);
 menuBtn.setAttribute("aria-expanded",String(open));
});

document.querySelectorAll(".nav-links a").forEach(link=>{
 link.addEventListener("click",closeMenu);
});

// Reveal animations
const revealObserver = new IntersectionObserver(entries=>{
 entries.forEach(entry=>{
  if(entry.isIntersecting){
   entry.target.classList.add("visible");
   revealObserver.unobserve(entry.target);
  }
 });
},{threshold:.12});

document.querySelectorAll(".reveal").forEach(element=>{
 revealObserver.observe(element);
});

// Active navigation section
const sections = document.querySelectorAll("main section[id]");
const navItems = document.querySelectorAll(".nav-links a");

const sectionObserver = new IntersectionObserver(entries=>{
 entries.forEach(entry=>{
  if(entry.isIntersecting){
   navItems.forEach(link=>{
    link.classList.toggle(
     "active",
     link.getAttribute("href")==="#"+entry.target.id
    );
   });
  }
 });
},{rootMargin:"-35% 0px -55% 0px"});

sections.forEach(section=>sectionObserver.observe(section));

// Gallery lightbox
const lightbox = document.getElementById("lightbox");
const lightboxImage = document.getElementById("lightboxImage");
const closeLightboxBtn = document.getElementById("closeLightbox");

function closeLightbox(){
 lightbox.classList.remove("open");
 document.body.classList.remove("lock");
 lightboxImage.src="";
}

document.querySelectorAll(".gallery-item").forEach(item=>{
 item.addEventListener("click",event=>{
  event.preventDefault();
  const image=item.querySelector("img");
  lightboxImage.src=item.href;
  lightboxImage.alt=image.alt;
  lightbox.classList.add("open");
  document.body.classList.add("lock");
  closeLightboxBtn.focus();
 });
});

closeLightboxBtn.addEventListener("click",closeLightbox);

lightbox.addEventListener("click",event=>{
 if(event.target===lightbox) closeLightbox();
});

document.addEventListener("keydown",event=>{
 if(event.key==="Escape"){
  closeMenu();
  closeLightbox();
 }
});
</script>

</body>
</html>
