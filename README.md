<!doctype html>
<html lang="hu">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Tiszta Autók — Profi autótisztítás | Foglalj időpontot: +36 70 615 5162</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
  <style>
    :root{--accent:#0ea5a4;--dark:#0f1724;--muted:#6b7280;--bg:#f8fafc}
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,Segoe UI,Roboto,'Helvetica Neue',Arial;margin:0;background:url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat fixed;color:var(--dark);-webkit-font-smoothing:antialiased:Inter,system-ui,Segoe UI,Roboto,'Helvetica Neue',Arial;margin:0;background:var(--bg);color:var(--dark);-webkit-font-smoothing:antialiased}
    .container{max-width:1100px;margin:0 auto;padding:28px}

    /* Header */
    header{display:flex;align-items:center;justify-content:space-between;padding:18px 0}
    .brand{display:flex;gap:14px;align-items:center}
    .logo{width:54px;height:54px;border-radius:12px;background:linear-gradient(135deg,#34d399,#06b6d4);display:flex;align-items:center;justify-content:center;color:white;font-weight:800;font-size:18px}
    h1.site{margin:0;font-size:20px}
    .phone{background:var(--dark);color:white;padding:10px 14px;border-radius:10px;text-decoration:none;font-weight:600}

    /* Hero */
    .hero{display:grid;background:rgba(255,255,255,0.8);backdrop-filter:blur(6px);border-radius:14px;padding:20px;grid-template-columns:1fr 420px;gap:28px;align-items:center;margin-top:18px:grid;grid-template-columns:1fr 420px;gap:28px;align-items:center;margin-top:18px}
    .hero-card{background:white;border-radius:14px;padding:28px;box-shadow:0 8px 30px rgba(16,24,40,0.06)}
    .hero h2{margin:0 0 12px;font-size:28px}
    .lead{color:var(--muted);margin-bottom:18px}
    .services-row{display:flex;gap:10px;flex-wrap:wrap}
    .btn{display:inline-block;padding:12px 18px;border-radius:12px;background:var(--accent);color:white;text-decoration:none;font-weight:700}
    .secondary{background:transparent;color:var(--dark);border:2px solid #e6eef0;padding:10px 14px;border-radius:10px;text-decoration:none}

    /* Features */
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin-top:22px}
    .feature{background:white;padding:18px;border-radius:12px;box-shadow:0 6px 20px rgba(16,24,40,0.04)}
    .feature h3{margin:8px 0 6px}
    .muted{color:var(--muted);font-size:14px}

    /* Loyalty banner */
    .loyalty{margin-top:22px;background:linear-gradient(90deg,#ffedd5,#fff7ed);padding:16px;border-radius:12px;display:flex;justify-content:space-between;align-items:center;gap:12px}

    /* Testimonials & FAQ */
    .two-col{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:20px}
    .testimonial{background:white;padding:16px;border-radius:12px}

    /* Contact card */
    .contact{background:linear-gradient(180deg,#ecfeff,#eef2ff);padding:18px;border-radius:12px}
    form{display:grid;gap:10px}
    input,textarea,select{padding:10px;border-radius:8px;border:1px solid #e6eef0}

    footer{margin-top:28px;padding:18px 0;color:var(--muted);font-size:14px}

    /* Responsive */
    @media (max-width:980px){.hero{grid-template-columns:1fr}.grid{grid-template-columns:repeat(2,1fr)}.two-col{grid-template-columns:1fr}}
    @media (max-width:560px){.grid{grid-template-columns:1fr}}

    /* Floating phone button */
    .float-phone{position:fixed;right:18px;bottom:18px;background:var(--accent);color:white;padding:14px 16px;border-radius:999px;box-shadow:0 8px 30px rgba(14,165,164,0.25);text-decoration:none;font-weight:700}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">TA</div>
        <div>
          <h1 class="site">Tiszta Autók</h1>
          <div class="muted">Profi belső takarítás • Felnik & porszívózás</div>
        </div>
      </div>
      <a class="phone" href="tel:+36706155162">+36 70 615 5162</a>
    </header>

    <section class="hero">
      <div class="hero-card">
        <h2>Gyors. Alapos. Megfizethető. — Tiszta Autók</h2>
        <p class="lead">Vidd vissza az autód kényelmét és megjelenését — profi porszívózás, alapos belső tisztítás, szemét eltávolítás és felnik tisztítása. Hűségprogramunkkal állandó ügyfeleink nálunk spórolnak.</p>

        <div class="services-row">
          <div class="feature" style="flex:1;min-width:200px">
            <h3>Alap porszívózás — <strong>2500 Ft</strong></h3>
            <p class="muted">Utastér teljes porszívózása — kábelek, ülések, sarok rések is.</p>
          </div>
          <div class="feature" style="flex:1;min-width:200px">
            <h3>Alapos belső tisztítás</h3>
            <p class="muted">Kárpit-, műszerfal- és ablakmosás profi eszközökkel.</p>
          </div>
          <div class="feature" style="flex:1;min-width:200px">
            <h3>Szemét kiszedés</h3>
            <p class="muted">Rendet teszünk a csomagtartótól a kesztyűtartóig.</p>
          </div>
        </div>

        <div style="margin-top:18px;display:flex;gap:10px">
          <a class="btn" href="tel:+36706155162">Időpont foglalás: +36 70 615 5162</a>
          <a class="secondary" href="#services">Szolgáltatások részletesen</a>
        </div>

        <div class="loyalty" style="margin-top:18px">
          <div>
            <strong>Hűségkedvezmény</strong>
            <div class="muted">Gyakori ügyfeleknek exkluzív árak és gyors soron kívüli időpontok.</div>
          </div>
          <div style="text-align:right">
            <small class="muted">Kérdezd munkatársunkat a részletekről!</small>
          </div>
        </div>
      </div>

      <aside class="hero-card contact">
        <h3>Gyorsfoglaló</h3>
        <form id="bookingForm" onsubmit="submitForm(event)">
          <input type="text" id="name" placeholder="Név" required>
          <input type="tel" id="phone" placeholder="Telefonszám" value="+36706155162" required>
          <select id="service" required>
            <option value="">Válassz szolgáltatást</option>
            <option>Alap porszívózás</option>
            <option>Alapos belső tisztítás</option>
            <option>Szemét kiszedés</option>
            <option>Felnik tisztítása</option>
          </select>
          <textarea id="note" placeholder="Ha van megjegyzés (pl. erősen szennyezett kárpit)" rows="3"></textarea>
          <button class="btn" type="submit">Foglalás kérés küldése</button>
        </form>
        <p style="margin-top:10px" class="muted">Vagy hívd: <a href="tel:+36706155162">+36 70 615 5162</a></p>
      </aside>
    </section>

    <section id="services" class="grid" aria-label="Szolgáltatások">
      <div class="feature">
        <h3>Alap porszívózás</h3>
        <p class="muted">Teljes beltér porszívózás: ülések, padló, csomagtartó. Gyors és hatékony.</p>
      </div>
      <div class="feature">
        <h3>Alapos belső tisztítás — <strong>6500 Ft</strong></h3>
        <p class="muted">Professzionális kárpittisztítás, műszerfal- és ajtókárpit tisztítás, illatosítás.</p>
      </div>
      <div class="feature">
        <h3>Szemét kiszedés — <strong>2000 Ft</strong></h3>
        <p class="muted">Rendszerezetten eltávolítjuk az összegyűlt hulladékot — extra tiszta hatás.</p>
      </div>
      <div class="feature">
        <h3>Felnik tisztítása — <strong>2500 Ft</strong></h3>
        <p class="muted">Gyors, kíméletes felni- és gumiápolás, hogy az autód teljes megjelenése rendben legyen.</p>
      </div>
      <div class="feature">
        <h3>Gyors expressz opció</h3>
        <p class="muted">Ha sietsz: rövidebb, de precíz szolgáltatás, hogy tovább tudj menni.</p>
      </div>
      <div class="feature">
        <h3>Hűségprogram</h3>
        <p class="muted">Minden 5. tisztítás után extra kedvezmény, illetve állandó ügyfeleinknek személyre szabott ajánlatok.</p>
      </div>
    </section>

    <section class="two-col">
      <div class="testimonial">
        <h3>Vásárlói vélemények</h3>
        <p><strong>András</strong> — "Gyors, kedves és precíz. Az autóm belseje újjászületett!"</p>
        <p><strong>Eszter</strong> — "A felnik valami csodásan ragyognak. Hűségkedvezmény? Már visszatérő ügyfél vagyok."</p>
      </div>
      <div class="testimonial">
        <h3>Gyakran ismételt kérdések</h3>
        <p><strong>K: Mennyi idő egy alap tisztítás?</strong></p>
        <p class="muted">V: Átlagosan 30-60 perc, a szennyezettségtől függően.</p>
        <p><strong>K: Fogadtok nagyobb autókat vagy szállítót?</strong></p>
        <p class="muted">V: Igen — kérjük, jelezd foglaláskor a jármű típusát.</p>
      </div>
    </section>

    <footer>
      <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
        <div>
          © <strong>Tiszta Autók</strong> — Profi autótisztítás • Foglalj időpontot: <a href="tel:+36706155162">+36 70 615 5162</a>
        </div>
        <div class="muted">Készen állsz a friss autóra? Hívj most vagy töltsd ki a foglaló űrlapot!</div>
      </div>
    </footer>
  </div>

  <a class="float-phone" href="tel:+36706155162">Hívj most: +36 70 615 5162</a>

  <script>
    function submitForm(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const phone = document.getElementById('phone').value.trim();
      const service = document.getElementById('service').value;
      if(!name || !phone || !service){alert('Kérlek töltsd ki a kötelező mezőket (név, telefonszám, szolgáltatás).');return}
      // Mivel nincs szerver, felajánlunk gyors hívást és egy megerősítő üzenetet.
      const msg = `Köszönjük, ${name}! Foglalási kérésedet rögzítettük. Hamarosan felvesszük veled a kapcsolatot a ${phone} számon. Kiválasztott szolgáltatás: ${service}.`;
      alert(msg);
      // ajánljuk a hívást
      window.location.href = 'tel:+36706155162';
    }
  </script>
</body>
</html>
