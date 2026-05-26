https://lovable.dev/projects/fad55ce4-976a-4ad6-bb3b-5631e9bd7874[index.html](https://github.com/user-attachments/files/28071467/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>George Okumu — Choreographer & Creative</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;900&family=Playfair+Display:ital,wght@0,700;1,400&display=swap');
  :root{--purple:#6C3FC5;--pl:#9B7FD4;--pd:#3D1F8C;--soft:#F4F0FC;--dark:#0D0D1A;--white:#fff;--gray:#888;}
  *{margin:0;padding:0;box-sizing:border-box;}
  body{font-family:'Inter',sans-serif;background:var(--dark);color:var(--white);overflow-x:hidden;}
  nav{position:fixed;top:0;left:0;right:0;z-index:100;display:flex;justify-content:space-between;align-items:center;padding:16px 40px;background:rgba(13,13,26,0.9);backdrop-filter:blur(12px);border-bottom:1px solid rgba(108,63,197,0.2);}
  .nav-logo{font-size:1.1rem;font-weight:700;letter-spacing:2px;}
  .nav-logo span{color:var(--pl);}
  .nav-links{display:flex;gap:28px;}
  .nav-links a{color:rgba(255,255,255,0.7);text-decoration:none;font-size:0.82rem;letter-spacing:1px;text-transform:uppercase;transition:color 0.2s;}
  .nav-links a:hover{color:var(--pl);}

  /* HERO */
  .hero{min-height:100vh;display:grid;grid-template-columns:1fr 1fr;align-items:center;padding:100px 48px 60px;position:relative;overflow:hidden;}
  .hero::before{content:'';position:absolute;top:-200px;right:-100px;width:600px;height:600px;background:radial-gradient(circle,rgba(108,63,197,0.3) 0%,transparent 70%);pointer-events:none;}
  .hero-tag{display:inline-block;background:rgba(108,63,197,0.2);border:1px solid rgba(108,63,197,0.5);color:var(--pl);font-size:0.72rem;letter-spacing:3px;text-transform:uppercase;padding:6px 16px;border-radius:20px;margin-bottom:24px;}
  .hero-name{font-family:'Playfair Display',serif;font-size:clamp(2.8rem,5.5vw,5rem);line-height:1.05;margin-bottom:20px;}
  .hero-name em{color:var(--pl);font-style:italic;}
  .hero-bio{font-size:1rem;line-height:1.8;color:rgba(255,255,255,0.7);max-width:460px;margin-bottom:32px;}
  .hero-btns{display:flex;gap:14px;flex-wrap:wrap;}
  .btn-primary{background:var(--purple);color:white;padding:13px 28px;border-radius:4px;text-decoration:none;font-weight:600;font-size:0.88rem;transition:background 0.2s;}
  .btn-primary:hover{background:var(--pd);}
  .btn-outline{border:1px solid rgba(255,255,255,0.3);color:white;padding:13px 28px;border-radius:4px;text-decoration:none;font-size:0.88rem;transition:border-color 0.2s;}
  .btn-outline:hover{border-color:var(--pl);}
  .hero-image{display:flex;justify-content:flex-end;position:relative;z-index:2;}
  .hero-photo-wrap{position:relative;width:360px;height:460px;}
  .hero-photo-wrap::before{content:'';position:absolute;top:14px;left:14px;right:-14px;bottom:-14px;border:2px solid var(--purple);border-radius:4px;z-index:0;}
  .hero-photo-wrap img{width:100%;height:100%;object-fit:cover;object-position:top center;border-radius:4px;position:relative;z-index:1;}
  .hero-stats{position:absolute;bottom:-18px;left:-18px;z-index:2;background:var(--purple);padding:18px 22px;border-radius:4px;display:flex;gap:24px;}
  .stat-num{font-size:1.5rem;font-weight:900;display:block;}
  .stat-label{font-size:0.65rem;opacity:0.8;letter-spacing:1px;text-transform:uppercase;}

  /* SECTIONS */
  section{padding:80px 48px;}
  .section-label{font-size:0.72rem;letter-spacing:4px;text-transform:uppercase;color:var(--pl);margin-bottom:10px;}
  .section-title{font-family:'Playfair Display',serif;font-size:clamp(1.8rem,3.5vw,2.8rem);margin-bottom:44px;line-height:1.2;}

  /* ABOUT */
  #about{background:#111120;}
  .about-grid{display:grid;grid-template-columns:1fr 1fr;gap:56px;align-items:start;}
  .about-text p{color:rgba(255,255,255,0.75);line-height:1.9;margin-bottom:18px;font-size:0.97rem;}
  .about-photos{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
  .about-photos img{width:100%;aspect-ratio:1;object-fit:cover;border-radius:4px;filter:grayscale(15%);transition:filter 0.3s;}
  .about-photos img:hover{filter:grayscale(0%);}
  .about-photos img:first-child{grid-column:span 2;aspect-ratio:16/7;object-position:top;}

  /* VIDEOS */
  #performance{background:var(--dark);}
  .video-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:18px;}
  .video-card{background:#111120;border-radius:8px;overflow:hidden;cursor:pointer;border:1px solid rgba(108,63,197,0.15);transition:transform 0.2s,box-shadow 0.2s;}
  .video-card:hover{transform:translateY(-4px);box-shadow:0 14px 36px rgba(108,63,197,0.25);}
  .video-thumb{position:relative;aspect-ratio:9/16;max-height:280px;overflow:hidden;background:#0a0a1a;}
  .video-thumb img{width:100%;height:100%;object-fit:cover;transition:transform 0.3s;}
  .video-card:hover .video-thumb img{transform:scale(1.04);}
  .play-btn{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:52px;height:52px;background:rgba(108,63,197,0.9);border-radius:50%;display:flex;align-items:center;justify-content:center;transition:transform 0.2s,background 0.2s;}
  .video-card:hover .play-btn{background:var(--purple);transform:translate(-50%,-50%) scale(1.1);}
  .video-tag{position:absolute;top:10px;left:10px;background:var(--purple);font-size:0.62rem;letter-spacing:1px;text-transform:uppercase;padding:3px 10px;border-radius:20px;font-weight:600;}
  .video-info{padding:14px 16px;}
  .video-info h3{font-size:0.92rem;font-weight:600;margin-bottom:3px;}
  .video-info p{font-size:0.77rem;color:rgba(255,255,255,0.5);}

  /* MODAL */
  .modal{display:none;position:fixed;inset:0;z-index:999;background:rgba(0,0,0,0.92);align-items:center;justify-content:center;}
  .modal.open{display:flex;}
  .modal-inner{position:relative;width:90vw;max-width:420px;background:#0d0d1a;border-radius:10px;overflow:hidden;}
  .modal-close{position:absolute;top:10px;right:10px;z-index:10;background:rgba(0,0,0,0.5);border:none;color:white;width:30px;height:30px;border-radius:50%;font-size:1rem;cursor:pointer;display:flex;align-items:center;justify-content:center;}
  .modal-inner iframe{width:100%;height:75vw;max-height:560px;display:block;border:none;}

  /* MEDIA */
  #media{background:#111120;}
  .media-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;}
  .media-card{position:relative;aspect-ratio:1;overflow:hidden;border-radius:6px;cursor:pointer;}
  .media-card img{width:100%;height:100%;object-fit:cover;transition:transform 0.3s,filter 0.3s;filter:grayscale(15%);}
  .media-card:hover img{transform:scale(1.06);filter:grayscale(0%);}
  .media-overlay{position:absolute;inset:0;background:linear-gradient(to top,rgba(108,63,197,0.8) 0%,transparent 60%);opacity:0;transition:opacity 0.3s;display:flex;align-items:flex-end;padding:14px;}
  .media-card:hover .media-overlay{opacity:1;}
  .media-overlay span{font-size:0.78rem;font-weight:600;letter-spacing:0.5px;}

  /* CONTACT */
  #contact{background:linear-gradient(135deg,var(--pd) 0%,#1a0a3d 100%);text-align:center;}
  #contact p{color:rgba(255,255,255,0.75);font-size:1rem;margin-bottom:36px;max-width:480px;margin-left:auto;margin-right:auto;}
  .contact-info{display:flex;justify-content:center;gap:36px;flex-wrap:wrap;margin-bottom:36px;}
  .contact-item .label{font-size:0.68rem;letter-spacing:2px;text-transform:uppercase;color:rgba(255,255,255,0.5);margin-bottom:5px;}
  .contact-item .value{font-size:0.95rem;font-weight:600;}

  footer{background:#080810;padding:22px 48px;display:flex;justify-content:space-between;align-items:center;border-top:1px solid rgba(255,255,255,0.05);}
  footer span{font-size:0.78rem;color:rgba(255,255,255,0.35);}

  @media(max-width:768px){
    nav{padding:14px 18px;}
    .nav-links{display:none;}
    .hero{grid-template-columns:1fr;padding:90px 20px 50px;text-align:center;}
    .hero-image{display:none;}
    .hero-btns{justify-content:center;}
    section{padding:56px 20px;}
    .about-grid{grid-template-columns:1fr;}
    .media-grid{grid-template-columns:1fr 1fr;}
    footer{flex-direction:column;gap:6px;text-align:center;}
  }
</style>
</head>
<body>

<nav>
  <div class="nav-logo">George <span>Okumu</span></div>
  <div class="nav-links">
    <a href="#about">About</a>
    <a href="#performance">Performance</a>
    <a href="#media">Media</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-text" style="z-index:2;">
    <div class="hero-tag">Nairobi, Kenya</div>
    <h1 class="hero-name">Move.<br>Create.<br><em>Inspire.</em></h1>
    <p class="hero-bio">Choreographer, dancer, and creative media practitioner based in Nairobi. I tell stories through movement — on stage, in the streets, and through the lens.</p>
    <div class="hero-btns">
      <a href="#performance" class="btn-primary">Watch My Work</a>
      <a href="#contact" class="btn-outline">Get In Touch</a>
    </div>
  </div>
  <div class="hero-image">
    <div class="hero-photo-wrap">
      <img src="https://drive.google.com/thumbnail?id=1oKJS9EnuJzaQTNg7cfBq4ng6tzCxFccZ&sz=w600" alt="George Okumu">
      <div class="hero-stats">
        <div class="stat"><span class="stat-num">7+</span><span class="stat-label">Videos</span></div>
        <div class="stat"><span class="stat-num">25+</span><span class="stat-label">Live Shows</span></div>
        <div class="stat"><span class="stat-num">3</span><span class="stat-label">Weddings</span></div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="about-grid">
    <div class="about-text">
      <div class="section-label">Who I Am</div>
      <h2 class="section-title">Dance is how I<br>speak my truth</h2>
      <p>I am George Okumu — a choreographer and dancer from Nairobi with a deep passion for movement, rhythm, and creative expression. Dance is not just what I do; it's how I communicate, connect, and tell stories that words can't reach.</p>
      <p>My style blends freestyle energy with structured choreography — drawing from African movement traditions, street dance, and contemporary styles. Whether leading a group routine, freestyling at a live event, or performing on stage, I bring full commitment to every moment.</p>
      <p>Alongside choreography, I work in creative media — photography, videography, and live event production — giving me a unique ability to understand how performance looks both from the inside and through the camera.</p>
    </div>
    <div class="about-photos">
      <img src="https://drive.google.com/thumbnail?id=1qd6j-jvkIVVMoGuvAyiZMbUSEyLh-1aP&sz=w600" alt="George performing">
      <img src="https://drive.google.com/thumbnail?id=17I8yg_SFPjySeVR4G762MZPq2pM1DMc0&sz=w600" alt="George">
      <img src="https://drive.google.com/thumbnail?id=1zCnFpy6Q73hW7ClVoEfMZBqBe98aj450&sz=w600" alt="George">
    </div>
  </div>
</section>

<!-- PERFORMANCE -->
<section id="performance">
  <div class="section-label">In Motion</div>
  <h2 class="section-title">Performance Reel</h2>
  <div class="video-grid" id="videoGrid"></div>
</section>

<!-- MEDIA -->
<section id="media">
  <div class="section-label">Behind The Lens</div>
  <h2 class="section-title">Media & Photography</h2>
  <div class="media-grid">
    <div class="media-card"><img src="https://drive.google.com/thumbnail?id=1oKJS9EnuJzaQTNg7cfBq4ng6tzCxFccZ&sz=w600" alt="Portrait"><div class="media-overlay"><span>Portrait Photography</span></div></div>
    <div class="media-card"><img src="https://drive.google.com/thumbnail?id=1qd6j-jvkIVVMoGuvAyiZMbUSEyLh-1aP&sz=w600" alt="Performance"><div class="media-overlay"><span>Performance Capture</span></div></div>
    <div class="media-card"><img src="https://drive.google.com/thumbnail?id=17I8yg_SFPjySeVR4G762MZPq2pM1DMc0&sz=w600" alt="Event"><div class="media-overlay"><span>Event Coverage</span></div></div>
    <div class="media-card" style="grid-column:span 2"><img src="https://drive.google.com/thumbnail?id=1zCnFpy6Q73hW7ClVoEfMZBqBe98aj450&sz=w600" alt="Live event" style="object-position:top"><div class="media-overlay"><span>Live Event Production — 25+ shows streamed</span></div></div>
    <div class="media-card"><img src="https://drive.google.com/thumbnail?id=1Suks94hPTZv88AR_Lpq61FBu_YGN9TOg&sz=w400" alt="Wedding"><div class="media-overlay"><span>Wedding Shoots</span></div></div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-label">Let's Connect</div>
  <h2 class="section-title">Work With Me</h2>
  <p>Available for choreography projects, dance performances, teaching, workshops, and creative media production.</p>
  <div class="contact-info">
    <div class="contact-item"><div class="label">Location</div><div class="value">Nairobi, Kenya</div></div>
    <div class="contact-item"><div class="label">Phone</div><div class="value">0792 369 934</div></div>
    <div class="contact-item"><div class="label">Email</div><div class="value">georgeokumu2007@gmail.com</div></div>
  </div>
  <a href="mailto:georgeokumu2007@gmail.com" class="btn-primary">Send Me a Message</a>
</section>

<footer>
  <span>© 2026 George Okumu</span>
  <span>Choreographer · Creative Media · Nairobi</span>
</footer>

<!-- MODAL -->
<div class="modal" id="modal">
  <div class="modal-inner">
    <button class="modal-close" onclick="closeModal()">✕</button>
    <iframe id="modalFrame" allowfullscreen allow="autoplay"></iframe>
  </div>
</div>

<script>
const videos = [
  { title:"Stadium Vibes",       desc:"Crowd energy at a live event",        embed:"https://drive.google.com/file/d/1Suks94hPTZv88AR_Lpq61FBu_YGN9TOg/preview", thumb:"https://drive.google.com/thumbnail?id=1Suks94hPTZv88AR_Lpq61FBu_YGN9TOg&sz=w400", tag:"Performance" },
  { title:"Duo Routine",         desc:"Synchronized duo — matching energy",   embed:"https://drive.google.com/file/d/1Aa51spyTiVEEj0C7ylMJ15DeOSzdBm7n/preview", thumb:"https://drive.google.com/thumbnail?id=1Aa51spyTiVEEj0C7ylMJ15DeOSzdBm7n&sz=w400", tag:"Choreography" },
  { title:"Street Freestyle",    desc:"Freestyle duo in the streets",          embed:"https://drive.google.com/file/d/1EEg9WBGjgG8IAZErAVTMlnc-F2LddkC8/preview", thumb:"https://drive.google.com/thumbnail?id=1EEg9WBGjgG8IAZErAVTMlnc-F2LddkC8&sz=w400", tag:"Freestyle" },
  { title:"Group Takeover",      desc:"Group freestyle — stadium grounds",     embed:"https://drive.google.com/file/d/19V85_xLVzuhzhhPEx2ZyrRKoPPxTyY2I/preview", thumb:"https://drive.google.com/thumbnail?id=19V85_xLVzuhzhhPEx2ZyrRKoPPxTyY2I&sz=w400", tag:"Group" },
  { title:"Outdoor Performance", desc:"Group movement + crowd interaction",    embed:"https://drive.google.com/file/d/1QToVU4oXwmEm4uI9k2o_wRKnTCDIWqx_/preview", thumb:"https://drive.google.com/thumbnail?id=1QToVU4oXwmEm4uI9k2o_wRKnTCDIWqx_&sz=w400", tag:"Group" },
  { title:"Church Dance",        desc:"Church event — suited up",              embed:"https://drive.google.com/file/d/15K3CeOFD6uxfLmAtm3Z19sJa5EBvGu8s/preview", thumb:"https://drive.google.com/thumbnail?id=15K3CeOFD6uxfLmAtm3Z19sJa5EBvGu8s&sz=w400", tag:"Event" },
  { title:"Freestyle Session",   desc:"Raw freestyle, full expression",        embed:"https://drive.google.com/file/d/13eYw0IVsSO--SrSAqY_TH_sla9jlJF-1/preview", thumb:"https://drive.google.com/thumbnail?id=13eYw0IVsSO--SrSAqY_TH_sla9jlJF-1&sz=w400", tag:"Freestyle" },
];

const grid = document.getElementById('videoGrid');
videos.forEach(v => {
  const card = document.createElement('div');
  card.className = 'video-card';
  card.innerHTML = `
    <div class="video-thumb">
      <img src="${v.thumb}" alt="${v.title}" loading="lazy">
      <div class="play-btn"><svg width="18" height="18" viewBox="0 0 24 24" fill="white"><polygon points="5,3 19,12 5,21"/></svg></div>
      <div class="video-tag">${v.tag}</div>
    </div>
    <div class="video-info"><h3>${v.title}</h3><p>${v.desc}</p></div>
  `;
  card.addEventListener('click', () => openModal(v.embed));
  grid.appendChild(card);
});

function openModal(embed) {
  document.getElementById('modalFrame').src = embed;
  document.getElementById('modal').classList.add('open');
}
function closeModal() {
  document.getElementById('modalFrame').src = '';
  document.getElementById('modal').classList.remove('open');
}
document.getElementById('modal').addEventListener('click', function(e){ if(e.target===this) closeModal(); });
document.addEventListener('keydown', e => { if(e.key==='Escape') closeModal(); });
</script>
</body>
</html>
