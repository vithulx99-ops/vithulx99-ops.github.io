<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Portfolio of Vithul Chand VP, a Computer Engineering student." />
  <title>Vithul Chand VP | Portfolio</title>
  <style>
    :root{--bg:#090d18;--panel:#111827;--muted:#a8b2c5;--text:#f5f7fb;--accent:#7c9cff;--line:rgba(255,255,255,.11)}
    *{box-sizing:border-box} html{scroll-behavior:smooth} body{margin:0;background:radial-gradient(circle at 85% 10%,#1b2850 0,transparent 28%),var(--bg);color:var(--text);font-family:Inter,ui-sans-serif,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;line-height:1.6}
    a{color:inherit;text-decoration:none}.wrap{width:min(1080px,90%);margin:auto}.nav{height:76px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line)}.brand{font-weight:800;letter-spacing:.04em}.brand span{color:var(--accent)}.navlinks{display:flex;gap:26px;color:var(--muted);font-size:.92rem}.navlinks a:hover{color:white}
    .hero{min-height:calc(90vh - 76px);display:grid;grid-template-columns:1.35fr .65fr;align-items:center;gap:50px;padding:75px 0}.eyebrow{color:var(--accent);font-weight:700;letter-spacing:.16em;text-transform:uppercase;font-size:.78rem}.hero h1{font-size:clamp(2.8rem,7vw,5.6rem);line-height:1.02;letter-spacing:-.06em;margin:18px 0}.hero h1 span{color:var(--accent)}.lead{max-width:620px;color:var(--muted);font-size:1.12rem}.actions{display:flex;gap:14px;flex-wrap:wrap;margin-top:30px}.btn{padding:12px 20px;border-radius:999px;background:var(--accent);color:#081020;font-weight:750;display:inline-block}.btn.secondary{background:transparent;color:var(--text);border:1px solid var(--line)}.profile-card{background:linear-gradient(145deg,rgba(124,156,255,.2),rgba(255,255,255,.035));border:1px solid var(--line);border-radius:28px;padding:30px;box-shadow:0 25px 80px #0005}.avatar{width:100%;aspect-ratio:1;display:grid;place-items:center;border-radius:22px;background:linear-gradient(135deg,#263b77,#17213d 60%,#111827);font-size:5rem;font-weight:900;letter-spacing:-.08em;color:#dce5ff}.profile-card p{color:var(--muted);margin-bottom:0}.section{padding:78px 0;border-top:1px solid var(--line)}.section h2{font-size:clamp(2rem,4vw,3rem);letter-spacing:-.04em;margin:8px 0 24px}.section-intro{color:var(--muted);max-width:650px}.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:30px}.tile{background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:24px}.tile .num{color:var(--accent);font-size:.8rem;font-weight:800;letter-spacing:.1em}.tile h3{margin:10px 0 8px}.tile p{color:var(--muted);margin:0}.aboutbox{display:grid;grid-template-columns:1fr 1fr;gap:30px;align-items:start}.facts{display:grid;grid-template-columns:1fr 1fr;gap:12px}.fact{padding:18px;border:1px solid var(--line);border-radius:15px;background:#ffffff08}.fact small{display:block;color:var(--muted)}.fact strong{font-size:1.08rem}.project-note{border:1px dashed #7185c9;border-radius:18px;padding:24px;color:var(--muted);margin-top:26px}.contact{display:flex;justify-content:space-between;align-items:center;gap:24px;background:linear-gradient(120deg,#1b2b58,#111827);border:1px solid var(--line);padding:32px;border-radius:22px}.contact p{color:var(--muted);margin:5px 0 0}.footer{padding:28px 0;color:var(--muted);font-size:.88rem;display:flex;justify-content:space-between;gap:16px}
    @media(max-width:760px){.navlinks{gap:13px;font-size:.8rem}.hero{grid-template-columns:1fr;padding:65px 0;gap:32px}.profile-card{max-width:360px}.grid{grid-template-columns:1fr}.aboutbox{grid-template-columns:1fr}.contact{align-items:flex-start;flex-direction:column}.footer{flex-direction:column}}
    @media(max-width:420px){.navlinks a:nth-child(2){display:none}.nav{height:66px}}
  </style>
</head>
<body>
  <header class="wrap nav">
    <a class="brand" href="#home">VITHUL<span>.</span></a>
    <nav class="navlinks" aria-label="Main navigation"><a href="#about">About</a><a href="#interests">Interests</a><a href="#projects">Projects</a><a href="#contact">Contact</a></nav>
  </header>
  <main>
    <section class="wrap hero" id="home">
      <div>
        <div class="eyebrow">Computer Engineering Student</div>
        <h1>Hi, I'm<br><span>Vithul Chand VP.</span></h1>
        <p class="lead">I'm a 20-year-old Computer Engineering student who enjoys learning how technology works and building skills for the future. Welcome to my portfolio.</p>
        <div class="actions"><a class="btn" href="#contact">Get in touch</a><a class="btn secondary" href="#about">Explore my portfolio</a></div>
      </div>
      <aside class="profile-card"><div class="avatar" aria-label="Vithul initials">VC</div><h3>Vithul Chand VP</h3><p>Computer Engineering Student · Age 20</p></aside>
    </section>
    <section class="section" id="about"><div class="wrap aboutbox">
      <div><div class="eyebrow">A little about me</div><h2>Curious mind.<br>Building my future.</h2><p class="section-intro">I am currently studying Computer Engineering and developing my knowledge through coursework, practical exercises and personal projects. I’m interested in exploring technology, improving my problem-solving skills and turning ideas into useful projects.</p></div>
      <div class="facts"><div class="fact"><small>Name</small><strong>Vithul Chand VP</strong></div><div class="fact"><small>Age</small><strong>20</strong></div><div class="fact"><small>Field</small><strong>Computer Engineering</strong></div><div class="fact"><small>Current role</small><strong>Student</strong></div></div>
    </div></section>
    <section class="section" id="interests"><div class="wrap"><div class="eyebrow">What I'm exploring</div><h2>Interests & learning</h2><p class="section-intro">A few areas I can highlight as I continue learning. Replace or add items to match your actual experience.</p>
      <div class="grid"><article class="tile"><div class="num">01 / LEARN</div><h3>Programming</h3><p>Learning programming concepts and improving logical thinking through practice.</p></article><article class="tile"><div class="num">02 / EXPLORE</div><h3>Computer Technology</h3><p>Exploring computer systems, hardware, software and how they work together.</p></article><article class="tile"><div class="num">03 / BUILD</div><h3>Practical Projects</h3><p>Applying classroom knowledge to small projects and hands-on experiments.</p></article></div>
    </div></section>
    <section class="section" id="projects"><div class="wrap"><div class="eyebrow">My work</div><h2>Projects</h2><p class="section-intro">Your projects deserve to be the highlight. Add your project title, a short explanation and a GitHub or live-demo link here.</p>
      <div class="project-note"><strong>Projects coming soon</strong><br>I'm currently building my skills and working on projects. Check back soon for updates.</div>
    </div></section>
    <section class="section" id="contact"><div class="wrap"><div class="contact"><div><div class="eyebrow">Let's connect</div><h2 style="margin:6px 0">Have an idea or opportunity?</h2><p>Add your email and social links here so people can reach you.</p></div><a class="btn" href="mailto:your.email@example.com">Email me</a></div></div></section>
  </main>
  <footer class="wrap footer"><span>© <span id="year"></span> Vithul Chand VP</span><span>Designed as a personal portfolio</span></footer>
  <script>document.getElementById('year').textContent = new Date().getFullYear();</script>
</body>
</html>
