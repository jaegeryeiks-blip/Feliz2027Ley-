<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Feliz 2027, My Tiny Ley ✮</title>
  <style>
    :root {
      --bg1: #16092b;
      --bg2: #351159;
      --card: rgba(255, 255, 255, 0.09);
      --border: rgba(255, 255, 255, 0.2);
      --pink: #ff5ca8;
      --peach: #ffae6d;
      --soft: #f5e6ff;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      font-family: system-ui, -apple-system, sans-serif;
      background: radial-gradient(circle at top, var(--bg2), var(--bg1) 75%);
      color: #fff;
      overflow-x: hidden;
      padding: 20px 14px 60px;
    }
    #fxCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
    }
    .float-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 1;
      overflow: hidden;
    }
    .nick-chip {
      position: absolute;
      pointer-events: auto;
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.24);
      backdrop-filter: blur(6px);
      color: var(--soft);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      cursor: pointer;
      user-select: none;
      transition: transform 0.2s ease, background 0.2s ease;
      animation: drift var(--dur, 9s) ease-in-out infinite alternate;
    }
    .nick-chip:hover { transform: scale(1.12); background: rgba(255, 92, 168, 0.35); }
    @keyframes drift {
      from { transform: translateY(0px) rotate(-2deg); }
      to { transform: translateY(-18px) rotate(3deg); }
    }
    .wrap {
      position: relative;
      z-index: 2;
      max-width: 540px;
      margin: 0 auto;
      display: grid;
      gap: 16px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      backdrop-filter: blur(14px);
      border-radius: 24px;
      padding: 24px 20px;
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.38);
    }
    .hero { text-align: center; }
    .glyphs { letter-spacing: 6px; color: #ffd6f0; font-size: 1rem; margin-bottom: 8px; }
    h1 { font-size: 1.9rem; line-height: 1.15; margin-bottom: 10px; }
    .sub { color: var(--soft); line-height: 1.55; font-size: 0.98rem; }
    .btn-row { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; margin-top: 18px; }
    button {
      border: none;
      border-radius: 999px;
      padding: 12px 20px;
      font-weight: 700;
      font-size: 0.95rem;
      cursor: pointer;
      color: #fff;
      background: linear-gradient(135deg, var(--pink), var(--peach));
      transition: transform 0.15s ease;
    }
    button.secondary {
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.25);
    }
    button:active { transform: scale(0.95); }
    .toast {
      margin-top: 12px;
      min-height: 22px;
      color: #ffe39f;
      font-size: 0.92rem;
      text-align: center;
    }
    .hidden { display: none; }
    h2 { font-size: 1.25rem; margin-bottom: 10px; color: #ffd8f0; }
    .letter p { margin-bottom: 12px; line-height: 1.65; color: #f8efff; font-size: 0.97rem; }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
      margin-top: 10px;
    }
    .photo-card {
      background: rgba(0, 0, 0, 0.25);
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 18px;
      overflow: hidden;
    }
    .photo-card img {
      width: 100%;
      height: 190px;
      object-fit: cover;
      display: block;
      background: rgba(255, 255, 255, 0.06);
    }
    .photo-cap { padding: 10px 12px; }
    .photo-cap strong { display: block; font-size: 0.95rem; color: #fff; }
    .photo-cap span { font-size: 0.82rem; color: #e4c9ff; }
    .quiz-opt {
      display: block;
      width: 100%;
      text-align: left;
      margin-top: 8px;
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.2);
    }
    .final-box {
      text-align: center;
      border: 1px solid rgba(255, 174, 109, 0.55);
      background: linear-gradient(160deg, rgba(255, 92, 168, 0.22), rgba(255, 174, 109, 0.12));
    }
  </style>
</head>
<body>
  <canvas id="fxCanvas"></canvas>
  <div class="float-layer" id="floatLayer"></div>

  <main class="wrap">
    <section class="card hero">
      <div class="glyphs">✮ 𖦹 ✦ ✧ ⋆ ˚｡♡</div>
      <h1>Feliz 2027, My Tiny Ley</h1>
      <p class="sub">
        Toca los apodos que flotan, dispara fuegos artificiales y abre tu paquete completo de amor + micro-caos.
      </p>
      <div class="btn-row">
        <button id="openBtn" type="button">Toca para recibir el 2027 ✮</button>
        <button id="fireBtn" class="secondary" type="button">Fuegos 𖦹</button>
        <button id="musicBtn" class="secondary" type="button">▶ Música</button>
      </div>
      <div class="toast" id="toast">Tip: toca cualquiera de mis apodos flotantes.</div>
      <!-- Sube cancion.mp3 a tu repo si quieres música local -->
      <audio id="bgAudio" src="cancion.mp3" loop preload="none"></audio>
    </section>

    <div id="content" class="hidden">
      <section class="card letter">
        <h2>Carta oficial del comité de fans de Ley ✧</h2>
        <p>Mi Tiny Ley,</p>
        <p>
          Empezar este 2027 contigo se siente como ganar el premio mayor sin haber comprado boleto...
          o como cuando crees que todo está normal y de repente llega una microbia chiquita a robarte
          la paz, la sonrisa y media cabeza.
        </p>
        <p>
          Gracias por aguantar mis ocurrencias, por cada risa que se nos sale sin avisar y por hacer
          que hasta los días más random tengan historia. Prometo seguir siendo tu fan número uno,
          tu apoyo en lo serio y tu cómplice en lo absurdo.
        </p>
        <p>
          Que este año nos traiga salud, metas cumplidas, abrazos largos y cero dramas innecesarios.
        </p>
      </section>

      <section class="card">
        <h2>Álbum de edición limitada ✮</h2>
        <div class="gallery">
          <article class="photo-card">
            <img src="foto1.jpg" alt="Foto 1" onerror="this.style.background='#4a1d6e'" />
            <div class="photo-cap">
              <strong>La microbia más cute 𖦹</strong>
              <span>Mi Microbia · Archivo 2027</span>
            </div>
          </article>
          <article class="photo-card">
            <img src="foto2.jpg" alt="Foto 2" onerror="this.style.background='#5c1f5c'" />
            <div class="photo-cap">
              <strong>Corazón de bolsillo ✦</strong>
              <span>Mi Cosaron · Día favorito</span>
            </div>
          </article>
          <article class="photo-card">
            <img src="foto3.jpg" alt="Foto 3" onerror="this.style.background='#3b2266'" />
            <div class="photo-cap">
              <strong>Modo Xaxa activado ✧</strong>
              <span>Mi Xaxa · Pura risa</span>
            </div>
          </article>
          <article class="photo-card">
            <img src="foto4.jpg" alt="Foto 4" onerror="this.style.background='#63284d'" />
            <div class="photo-cap">
              <strong>Siempre mi persona ⋆</strong>
              <span>My Dear · Rumbo a más</span>
            </div>
          </article>
        </div>
      </section>

      <section class="card">
        <h2>Mini-juego: ¿Qué tanto sabes de este 2027? ˚｡</h2>
        <p class="sub" id="qText"></p>
        <div id="qOptions"></div>
        <div class="toast" id="qFeedback"></div>
      </section>

      <section class="card final-box">
        <h2>Veredicto final ✮♡</h2>
        <p class="sub">
          Sin importar cuántos chistes malos suelte, este 2027 mi lugar favorito sigue siendo contigo,
          <strong>My Tiny Ley</strong>.
        </p>
      </section>
    </div>
  </main>

  <script>
    const nicknames = [
      { label: "Mi Cosaron 𖦹", msg: "Mi Cosaron: late más fuerte cuando te conectas." },
      { label: "My Tiny ✦", msg: "My Tiny: chiquita en tamaño, gigante en importancia." },
      { label: "Mi Microbia ✧", msg: "Mi Microbia: infección benigna que no quiero curar." },
      { label: "Mi Ley ✮", msg: "Mi Ley: la única regla que sí me gusta cumplir." },
      { label: "Mi Xaxa ⋆", msg: "Mi Xaxa: modo carcajada desbloqueado." },
      { label: "Muy Dear ˚｡", msg: "Muy Dear: de lo más valioso que me dejó el camino." }
    ];

    const layer = document.getElementById("floatLayer");
    const toast = document.getElementById("toast");

    nicknames.forEach((item, i) => {
      const el = document.createElement("button");
      el.type = "button";
      el.className = "nick-chip";
      el.textContent = item.label;
      el.style.left = `${8 + ((i * 17) % 74)}%`;
      el.style.top = `${10 + ((i * 23) % 72)}%`;
      el.style.setProperty("--dur", `${7 + (i % 4) * 2}s`);
      el.addEventListener("click", (e) => {
        toast.textContent = item.msg;
        spawnBurst(e.clientX, e.clientY, 18);
      });
      layer.appendChild(el);
    });

    // Fuegos artificiales en canvas
    const canvas = document.getElementById("fxCanvas");
    const ctx = canvas.getContext("2d");
    let particles = [];

    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    window.addEventListener("resize", resize);
    resize();

    function spawnBurst(x, y, count = 36) {
      const palette = ["#ff5ca8", "#ffae6d", "#ffe39f", "#b983ff", "#7cf4ff"];
      const glyphs = ["✮", "𖦹", "✦", "✧", "•"];
      for (let i = 0; i < count; i++) {
        const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.3;
        const speed = 1.6 + Math.random() * 4.2;
        particles.push({
          x, y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed,
          life: 1,
          decay: 0.014 + Math.random() * 0.015,
          color: palette[Math.floor(Math.random() * palette.length)],
          glyph: glyphs[Math.floor(Math.random() * glyphs.length)],
          size: 12 + Math.random() * 10
        });
      }
    }

    function loop() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      particles = particles.filter((p) => p.life > 0);
      for (const p of particles) {
        p.x += p.vx;
        p.y += p.vy;
        p.vy += 0.05;
        p.life -= p.decay;
        ctx.globalAlpha = Math.max(0, p.life);
        ctx.fillStyle = p.color;
        ctx.font = `${p.size}px system-ui, sans-serif`;
        ctx.fillText(p.glyph, p.x, p.y);
      }
      ctx.globalAlpha = 1;
      requestAnimationFrame(loop);
    }
    loop();

    document.getElementById("fireBtn").addEventListener("click", () => {
      spawnBurst(canvas.width * 0.3, canvas.height * 0.35, 34);
      spawnBurst(canvas.width * 0.72, canvas.height * 0.28, 34);
    });

    document.getElementById("openBtn").addEventListener("click", (e) => {
      document.getElementById("content").classList.remove("hidden");
      e.target.textContent = "¡Feliz 2027! ✮♡";
      spawnBurst(canvas.width * 0.5, canvas.height * 0.35, 55);
    });

    const audio = document.getElementById("bgAudio");
    const musicBtn = document.getElementById("musicBtn");
    musicBtn.addEventListener("click", async () => {
      if (audio.paused) {
        try {
          await audio.play();
          musicBtn.textContent = "❚❚ Pausar";
        } catch {
          toast.textContent = "Sube un archivo cancion.mp3 a tu repo para activar el audio.";
        }
      } else {
        audio.pause();
        musicBtn.textContent = "▶ Música";
      }
    });

    // Mini-juego de preguntas
    const questions = [
      {
        q: "1/3 · ¿Cuál es el diagnóstico oficial de Ley este 2027?",
        opts: ["Microbia de alta ternura", "Error 404 sin solución", "Planeta en órbita"],
        ok: 0,
        note: "¡Correcto! Cero cura, solo abrazos."
      },
      {
        q: "2/3 · Si nos toca elegir plan este año, ¿qué gana?",
        opts: ["Estar juntos y reírnos de todo", "Hacer impuestos", "Dormir separados"],
        ok: 0,
        note: "Obvio. Con eso ya ganamos el 2027."
      },
      {
        q: "3/3 · ¿Quién manda en este vínculo?",
        opts: ["El algoritmo", "My Tiny Ley (con sobornos de cariño)", "Nadie"],
        ok: 1,
        note: "Sabia decisión. Te quiero un montón."
      }
    ];

    let qIdx = 0;
    const qText = document.getElementById("qText");
    const qOptions = document.getElementById("qOptions");
    const qFeedback = document.getElementById("qFeedback");

    function renderQ() {
      const item = questions[qIdx];
      qText.textContent = item.q;
      qOptions.innerHTML = "";
      qFeedback.textContent = "";
      item.opts.forEach((opt, i) => {
        const b = document.createElement("button");
        b.type = "button";
        b.className = "quiz-opt";
        b.textContent = opt;
        b.addEventListener("click", () => {
          qFeedback.textContent = item.note;
          spawnBurst(canvas.width * 0.5, canvas.height * 0.65, 24);
          setTimeout(() => {
            qIdx = (qIdx + 1) % questions.length;
            renderQ();
          }, 1300);
        });
        qOptions.appendChild(b);
      });
    }
    renderQ();
  </script>
</body>
</html>
