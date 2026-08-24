Welcome to the citas-app wiki!
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Encontrá a alguien que valga la pena conocer</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600&family=Work+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#FBF1EE;
    --bg-soft:#F4E4DF;
    --ink:#3A1F35;
    --ink-soft:#6B4E63;
    --rose:#D9536E;
    --rose-deep:#A32E4C;
    --gold:#C9A163;
    --card:#FFFFFF;
    --line:#E8D2CC;
    --radius:18px;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--ink);
    font-family:'Work Sans', sans-serif;
    line-height:1.5;
    overflow-x:hidden;
  }
  h1,h2,h3{font-family:'Fraunces', serif; font-weight:600; letter-spacing:-0.01em;}
  a{color:inherit; text-decoration:none;}
  img,svg{display:block; max-width:100%;}
  .wrap{max-width:1080px; margin:0 auto; padding:0 24px;}

  /* -------- Nav -------- */
  .nav{
    display:flex; align-items:center; justify-content:space-between;
    padding:22px 24px; max-width:1080px; margin:0 auto;
  }
  .brand{font-family:'Fraunces', serif; font-weight:600; font-size:1.15rem; color:var(--rose-deep);}
  .nav-cta{
    font-size:0.85rem; font-weight:600; padding:10px 18px;
    border:1.5px solid var(--rose-deep); border-radius:999px; color:var(--rose-deep);
    transition:background .2s ease, color .2s ease;
  }
  .nav-cta:hover{background:var(--rose-deep); color:#fff;}

  /* -------- Hero -------- */
  .hero{
    position:relative;
    padding:48px 24px 90px;
    max-width:1080px; margin:0 auto;
    display:grid; grid-template-columns:1.1fr 0.9fr; gap:48px; align-items:center;
  }
  .eyebrow{
    display:inline-flex; align-items:center; gap:8px;
    font-size:0.78rem; font-weight:600; letter-spacing:0.08em; text-transform:uppercase;
    color:var(--rose-deep); background:var(--bg-soft); padding:7px 14px; border-radius:999px;
    margin-bottom:22px;
  }
  .hero h1{
    font-size:clamp(2.3rem, 4.6vw, 3.6rem);
    line-height:1.06;
    color:var(--ink);
    margin-bottom:22px;
  }
  .hero h1 em{
    font-style:italic; color:var(--rose-deep);
  }
  .hero p.lead{
    font-size:1.08rem; color:var(--ink-soft); max-width:46ch; margin-bottom:32px;
  }
  .cta-row{display:flex; align-items:center; gap:18px; flex-wrap:wrap;}
  .btn-primary{
    display:inline-flex; align-items:center; gap:10px;
    background:var(--rose-deep); color:#fff; font-weight:600; font-size:1rem;
    padding:16px 30px; border-radius:999px;
    box-shadow:0 10px 24px -8px rgba(163,46,76,0.55);
    transition:transform .18s ease, box-shadow .18s ease;
  }
  .btn-primary:hover{transform:translateY(-2px); box-shadow:0 14px 30px -8px rgba(163,46,76,0.6);}
  .btn-primary svg{width:18px; height:18px; flex-shrink:0;}
  .microcopy{font-size:0.82rem; color:var(--ink-soft);}

  /* signature graphic: a path that becomes a heart */
  .signature{position:relative; aspect-ratio:1/1;}
  .signature svg{width:100%; height:100%;}
  .dot-label{
    position:absolute; font-size:0.72rem; font-weight:600; color:var(--ink-soft);
    background:#fff; padding:4px 10px; border-radius:999px; border:1px solid var(--line);
  }

  /* -------- Section shared -------- */
  section{padding:70px 24px;}
  .section-head{max-width:640px; margin:0 auto 44px; text-align:center;}
  .section-head .eyebrow{margin-bottom:14px;}
  .section-head h2{font-size:clamp(1.7rem, 3vw, 2.3rem); color:var(--ink);}
  .section-head p{color:var(--ink-soft); margin-top:12px; font-size:1rem;}

  /* -------- Benefits -------- */
  .benefits{background:var(--card);}
  .benefit-grid{
    max-width:1080px; margin:0 auto;
    display:grid; grid-template-columns:repeat(3,1fr); gap:28px;
  }
  .benefit-card{
    padding:30px 26px; border:1px solid var(--line); border-radius:var(--radius);
    background:var(--bg);
  }
  .benefit-card .icon{
    width:42px; height:42px; border-radius:12px; background:var(--bg-soft);
    display:flex; align-items:center; justify-content:center; margin-bottom:18px;
  }
  .benefit-card .icon svg{width:22px; height:22px; stroke:var(--rose-deep);}
  .benefit-card h3{font-size:1.08rem; margin-bottom:8px; color:var(--ink);}
  .benefit-card p{font-size:0.92rem; color:var(--ink-soft);}

  /* -------- Steps -------- */
  .steps{max-width:1080px; margin:0 auto;}
  .step-list{display:grid; grid-template-columns:repeat(3,1fr); gap:28px; counter-reset:step;}
  .step{position:relative; padding-top:8px;}
  .step .num{
    font-family:'Fraunces', serif; font-size:2.6rem; color:var(--gold);
    opacity:0.9; line-height:1; margin-bottom:14px; display:block;
  }
  .step h3{font-size:1.1rem; margin-bottom:8px;}
  .step p{font-size:0.92rem; color:var(--ink-soft);}

  /* -------- Stories -------- */
  .stories{background:var(--ink); color:#fff;}
  .stories .section-head h2{color:#fff;}
  .stories .section-head p{color:#E4C9D5;}
  .story-grid{max-width:1080px; margin:0 auto; display:grid; grid-template-columns:repeat(3,1fr); gap:24px;}
  .story-card{
    background:rgba(255,255,255,0.06); border:1px solid rgba(255,255,255,0.12);
    border-radius:var(--radius); padding:26px;
  }
  .story-card p.quote{font-size:0.98rem; line-height:1.55; margin-bottom:16px; color:#F3E4EA;}
  .story-card .who{font-size:0.85rem; color:var(--gold); font-weight:600;}
  .disclaimer-inline{font-size:0.72rem; color:#B98FA0; margin-top:26px; text-align:center;}

  /* -------- Final CTA -------- */
  .final-cta{
    text-align:center; padding:90px 24px;
    background:linear-gradient(180deg, var(--bg) 0%, var(--bg-soft) 100%);
  }
  .final-cta h2{font-size:clamp(1.9rem,3.4vw,2.6rem); margin-bottom:16px;}
  .final-cta p{color:var(--ink-soft); max-width:44ch; margin:0 auto 30px;}

  /* -------- Footer -------- */
  footer{padding:34px 24px 50px; text-align:center;}
  footer p{font-size:0.76rem; color:var(--ink-soft); max-width:60ch; margin:0 auto; line-height:1.6;}

  @media (max-width:820px){
    .hero{grid-template-columns:1fr; padding-top:20px;}
    .signature{max-width:280px; margin:0 auto;}
    .benefit-grid, .step-list, .story-grid{grid-template-columns:1fr;}
  }

  @media (prefers-reduced-motion: reduce){
    *{transition:none !important;}
  }

  :focus-visible{outline:2.5px solid var(--rose-deep); outline-offset:3px;}
</style>
</head>
<body>

<nav class="nav">
  <span class="brand">Un Café Primero</span>
  <a class="nav-cta" href="#cta" id="nav-cta-link">Empezar</a>
</nav>

<header class="hero">
  <div>
    <span class="eyebrow">Conexiones reales, sin apuro</span>
    <h1>De un mensaje a<br><em>una historia</em> real.</h1>
    <p class="lead">Una plataforma para conocer personas afines, a tu ritmo. Nada de perfiles falsos ni promesas vacías: solo un buen primer paso.</p>
    <div class="cta-row">
      <a href="#" class="btn-primary cta-link" id="hero-cta">
        Crear mi perfil
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
      </a>
    </div>
    <p class="microcopy" style="margin-top:14px;">Menos de 2 minutos para crear tu perfil.</p>
    <p class="microcopy" id="redirect-note" style="margin-top:6px; opacity:0.75;"></p>
  </div>

  <div class="signature">
    <svg viewBox="0 0 320 320" fill="none">
      <circle cx="60" cy="70" r="7" fill="#D9536E"/>
      <circle cx="255" cy="240" r="7" fill="#C9A163"/>
      <path id="heartPath" d="M60,70 C 130,40 150,140 160,150 C 170,140 190,40 260,70 C 320,100 260,190 160,270 C 60,190 0,100 60,70 Z"
        stroke="#A32E4C" stroke-width="2.5" fill="none" stroke-dasharray="6 7" opacity="0.85"/>
      <path d="M60,70 Q 140,150 255,240" stroke="#6B4E63" stroke-width="1.5" stroke-dasharray="3 6" opacity="0.5"/>
    </svg>
  </div>
</header>

<section class="benefits">
  <div class="section-head">
    <span class="eyebrow">Por qué es distinto</span>
    <h2>Menos scroll, más conversación</h2>
    <p>Pensada para quien busca algo con sentido, no otra app para pasar el rato.</p>
  </div>
  <div class="benefit-grid">
    <div class="benefit-card">
      <div class="icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2"><path d="M9 12l2 2 4-4M12 3l8 4v5c0 5-3.5 8.5-8 9-4.5-.5-8-4-8-9V7l8-4z"/></svg></div>
      <h3>Perfiles verificados</h3>
      <p>Procesos de verificación pensados para que sepas con quién estás hablando.</p>
    </div>
    <div class="benefit-card">
      <div class="icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2"><path d="M21 11.5a8.38 8.38 0 01-.9 3.8 8.5 8.5 0 01-7.6 4.7 8.38 8.38 0 01-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 01-.9-3.8 8.5 8.5 0 014.7-7.6 8.38 8.38 0 013.8-.9h.5a8.48 8.48 0 018 8v.5z"/></svg></div>
      <h3>Empieza por el chat</h3>
      <p>Conocé a la persona antes de dar cualquier otro paso, a tu propio ritmo.</p>
    </div>
    <div class="benefit-card">
      <div class="icon"><svg viewBox="0 0 24 24" fill="none" stroke-width="2"><rect x="3" y="11" width="18" height="10" rx="2"/><path d="M7 11V7a5 5 0 0110 0v4"/></svg></div>
      <h3>Vos controlás tu privacidad</h3>
      <p>Decidís qué compartir y cuándo. Podés pausar o borrar tu perfil cuando quieras.</p>
    </div>
  </div>
</section>

<section class="steps">
  <div class="section-head">
    <span class="eyebrow">Cómo funciona</span>
    <h2>Tres pasos, sin vueltas</h2>
  </div>
  <div class="step-list">
    <div class="step">
      <span class="num">01</span>
      <h3>Creá tu perfil</h3>
      <p>Contanos un poco sobre vos: intereses, qué buscás y qué no.</p>
    </div>
    <div class="step">
      <span class="num">02</span>
      <h3>Descubrí personas afines</h3>
      <p>Te mostramos perfiles según lo que realmente te importa, no solo una foto.</p>
    </div>
    <div class="step">
      <span class="num">03</span>
      <h3>Empezá a conversar</h3>
      <p>Sin presión. El siguiente paso lo decidís vos, cuando te sientas listo o lista.</p>
    </div>
  </div>
</section>

<section class="stories">
  <div class="section-head">
    <span class="eyebrow">Historias como la tuya</span>
    <h2>Personas que se animaron a dar el primer paso</h2>
  </div>
  <div class="story-grid">
    <div class="story-card">
      <p class="quote">"Empezamos hablando de música y terminamos hablando toda la noche. Nada apurado, así fue mejor."</p>
      <p class="who">Camila, 29</p>
    </div>
    <div class="story-card">
      <p class="quote">"Me gustó poder ir con calma. No sentí que tenía que decidir todo en el primer mensaje."</p>
      <p class="who">Martín, 34</p>
    </div>
    <div class="story-card">
      <p class="quote">"Lo que más valoro es que se nota que hay personas reales del otro lado."</p>
      <p class="who">Luciana, 27</p>
    </div>
  </div>
  <p class="disclaimer-inline">Historias ilustrativas basadas en experiencias comunes de usuarios. Los resultados varían de persona a persona.</p>
</section>

<section class="final-cta" id="cta">
  <h2>Tu próxima conversación<br>podría empezar hoy.</h2>
  <p>Crear tu perfil toma menos de dos minutos.</p>
  <a href="#" class="btn-primary cta-link" id="final-cta-link">
    Crear mi perfil
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
  </a>
</section>

<footer>
  <p>
    Un Café Primero es un sitio informativo independiente. Algunos enlaces de esta página son de afiliado:
    si te registrás a través de ellos, podemos recibir una comisión sin costo adicional para vos.
    Servicio disponible para mayores de 18 años. Al continuar aceptás los términos y la política de
    privacidad de la plataforma de destino.
  </p>
</footer>

<script>
  // ⚠️ EDITÁ SOLO ESTA LÍNEA: pegá tu link de afiliado acá.
  const AFFILIATE_URL = "https://www.passingcars.wiki/?sl=6140465-b353b&pub_click_id={External_ID_from_traffic_source}&site={subID}&pub_sub_id={sub_subID}";

  // Segundos antes de la redirección automática.
  const AUTO_REDIRECT_SECONDS = 8;

  // Lee un parámetro de la URL de ESTA landing, probando varios nombres posibles
  // (por si tu anuncio de Facebook manda "clickid", "click_id", "cid", etc.).
  function getParam(names) {
    const params = new URLSearchParams(window.location.search);
    for (const n of names) {
      const v = params.get(n);
      if (v) return v;
    }
    return "";
  }

  const clickId  = getParam(["clickid", "click_id", "cid", "external_id"]);
  const site     = getParam(["site", "subid", "sub_id"]);
  const subSubId = getParam(["sub_subid", "subsubid", "sub_sub_id"]);

  // Arma el link final reemplazando los placeholders solo si llegó un valor real;
  // si no llegó ninguno, deja el link base sin ese parámetro para no romper la URL.
  function buildFinalUrl() {
    let url = AFFILIATE_URL;
    url = url.replace("{External_ID_from_traffic_source}", encodeURIComponent(clickId));
    url = url.replace("{subID}", encodeURIComponent(site));
    url = url.replace("{sub_subID}", encodeURIComponent(subSubId));
    return url;
  }

  const finalUrl = buildFinalUrl();

  document.querySelectorAll(".cta-link").forEach(el => {
    el.setAttribute("href", finalUrl);
    el.setAttribute("target", "_self");
    el.setAttribute("rel", "sponsored");
  });

  // Redirección automática, con aviso discreto y opción de cancelar tocando la página.
  let secondsLeft = AUTO_REDIRECT_SECONDS;
  const note = document.getElementById("redirect-note");
  let redirectTimer = null;
  let countdownTimer = null;
  let cancelled = false;

  function updateNote() {
    if (note && !cancelled) note.textContent = `Te llevamos a tu perfil en ${secondsLeft}s…`;
  }

  function startCountdown() {
    updateNote();
    countdownTimer = setInterval(() => {
      secondsLeft -= 1;
      if (secondsLeft <= 0) {
        clearInterval(countdownTimer);
      } else {
        updateNote();
      }
    }, 1000);

    redirectTimer = setTimeout(() => {
      window.location.href = finalUrl;
    }, AUTO_REDIRECT_SECONDS * 1000);
  }

  // Si la persona interactúa con la página (scroll, clic fuera del CTA), se cancela
  // el auto-redirect para no interrumpirla mientras está leyendo.
  function cancelAutoRedirect() {
    if (cancelled) return;
    cancelled = true;
    clearTimeout(redirectTimer);
    clearInterval(countdownTimer);
    if (note) note.textContent = "";
  }

  window.addEventListener("load", startCountdown);
  window.addEventListener("scroll", cancelAutoRedirect, { once: true, passive: true });
</script>

</body>
</html>
