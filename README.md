<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EXINE — Abhinav | Cybersecurity Engineer</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@600;700;900&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#04070A;
    --panel:rgba(13,24,20,0.72);
    --line:rgba(57,255,136,0.18);
    --green:#39FF88;
    --green-dim:#1B7A48;
    --magenta:#FF2E63;
    --cyan:#00D9FF;
    --text:#D8FCE9;
    --muted:#5C7A6E;
    --display:'Rajdhani', sans-serif;
    --mono:'JetBrains Mono', monospace;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family:var(--mono);
    overflow-x:hidden;
  }
  ::selection{background:var(--green);color:#04070A;}
  a{color:inherit;text-decoration:none;}

  #matrix-canvas{
    position:fixed;inset:0;z-index:-2;opacity:0.16;
  }
  .scanlines{
    position:fixed;inset:0;z-index:-1;pointer-events:none;
    background:repeating-linear-gradient(0deg, rgba(0,0,0,0.15) 0px, rgba(0,0,0,0.15) 1px, transparent 1px, transparent 3px);
    mix-blend-mode:overlay;
  }
  .vignette{
    position:fixed;inset:0;z-index:-1;pointer-events:none;
    background:radial-gradient(ellipse at center, transparent 40%, rgba(0,0,0,0.65) 100%);
  }

  /* ---------- Nav ---------- */
  nav{
    position:fixed;top:0;left:0;right:0;z-index:50;
    display:flex;justify-content:space-between;align-items:center;
    padding:22px 5vw;
    background:linear-gradient(to bottom, rgba(4,7,10,0.9), transparent);
    font-family:var(--mono);
  }
  .logo{font-size:14px;color:var(--green);letter-spacing:0.02em;}
  .logo .prompt{color:var(--muted);}
  .nav-links{display:flex;gap:28px;font-size:12px;letter-spacing:0.08em;text-transform:uppercase;}
  .nav-links a{color:var(--muted);position:relative;transition:color 0.3s;}
  .nav-links a:hover{color:var(--green);}
  .nav-links a::before{content:'> ';opacity:0;transition:opacity 0.3s;color:var(--green);}
  .nav-links a:hover::before{opacity:1;}
  @media (max-width:700px){.nav-links{display:none;}}

  /* ---------- Hero ---------- */
  #hero{
    min-height:100svh;
    display:flex;flex-direction:column;justify-content:center;
    padding:120px 5vw 80px;
    position:relative;
  }
  .term-window{
    border:1px solid var(--line);
    background:var(--panel);
    backdrop-filter:blur(6px);
    max-width:560px;
    box-shadow:0 0 40px rgba(57,255,136,0.06);
  }
  .term-bar{
    display:flex;align-items:center;gap:8px;
    padding:10px 14px;border-bottom:1px solid var(--line);
    font-size:11px;color:var(--muted);
  }
  .term-dot{width:9px;height:9px;border-radius:50%;background:var(--green-dim);}
  .term-body{padding:20px;font-size:13px;line-height:1.9;color:var(--green);}
  .term-body .muted{color:var(--muted);}
  .term-body .out{color:var(--text);}
  .cursor{display:inline-block;width:8px;height:15px;background:var(--green);animation:blink 1s steps(1) infinite;vertical-align:middle;margin-left:2px;}
  @keyframes blink{50%{opacity:0;}}

  .hero-title{
    font-family:var(--display);font-weight:900;
    font-size:clamp(56px, 13vw, 180px);
    line-height:0.88;letter-spacing:-0.01em;
    margin-top:40px;
    position:relative;
    color:var(--text);
  }
  .glitch{position:relative;display:inline-block;}
  .glitch::before, .glitch::after{
    content:attr(data-text);
    position:absolute;top:0;left:0;width:100%;height:100%;
    overflow:hidden;
  }
  .glitch::before{color:var(--magenta);animation:glitchTop 3.4s infinite linear alternate-reverse;clip-path:inset(0 0 55% 0);}
  .glitch::after{color:var(--cyan);animation:glitchBot 2.6s infinite linear alternate-reverse;clip-path:inset(55% 0 0 0);}
  @keyframes glitchTop{
    0%,92%,100%{transform:translate(0,0);}
    93%{transform:translate(-3px,-1px);}
    95%{transform:translate(3px,1px);}
    97%{transform:translate(-2px,1px);}
  }
  @keyframes glitchBot{
    0%,90%,100%{transform:translate(0,0);}
    91%{transform:translate(3px,0);}
    94%{transform:translate(-3px,1px);}
    96%{transform:translate(2px,-1px);}
  }

  .hero-sub{
    font-family:var(--mono);font-size:14px;color:var(--muted);
    max-width:480px;margin-top:28px;line-height:1.7;
  }
  .hero-sub .green{color:var(--green);}

  .scroll-cue{
    position:absolute;bottom:28px;left:5vw;
    font-size:11px;color:var(--muted);letter-spacing:0.1em;text-transform:uppercase;
    display:flex;align-items:center;gap:10px;
  }
  .scroll-cue::after{content:'';width:1px;height:40px;background:var(--green-dim);animation:pulse 2s ease-in-out infinite;}
  @keyframes pulse{0%,100%{opacity:0.2;}50%{opacity:1;}}

  section{position:relative;padding:120px 5vw;border-top:1px solid var(--line);}
  .tag{
    display:inline-flex;align-items:center;gap:8px;
    font-size:12px;color:var(--green);letter-spacing:0.12em;text-transform:uppercase;
    margin-bottom:28px;
  }
  .tag::before{content:'';width:16px;height:1px;background:var(--green);}

  .decrypt{color:var(--text);}

  /* ---------- About ---------- */
  #about{display:grid;grid-template-columns:1.2fr 0.8fr;gap:60px;}
  @media (max-width:900px){#about{grid-template-columns:1fr;}}
  .about-text{
    font-family:var(--display);font-weight:700;font-size:clamp(22px,3vw,36px);
    line-height:1.35;color:var(--text);
  }
  .about-text .hl{color:var(--green);}
  .stat-grid{display:grid;grid-template-columns:1fr 1fr;gap:1px;background:var(--line);border:1px solid var(--line);align-content:start;}
  .stat{background:var(--bg);padding:22px;}
  .stat-num{font-family:var(--display);font-weight:900;font-size:32px;color:var(--green);}
  .stat-label{font-size:11px;color:var(--muted);letter-spacing:0.08em;text-transform:uppercase;margin-top:6px;}

  /* ---------- Arsenal ---------- */
  .arsenal-grid{display:flex;flex-wrap:wrap;gap:12px;}
  .badge{
    border:1px solid var(--line);padding:10px 16px;font-size:13px;color:var(--text);
    transition:all 0.3s ease;background:var(--panel);
  }
  .badge:hover{border-color:var(--green);color:var(--green);box-shadow:0 0 16px rgba(57,255,136,0.15);transform:translateY(-2px);}

  /* ---------- Roadmap ---------- */
  .roadmap{border-left:1px solid var(--line);margin-left:8px;}
  .road-item{position:relative;padding:0 0 48px 36px;}
  .road-item:last-child{padding-bottom:0;}
  .road-item::before{
    content:'';position:absolute;left:-6px;top:2px;width:11px;height:11px;border-radius:50%;
    background:var(--bg);border:2px solid var(--green-dim);transition:all 0.4s ease;
  }
  .road-item.active::before{border-color:var(--green);box-shadow:0 0 10px var(--green);}
  .road-hex{font-size:11px;color:var(--green);margin-bottom:6px;}
  .road-title{font-family:var(--display);font-weight:700;font-size:20px;color:var(--text);margin-bottom:8px;}
  .road-body{font-size:13px;color:var(--muted);line-height:1.7;max-width:520px;}
  .road-status{display:inline-block;margin-top:10px;font-size:10px;letter-spacing:0.1em;text-transform:uppercase;padding:4px 10px;border:1px solid var(--line);color:var(--muted);}
  .road-item.active .road-status{border-color:var(--green);color:var(--green);}

  /* ---------- Projects ---------- */
  .proj-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:1px;background:var(--line);border:1px solid var(--line);}
  .proj-card{background:var(--bg);padding:28px;transition:background 0.3s ease;}
  .proj-card:hover{background:#081210;}
  .proj-status{font-size:10px;color:var(--magenta);letter-spacing:0.1em;text-transform:uppercase;margin-bottom:14px;}
  .proj-title{font-family:var(--display);font-weight:700;font-size:20px;color:var(--text);margin-bottom:10px;}
  .proj-desc{font-size:13px;color:var(--muted);line-height:1.6;}
  .proj-tags{display:flex;gap:8px;margin-top:16px;flex-wrap:wrap;}
  .proj-tags span{font-size:10px;color:var(--green);border:1px solid var(--line);padding:3px 8px;}

  /* ---------- Contact ---------- */
  #contact{min-height:70vh;display:flex;flex-direction:column;justify-content:center;}
  .contact-title{
    font-family:var(--display);font-weight:900;font-size:clamp(36px,7vw,90px);
    line-height:0.95;color:var(--text);
  }
  .contact-title a{transition:color 0.3s;}
  .contact-title a:hover{color:var(--green);}
  .contact-links{display:flex;gap:36px;margin-top:44px;flex-wrap:wrap;font-size:12px;letter-spacing:0.05em;text-transform:uppercase;}
  .contact-links a{color:var(--muted);transition:color 0.3s;}
  .contact-links a:hover{color:var(--green);}

  footer{padding:26px 5vw;border-top:1px solid var(--line);display:flex;justify-content:space-between;font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:0.05em;}

  .reveal{opacity:0;transform:translateY(30px);transition:opacity 0.8s cubic-bezier(.16,.84,.44,1), transform 0.8s cubic-bezier(.16,.84,.44,1);}
  .reveal.in{opacity:1;transform:translateY(0);}

  @media (prefers-reduced-motion: reduce){
    *{animation:none !important;transition:none !important;}
    .reveal{opacity:1;transform:none;}
    .glitch::before,.glitch::after{display:none;}
  }
</style>
</head>
<body>

<canvas id="matrix-canvas"></canvas>
<div class="scanlines"></div>
<div class="vignette"></div>

<nav>
  <div class="logo"><span class="prompt">root@exine:~$</span> whoami</div>
  <div class="nav-links">
    <a href="#about">About</a>
    <a href="#arsenal">Arsenal</a>
    <a href="#roadmap">Roadmap</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<section id="hero">
  <div class="term-window">
    <div class="term-bar"><span class="term-dot"></span><span class="term-dot"></span><span class="term-dot"></span>&nbsp;session — /home/abhinav</div>
    <div class="term-body">
      <div><span class="muted">$</span> whoami</div>
      <div class="out">&gt; Abhinav — handle: EXINE</div>
      <div style="margin-top:10px;"><span class="muted">$</span> status --current</div>
      <div class="out">&gt; Cybersecurity Engineer <span class="muted">[in training]</span></div>
      <div style="margin-top:10px;"><span class="muted">$</span> goal --print</div>
      <div class="out">&gt; become a professional ethical hacker<span class="cursor"></span></div>
    </div>
  </div>

  <h1 class="hero-title"><span class="glitch" data-text="EXINE">EXINE</span></h1>
  <p class="hero-sub">Abhinav, aka <span class="green">EXINE</span> — building toward a career in offensive security: penetration testing, red teaming, and vulnerability research. Every write-up on this page is a step on that path.</p>

  <div class="scroll-cue">scroll</div>
</section>

<section id="about">
  <div class="reveal">
    <div class="tag">01 // about</div>
    <p class="about-text">Currently mapping the path from <span class="hl">curious beginner</span> to <span class="hl">professional penetration tester</span> — learning in public, breaking things safely, and documenting every lesson.</p>
  </div>
  <div class="stat-grid reveal">
    <div class="stat"><div class="stat-num">120+</div><div class="stat-label">Hours in labs</div></div>
    <div class="stat"><div class="stat-num">15+</div><div class="stat-label">CTF challenges solved</div></div>
    <div class="stat"><div class="stat-num">02</div><div class="stat-label">Certifications in progress</div></div>
    <div class="stat"><div class="stat-num">∞</div><div class="stat-label">Curiosity</div></div>
  </div>
</section>

<section id="arsenal">
  <div class="tag reveal">02 // arsenal</div>
  <div class="arsenal-grid reveal">
    <div class="badge">Linux / Kali</div>
    <div class="badge">Python</div>
    <div class="badge">Bash Scripting</div>
    <div class="badge">Nmap</div>
    <div class="badge">Wireshark</div>
    <div class="badge">Burp Suite</div>
    <div class="badge">Metasploit</div>
    <div class="badge">Networking Fundamentals</div>
    <div class="badge">Web App Security</div>
    <div class="badge">TryHackMe</div>
    <div class="badge">HackTheBox</div>
    <div class="badge">Git / GitHub</div>
  </div>
</section>

<section id="roadmap">
  <div class="tag reveal">03 // roadmap to pro</div>
  <div class="roadmap">
    <div class="road-item active reveal">
      <div class="road-hex">0x00</div>
      <div class="road-title">Foundations</div>
      <div class="road-body">Networking, Linux internals, and scripting — the base layer everything else builds on.</div>
      <div class="road-status">In progress</div>
    </div>
    <div class="road-item reveal">
      <div class="road-hex">0x01</div>
      <div class="road-title">Offensive Basics</div>
      <div class="road-body">Reconnaissance, enumeration, and exploitation fundamentals through guided labs and CTFs.</div>
      <div class="road-status">Up next</div>
    </div>
    <div class="road-item reveal">
      <div class="road-hex">0x02</div>
      <div class="road-title">Web & Application Security</div>
      <div class="road-body">OWASP Top 10, Burp Suite workflows, and real-world bug bounty practice.</div>
      <div class="road-status">Planned</div>
    </div>
    <div class="road-item reveal">
      <div class="road-hex">0x03</div>
      <div class="road-title">Certification</div>
      <div class="road-body">CompTIA Security+, then working toward OSCP as the benchmark for practical skill.</div>
      <div class="road-status">Planned</div>
    </div>
    <div class="road-item reveal">
      <div class="road-hex">0x04</div>
      <div class="road-title">Professional Red Team</div>
      <div class="road-body">Paid engagements, responsible disclosure, and a full-time role in offensive security.</div>
      <div class="road-status">The goal</div>
    </div>
  </div>
</section>

<section id="projects">
  <div class="tag reveal">04 // write-ups & projects</div>
  <div class="proj-grid reveal">
    <div class="proj-card">
      <div class="proj-status">Write-up</div>
      <div class="proj-title">TryHackMe — Network Recon Room</div>
      <div class="proj-desc">Placeholder — swap in your own walkthrough of a completed room, including tools and key takeaways.</div>
      <div class="proj-tags"><span>Nmap</span><span>Recon</span></div>
    </div>
    <div class="proj-card">
      <div class="proj-status">Project</div>
      <div class="proj-title">Home Lab — Vulnerable VM Range</div>
      <div class="proj-desc">Placeholder — describe a self-built lab environment for practicing exploitation safely.</div>
      <div class="proj-tags"><span>VirtualBox</span><span>Kali</span></div>
    </div>
    <div class="proj-card">
      <div class="proj-status">Write-up</div>
      <div class="proj-title">HackTheBox — First Root</div>
      <div class="proj-desc">Placeholder — your first machine rooted, and what it taught you about privilege escalation.</div>
      <div class="proj-tags"><span>Linux</span><span>PrivEsc</span></div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="tag reveal">05 // connect</div>
  <h2 class="contact-title reveal"><a href="mailto:hello@exine.dev">Open to<br>connect &amp;<br>collaborate.</a></h2>
  <div class="contact-links reveal">
    <a href="mailto:hello@exine.dev">Email</a>
    <a href="#">GitHub</a>
    <a href="#">LinkedIn</a>
    <a href="#">TryHackMe Profile</a>
  </div>
</section>

<footer>
  <span>EXINE // Abhinav</span>
  <span>status: learning &amp; building</span>
</footer>

<script>
  // ---------- Matrix rain background ----------
  const canvas = document.getElementById('matrix-canvas');
  const ctx = canvas.getContext('2d');
  let w, h, columns, drops;
  const chars = 'アカサタナハマヤラワ01アイウエオABCDEF#$%&EXINE';

  function setupMatrix(){
    w = canvas.width = window.innerWidth;
    h = canvas.height = window.innerHeight;
    const fontSize = 15;
    columns = Math.floor(w / fontSize);
    drops = new Array(columns).fill(1);
  }
  setupMatrix();
  window.addEventListener('resize', setupMatrix);

  function drawMatrix(){
    ctx.fillStyle = 'rgba(4,7,10,0.08)';
    ctx.fillRect(0,0,w,h);
    ctx.fillStyle = '#39FF88';
    ctx.font = '15px JetBrains Mono, monospace';
    for(let i=0;i<drops.length;i++){
      const text = chars[Math.floor(Math.random()*chars.length)];
      ctx.fillText(text, i*15, drops[i]*15);
      if(drops[i]*15 > h && Math.random() > 0.975){
        drops[i] = 0;
      }
      drops[i]++;
    }
    requestAnimationFrame(drawMatrix);
  }
  drawMatrix();

  // ---------- Scroll reveal ----------
  const revealEls = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{
      if(e.isIntersecting){
        e.target.classList.add('in');
        io.unobserve(e.target);
      }
    });
  },{threshold:0.12});
  revealEls.forEach(el=>io.observe(el));

  // ---------- Decrypt scramble effect on headings ----------
  const scrambleChars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*';
  function scrambleReveal(el){
    if(el.dataset.done) return;
    el.dataset.done = 'true';
    const original = el.textContent;
    const len = original.length;
    let frame = 0;
    const totalFrames = 24;
    const interval = setInterval(()=>{
      let out = '';
      for(let i=0;i<len;i++){
        if(original[i] === ' '){ out += ' '; continue; }
        const revealPoint = (i/len) * totalFrames;
        if(frame >= revealPoint){
          out += original[i];
        } else {
          out += scrambleChars[Math.floor(Math.random()*scrambleChars.length)];
        }
      }
      el.textContent = out;
      frame++;
      if(frame > totalFrames){
        el.textContent = original;
        clearInterval(interval);
      }
    }, 30);
  }
  const decryptTargets = document.querySelectorAll('.about-text, .road-title, .proj-title, .stat-label');
  const dio = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{
      if(e.isIntersecting){
        scrambleReveal(e.target);
        dio.unobserve(e.target);
      }
    });
  },{threshold:0.4});
  decryptTargets.forEach(el=>dio.observe(el));
</script>
</body>
</html>
