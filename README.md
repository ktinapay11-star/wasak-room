<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Wasak Room — Digos City</title>
<style>
  :root{
    --bg:#070607;
    --panel:#0f0f0f;
    --accent:#b91c1c;
    --muted:#cfcfcf;
    --white:#ffffff;
    --glass: rgba(255,255,255,0.03);
    font-family: 'Segoe UI', Roboto, Arial, sans-serif;
  }
  html,body{height:100%;margin:0;background:linear-gradient(180deg,#060606 0%, #0b0b0b 100%);color:var(--muted);}
  .container{max-width:1000px;margin:0 auto;padding:28px;}
  header{display:flex;align-items:center;justify-content:space-between;padding:18px 0;}
  .brand{font-weight:800;letter-spacing:2px;color:var(--white);font-size:28px;}
  nav a{color:var(--muted);text-decoration:none;margin-left:18px;font-weight:600}
  .hero{min-height:60vh;display:flex;align-items:center;justify-content:center;flex-direction:column;text-align:center;padding:40px 20px;}
  .hero h1{font-size:56px;margin:0;color:var(--white);letter-spacing:6px;}
  .hero p{max-width:820px;margin-top:18px;font-size:18px;color:var(--muted);}
  .cta{margin-top:28px;display:flex;gap:12px;flex-wrap:wrap;justify-content:center;}
  .btn{background:var(--accent);border:none;padding:14px 26px;border-radius:8px;color:var(--white);font-weight:700;cursor:pointer;text-transform:uppercase;box-shadow:0 6px 18px rgba(185,28,28,0.14)}
  .btn.secondary{background:transparent;border:2px solid rgba(255,255,255,0.06);color:var(--muted);box-shadow:none}
  section{padding:60px 0;border-top:1px solid rgba(255,255,255,0.02)}
  .section-title{color:var(--accent);font-size:18px;font-weight:800;letter-spacing:2px;margin-bottom:12px}
  .about-text{font-size:16px;line-height:1.6;color:var(--muted);max-width:900px}
  .packages{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px;margin-top:18px}
  .card{background:var(--panel);padding:18px;border-radius:10px;box-shadow:0 6px 24px rgba(0,0,0,0.6);border:1px solid rgba(255,255,255,0.02)}
  .card h3{margin:0 0 8px 0;color:var(--white)}
  .card p{margin:0;color:var(--muted)}
  footer{padding:28px 0;text-align:center;color:var(--muted);font-size:14px;border-top:1px solid rgba(255,255,255,0.02)}
  .contact-row{display:flex;gap:12px;flex-wrap:wrap;justify-content:center;margin-top:12px}
  .ghost{background:linear-gradient(180deg,rgba(255,255,255,0.01),rgba(255,255,255,0.02));padding:10px 14px;border-radius:8px;border:1px solid rgba(255,255,255,0.03);font-weight:700}
  .small{font-size:13px;color:#9b9b9b}
  /* responsive */
  @media (max-width:600px){
    .hero h1{font-size:36px}
    header{padding:10px 0}
    .brand{font-size:20px}
  }
</style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">WASAK ROOM</div>
      <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#packages">Packages</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section id="home" class="hero">
        <h1>WASAK ROOM</h1>
        <p>Rage room experience in <strong>Digos City</strong>. Smash, release, breathe — safe, supervised sessions for stress relief and team building. No images yet — placeholders ready for your gallery.</p>
        <div class="cta">
          <a class="btn" href="#contact">Book Now</a>
          <!-- Messenger link: replace 'WasakRoomDigos' with your page username or m.me link -->
          <a class="btn secondary" href="https://m.me/WasakRoomDigos" target="_blank" rel="noopener">Messenger</a>
          <a class="btn secondary" href="mailto:ktinapay11@gmail.com">Email</a>
        </div>
      </section>

      <section id="about">
        <div class="section-title">ABOUT</div>
        <div class="about-text">
          Wasak Room is a controlled, supervised space where people can safely release stress by smashing objects and letting loose. We provide safety gear, instructions, and a structured experience so you can get the catharsis without the risk.
          <p class="small" style="margin-top:10px">Owner / Founder: <strong>Aidrian Kinlee Tinapay</strong></p>
        </div>
      </section>

      <section id="packages">
        <div class="section-title">PACKAGES</div>
        <div class="packages">
          <div class="card">
            <h3>Starter Smash</h3>
            <p>30 minutes session — includes helmet, gloves, and 5 breakable items. Perfect for first-timers.</p>
            <p class="small" style="margin-top:8px">Price: ₱200</p>
          </div>
          <div class="card">
            <h3>Full Rage</h3>
            <p>60 minutes session — more items, extended time, and music. Great for weekend groups.</p>
            <p class="small" style="margin-top:8px">Price: ₱350</p>
          </div>
          <div class="card">
            <h3>Group Pack</h3>
            <p>Private booking for teams or friends — up to 6 people with guided session and extras.</p>
            <p class="small" style="margin-top:8px">Starting at: ₱1200</p>
          </div>
        </div>
      </section>

      <section id="contact">
        <div class="section-title">CONTACT</div>
        <div style="text-align:center;max-width:800px;margin:0 auto">
          <p class="about-text">Want to book or ask a question? Hit Messenger or send an email — we’ll respond quickly.</p>
          <div class="contact-row" role="group" aria-label="contact buttons">
            <a class="btn" href="https://m.me/WasakRoomDigos" target="_blank" rel="noopener">Messenger</a>
            <a class="btn" href="mailto:ktinapay11@gmail.com">Email</a>
            <a class="ghost" href="tel:+63">Call: +63 (add number)</a>
          </div>
          <p class="small" style="margin-top:14px">Located in <strong>Digos City</strong>.</p>
        </div>
      </section>
    </main>

    <footer>
      © <span id="year"></span> Wasak Room — Digos City • Designed for preview
    </footer>
  </div>

<script>
  document.getElementById('year').textContent = new Date().getFullYear();
  // smooth scroll for anchor links
  document.querySelectorAll('a[href^="#"]').forEach(a=>{
    a.addEventListener('click',function(e){
      e.preventDefault();
      const target = document.querySelector(this.getAttribute('href'));
      if(target) target.scrollIntoView({behavior:'smooth',block:'start'});
    });
  });
</script>
</body>
</html>
