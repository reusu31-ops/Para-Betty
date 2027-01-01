# Para-Betty
Una pequeña dedicatoria para mí princesita hermosa
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Para Betty — 2027</title>
  <style>
    :root {
      --bg: #070409;
      --paper: #f3e8e4;
      --ink: #241218;
      --accent: #9e1b32;
      --blood: #69091a;
      --neon-xo: #e11d48;
      --muted: #cbb8c2;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: "Georgia", "Times New Roman", serif;
      background:
        radial-gradient(circle at 20% 10%, rgba(225, 29, 72, 0.22), transparent 45%),
        radial-gradient(circle at 85% 20%, rgba(109, 40, 217, 0.18), transparent 45%),
        radial-gradient(circle at 50% 100%, rgba(105, 9, 26, 0.35), var(--bg) 70%);
      color: var(--paper);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      overflow-x: hidden;
      position: relative;
    }

    .vignette {
      pointer-events: none;
      position: fixed;
      inset: 0;
      box-shadow: inset 0 0 140px rgba(0, 0, 0, 0.92);
      z-index: 2;
    }

    .night-fog {
      pointer-events: none;
      position: fixed;
      inset: -20%;
      background:
        radial-gradient(ellipse at 30% 60%, rgba(158, 27, 50, 0.09), transparent 55%),
        radial-gradient(ellipse at 75% 40%, rgba(88, 28, 135, 0.09), transparent 55%);
      animation: fogDrift 16s ease-in-out infinite alternate;
      z-index: 0;
    }

    @keyframes fogDrift {
      from { transform: translate3d(-2%, -1%, 0) scale(1); }
      to { transform: translate3d(2%, 2%, 0) scale(1.06); }
    }

    .petals {
      pointer-events: none;
      position: fixed;
      inset: 0;
      overflow: hidden;
      z-index: 1;
    }

    .petal {
      position: absolute;
      top: -12%;
      width: 12px;
      height: 18px;
      border-radius: 70% 15% 70% 25%;
      background: linear-gradient(135deg, #c9184a, #590d22);
      opacity: 0.55;
      box-shadow: 0 0 8px rgba(158, 27, 50, 0.45);
      animation: fall linear infinite;
    }

    @keyframes fall {
      0% { transform: translate3d(0, -10vh, 0) rotate(0deg); }
      100% { transform: translate3d(45px, 112vh, 0) rotate(340deg); }
    }

    .deck {
      width: 100%;
      max-width: 740px;
      background: rgba(14, 7, 15, 0.78);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(225, 29, 72, 0.28);
      border-radius: 22px;
      padding: 24px 28px 28px;
      box-shadow:
        0 24px 70px rgba(0, 0, 0, 0.78),
        0 0 36px rgba(158, 27, 50, 0.16);
      position: relative;
      z-index: 3;
    }

    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 16px;
      font-size: 0.78rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: #e5a9b8;
      flex-wrap: wrap;
    }

    .tag {
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid rgba(225, 29, 72, 0.45);
      background: rgba(158, 27, 50, 0.18);
      text-shadow: 0 0 10px rgba(225, 29, 72, 0.55);
    }

    .tag-sub { color: var(--muted); opacity: 0.8; }

    .slide { display: none; line-height: 1.72; font-size: 1.05rem; }
    .slide.active { display: block; animation: fade 0.4s ease; }

    @keyframes fade {
      from { opacity: 0; transform: translateY(8px); filter: blur(2px); }
      to { opacity: 1; transform: none; filter: none; }
    }

    .card-paper {
      position: relative;
      overflow: hidden;
      background: var(--paper);
      color: var(--ink);
      border-radius: 14px;
      padding: 28px;
      box-shadow:
        inset 0 0 45px rgba(105, 9, 26, 0.14),
        0 10px 26px rgba(0, 0, 0, 0.45);
    }

    .blood-slide-strip {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 6px;
      background: linear-gradient(90deg, var(--blood), var(--neon-xo), var(--blood));
      opacity: 0.85;
    }

    .cover-card { text-align: center; }
    .eyebrow { margin: 0 0 6px; font-size: 0.75rem; letter-spacing: 0.22em; color: var(--accent); }
    .fullname { margin-top: 0; }

    .seal {
      width: 70px;
      height: 70px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #d92648, var(--blood));
      color: #fff;
      display: grid;
      place-items: center;
      font-size: 1.85rem;
      font-weight: bold;
      margin: 4px auto 14px;
      box-shadow: 0 6px 22px rgba(158, 27, 50, 0.55), inset 0 0 0 2px rgba(255, 255, 255, 0.22);
      animation: pulseSeal 3.2s ease-in-out infinite;
    }

    @keyframes pulseSeal {
      0%, 100% { box-shadow: 0 6px 22px rgba(158, 27, 50, 0.55); }
      50% { box-shadow: 0 6px 30px rgba(225, 29, 72, 0.85); }
    }

    .pills { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; margin-top: 16px; }
    .pill {
      font-size: 0.82rem;
      padding: 5px 11px;
      border-radius: 999px;
      background: rgba(105, 9, 26, 0.1);
      border: 1px solid rgba(158, 27, 50, 0.28);
      color: var(--ink);
    }

    h1, h2 { margin-top: 0; text-align: center; }
    h2 { animation: subtleFlicker 7s infinite; }

    @keyframes subtleFlicker {
      0%, 96%, 100% { opacity: 1; }
      97% { opacity: 0.72; }
      98% { opacity: 0.96; }
      99% { opacity: 0.65; }
    }

    blockquote {
      margin: 18px 0 0;
      padding: 10px 14px;
      border-left: 3px solid var(--accent);
      background: rgba(158, 27, 50, 0.06);
      border-radius: 0 8px 8px 0;
    }

    .video-card { text-align: center; }
    .video-note { margin: 0 0 14px; color: #4d2934; font-style: italic; font-size: 0.95rem; }

    .video-frame {
      position: relative;
      width: 100%;
      max-width: 390px;
      margin: 0 auto;
      aspect-ratio: 9 / 16;
      border-radius: 12px;
      overflow: hidden;
      background: #080408;
      border: 1px solid rgba(225, 29, 72, 0.45);
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.55);
    }

    .video-frame video,
    .video-frame canvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .video-frame video { display: none; z-index: 2; }
    .video-frame.has-video video { display: block; }
    .video-frame.has-video canvas { display: none; }

    .action-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin-top: 14px;
    }

    .galaxy-box {
      position: relative;
      overflow: hidden;
      text-align: center;
      padding: 26px;
      border-radius: 14px;
      background:
        radial-gradient(circle at 50% 15%, rgba(225, 29, 72, 0.25), transparent 55%),
        radial-gradient(circle, #24102c 0%, #07040a 78%);
      border: 1px solid rgba(225, 29, 72, 0.25);
    }

    .xo-watermark {
      position: absolute;
      right: 14px;
      bottom: 6px;
      font-size: 3.4rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      color: rgba(225, 29, 72, 0.12);
      pointer-events: none;
      user-select: none;
    }

    .traits {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 10px;
      margin: 16px 0;
      text-align: left;
    }

    .trait {
      background: rgba(158, 27, 50, 0.16);
      border-left: 3px solid var(--neon-xo);
      padding: 10px 12px;
      border-radius: 8px;
      font-size: 0.95rem;
    }

    .signature { color: var(--muted); font-style: italic; }

    .controls {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 20px;
      gap: 12px;
    }

    button, .file-label {
      background: linear-gradient(135deg, var(--neon-xo), var(--blood));
      color: #fff;
      border: none;
      padding: 10px 18px;
      border-radius: 999px;
      font-size: 0.95rem;
      cursor: pointer;
      box-shadow: 0 4px 16px rgba(225, 29, 72, 0.35);
      transition: transform 0.15s ease, box-shadow 0.2s ease;
      display: inline-block;
    }

    button.secondary {
      background: rgba(36, 18, 24, 0.9);
      border: 1px solid rgba(225, 29, 72, 0.45);
    }

    button:hover:not(:disabled), .file-label:hover {
      transform: translateY(-1px);
      box-shadow: 0 6px 22px rgba(225, 29, 72, 0.55);
    }

    button:disabled { opacity: 0.35; cursor: default; box-shadow: none; }
    .counter { color: var(--muted); font-size: 0.9rem; }

    @media (max-width: 520px) {
      .deck { padding: 18px; }
      .card-paper { padding: 20px; }
    }
  </style>
</head>
<body>
  <div class="petals" id="petals" aria-hidden="true"></div>
  <div class="night-fog" aria-hidden="true"></div>
  <div class="vignette" aria-hidden="true"></div>

  <main class="deck" aria-label="Carta en diapositivas para Betty">
    <div class="top-bar">
      <span class="tag">🌹 XO · NOCTURNE · 2027</span>
      <span class="tag-sub">Slide 01 / Dark Passenger Edition</span>
    </div>

    <!-- 1. Portada -->
    <div class="slide active">
      <div class="card-paper cover-card">
        <div class="blood-slide-strip" title="Blood Slide #01"></div>
        <div class="seal">B</div>
        <p class="eyebrow">ROSE &amp; CRIMSON ARCHIVE</p>
        <h1>Betty</h1>
        <p class="fullname"><strong>Gloria Beatriz Fagoaga González</strong></p>
        <p>Una carta en diapositivas para cerrar el año y empezar el <strong>2027</strong> 🌹🌠</p>
        <div class="pills">
          <span class="pill">🥀 Rosas</span>
          <span class="pill">🩸 Dexter</span>
          <span class="pill">🕯️ Terror</span>
          <span class="pill">🎶 The Weeknd</span>
        </div>
      </div>
    </div>

    <!-- 2. El comienzo -->
    <div class="slide">
      <div class="card-paper">
        <div class="blood-slide-strip"></div>
        <h2>El comienzo</h2>
        <p>Gloria Beatriz Fagoaga González, más conocida por Betty, es esa personita que un día apareció ante mis ojos, de la forma más inesperada y espontánea posible, y fue una emoción arrolladora que hasta ese momento no conocía. Pasaron los días y pensé tanto en ella, día a día, que se convirtió en una meta, pero más que una meta, un sueño. Luego de darle tantas vueltas en mi cabeza, sin decidirme si hablarle o no, un día llegué a su aula, cogí una silla y con un descaro que ni yo conocía de mí, me senté a su lado. Ella me dijo "hola" y fue como un tren pasando a millón enfrente de mí, las palabras sobran.</p>
      </div>
    </div>

    <!-- 3. El mensaje y el WoW -->
    <div class="slide">
      <div class="card-paper">
        <div class="blood-slide-strip"></div>
        <h2>El mensaje y el WoW</h2>
        <p>Seguí yendo a su aula todos los días hasta que una noche me escribió por Insta por donde nos seguíamos mutuamente; esa noche estaba yo ocupado y no pude responderle al momento. A la mañana siguiente revisé el móvil, vi el mensaje y solo pude resignarme en la hora en la que nací. 😂</p>
        <p>¡Qué comebasura! Me dije, y me dijo mi hermano: la chica de la que me enamoré perdidamente me había escrito y yo ocupado jugando World of Warcraft, FINAL. Entre brincos de alegría y golpes de rabia le respondí y seguimos hablando por Instagram y luego por WhatsApp, el resto es historia. 🤩</p>
      </div>
    </div>

    <!-- 4. La verde -->
    <div class="slide">
      <div class="card-paper">
        <div class="blood-slide-strip"></div>
        <h2>La verde</h2>
        <p>Cada día iba a su aula, a seguir conociendo a la increíble mujer que tenía enfrente, a la mujer inigualable que, sin pensarlo mucho, había conocido y enamorado. Tuvimos nuestra primera cita donde hubo una clara química y conexión entre nosotros. Quizás no compartíamos todos nuestros gustos, pero con tal de conocerla más y quererla más, yo me abría a cosas que jamás pensé hacer ni experimentar.</p>
        <p>En nuestra tercera salida le hablé sobre nuestra posible relación romántica, y ella nerviosa pero firme y segura como es me dio la verde como se dice en la calle. 😂 Ese fue uno de los mejores días de mi vida. Se convirtió en mi pareja, mi novia, mi jeva, mi pocha, mi compañera de días y ratos, se convirtió en <strong>MI VIDA</strong>. ❤️</p>
      </div>
    </div>

    <!-- 5. En el momento exacto -->
    <div class="slide">
      <div class="card-paper">
        <div class="blood-slide-strip"></div>
        <h2>En el momento exacto</h2>
        <p>Sinceramente creo que cada persona llega a la vida de otra en un momento en específico. Ella llegó a mi vida en el peor momento de mi vida, después de perder a mis mejores amigos; yo también llegué en un punto bajo, ella había perdido a un familiar tan querido como lo es una abuelita. No sabe lo bien que me hizo conocerla y pasar esos ratos con ella, me olvidaba por completo el calvario que había pasado hace unos meses. 💔</p>
      </div>
    </div>

    <!-- 6. Deseos para 2027 -->
    <div class="slide">
      <div class="card-paper">
        <div class="blood-slide-strip"></div>
        <h2>Deseos para 2027</h2>
        <p>Mi mayor deseo para este 2027 es que esa personita muuuy especial e importante para mí siga a mi lado por mucho tiempo más y podamos compartir nuestras vidas juntos. Tengo unas ganas indescriptibles de abrazarla, besarla, amarla, verla, adorarla, cuidarla, acariciarla, quererla, guiarla y hacerla reír... que no caben en este cuerpo diminuto. Aunque solo llevamos poco más de una semana como pareja, para mí han sido los mejores días de este año. 🫶🏻</p>
        <blockquote>"Ella, ella, tiene los ojos más bonitos del mundo y en un segundo me llegó a lo profundo. Ella, ella, ella es más bella que una luna desnuda, de una orilla a otra es el mar que me inunda." — <em>Descemer Bueno</em></blockquote>
      </div>
    </div>

    <!-- 7. Vídeo (After Hours / Galaxia Betty) -->
    <div class="slide">
      <div class="card-paper video-card">
        <div class="blood-slide-strip"></div>
        <h2>After Hours · Nuestro Vídeo 🖤</h2>
        <p class="video-note" id="videoStatus">
          Galaxia animada lista. Si subes <code>video_1.mp4</code> junto al HTML se reproducirá sola, o puedes elegirla desde tu móvil.
        </p>

        <div class="video-frame" id="videoFrame">
          <canvas id="galaxyCanvas"></canvas>
          <video id="localVideo" controls preload="metadata" playsinline>
            <source src="./video_1.mp4" type="video/mp4" />
          </video>
        </div>

        <div class="action-row">
          <label class="file-label" for="videoPicker">Cargar video_1.mp4</label>
          <button type="button" class="secondary" id="replayBtn">Repetir galaxia</button>
        </div>
        <input id="videoPicker" type="file" accept="video/mp4,video/*" hidden />
      </div>
    </div>

    <!-- 8. Ella es Beatriz -->
    <div class="slide">
      <div class="galaxy-box">
        <div class="xo-watermark">XO</div>
        <h2>Ella es Beatriz</h2>
        <div class="traits">
          <div class="trait"><strong>Benevolente:</strong> cálida y generosa sin esperar nada a cambio.</div>
          <div class="trait"><strong>Empática:</strong> capta rápido el estado de ánimo y escucha sin juzgar.</div>
          <div class="trait"><strong>Auténtica:</strong> se muestra tal como es, con luces y sombras.</div>
          <div class="trait"><strong>Tenaz:</strong> no se rinde a la primera.</div>
          <div class="trait"><strong>Resiliente:</strong> absorbe los golpes y vuelve a ponerse de pie.</div>
          <div class="trait"><strong>Ingeniosa:</strong> salidas creativas sobre la marcha.</div>
          <div class="trait"><strong>Zelosa (en el buen sentido):</strong> cuida con intensidad lo que ama.</div>
        </div>
        <p>Ella eres tú, mi vida. Te quiero un bulto. ¡Feliz Fin de Año y Feliz Año Nuevo 2027! 🌹🌠</p>
        <p class="signature">Hoy y siempre estoy y estaré contigo (Your boy)</p>
      </div>
    </div>

    <div class="controls">
      <button type="button" id="prevBtn" onclick="move(-1)">Anterior</button>
      <span class="counter" id="counter">1 / 8</span>
      <button type="button" id="nextBtn" onclick="move(1)">Siguiente</button>
    </div>
  </main>

  <script>
    const slides = [...document.querySelectorAll('.slide')];
    const counterEl = document.getElementById('counter');
    const tagSubEl = document.querySelector('.tag-sub');
    const prevBtn = document.getElementById('prevBtn');
    const nextBtn = document.getElementById('nextBtn');
    const frame = document.getElementById('videoFrame');
    const localVideo = document.getElementById('localVideo');
    const picker = document.getElementById('videoPicker');
    const replayBtn = document.getElementById('replayBtn');
    const statusEl = document.getElementById('videoStatus');
    const canvas = document.getElementById('galaxyCanvas');
    const ctx = canvas.getContext('2d');

    let idx = 0;
    let animStart = null;
    let rafId = null;
    let objectUrl = null;

    // Intenta detectar si ./video_1.mp4 existe en el servidor
    localVideo.addEventListener('loadedmetadata', () => {
      frame.classList.add('has-video');
      cancelAnimationFrame(rafId);
      statusEl.textContent = 'Vídeo local detectado: video_1.mp4';
    });

    localVideo.addEventListener('error', () => {
      frame.classList.remove('has-video');
      if (idx === 6) startGalaxy();
    });

    function resizeCanvas() {
      const rect = frame.getBoundingClientRect();
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = Math.max(1, Math.floor(rect.width * dpr));
      canvas.height = Math.max(1, Math.floor(rect.height * dpr));
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    function drawGalaxy(now) {
      if (frame.classList.contains('has-video')) return;
      if (!animStart) animStart = now;
      const t = ((now - animStart) / 1000) % 16;

      const rect = frame.getBoundingClientRect();
      const w = rect.width;
      const h = rect.height;

      ctx.fillStyle = '#070409';
      ctx.fillRect(0, 0, w, h);

      // Estrellas
      for (let i = 0; i < 50; i++) {
        const sx = ((i * 137) % 1000) / 1000 * w;
        const sy = ((i * 271) % 1000) / 1000 * h;
        const a = 0.25 + 0.55 * Math.abs(Math.sin(now * 0.0012 + i));
        ctx.fillStyle = `rgba(255, 232, 240, ${a})`;
        ctx.fillRect(sx, sy, 1.5, 1.5);
      }

      const cx = w / 2;
      const cy = h * 0.43;
      const morph = t < 6 ? 0 : t < 10 ? (t - 6) / 4 : 1;

      // Espiral galáctica en líneas
      const arms = 3;
      const points = 170;
      for (let a = 0; a < arms; a++) {
        for (let i = 0; i < points; i++) {
          const frac = i / points;
          const angle = frac * 7.2 + (a * Math.PI * 2) / arms + now * 0.0007;
          const radius = frac * Math.min(w, h) * 0.42;
          const gx = cx + Math.cos(angle) * radius * 1.1;
          const gy = cy + Math.sin(angle) * radius * 0.55;
          const len = 6 + (1 - frac) * 18;
          const alpha = (1 - morph * 0.88) * (0.25 + frac * 0.65);

          ctx.strokeStyle = i % 6 === 0
            ? `rgba(225, 29, 72, ${alpha})`
            : `rgba(243, 232, 228, ${alpha})`;
          ctx.lineWidth = 1.4;
          ctx.beginPath();
          ctx.moveTo(gx - len * 0.5, gy);
          ctx.lineTo(gx + len * 0.5, gy);
          ctx.stroke();
        }
      }

      // Transición a silueta de líneas
      if (morph > 0.15) {
        const rows = 54;
        const top = h * 0.14;
        const height = h * 0.62;
        for (let r = 0; r < rows; r++) {
          const y = top + (r / rows) * height;
          const ny = (r / rows) * 2 - 1;
          const halfW = Math.sqrt(Math.max(0, 1 - ny * ny * 0.84)) * (w * 0.34);
          const jitter = Math.sin(r * 1.9 + now * 0.003) * 10 * (1 - morph);
          const alpha = Math.max(0, (morph - 0.15) / 0.85) * 0.78;
          ctx.strokeStyle = `rgba(243, 232, 228, ${alpha})`;
          ctx.lineWidth = 1.5;
          ctx.beginPath();
          ctx.moveTo(cx - halfW + jitter, y);
          ctx.lineTo(cx + halfW - jitter, y);
          ctx.stroke();
        }
      }

      // Nombre "Betty" al final
      if (t > 10.5) {
        const alpha = Math.min(1, (t - 10.5) / 1.8);
        ctx.save();
        ctx.globalAlpha = alpha;
        ctx.fillStyle = '#fff3f6';
        ctx.font = 'italic 600 36px "Georgia", serif';
        ctx.textAlign = 'center';
        ctx.fillText('Betty', cx, h * 0.89);
        ctx.restore();
      }

      if (idx === 6) {
        rafId = requestAnimationFrame(drawGalaxy);
      }
    }

    function startGalaxy() {
      cancelAnimationFrame(rafId);
      resizeCanvas();
      rafId = requestAnimationFrame(drawGalaxy);
    }

    function render() {
      slides.forEach((s, i) => s.classList.toggle('active', i === idx));
      counterEl.textContent = `${idx + 1} / ${slides.length}`;
      if (tagSubEl) {
        tagSubEl.textContent = `Slide ${String(idx + 1).padStart(2, '0')} / Dark Passenger Edition`;
      }
      prevBtn.disabled = idx === 0;
      nextBtn.disabled = idx === slides.length - 1;

      if (idx === 6) {
        if (frame.classList.contains('has-video')) {
          localVideo.play().catch(() => {});
        } else {
          startGalaxy();
        }
      } else {
        localVideo.pause();
        cancelAnimationFrame(rafId);
      }
    }

    function move(d) {
      idx = Math.max(0, Math.min(slides.length - 1, idx + d));
      render();
    }

    document.addEventListener('keydown', (e) => {
      if (e.key === 'ArrowRight') move(1);
      if (e.key === 'ArrowLeft') move(-1);
    });

    picker.addEventListener('change', (e) => {
      const file = e.target.files?.[0];
      if (!file) return;
      if (objectUrl) URL.revokeObjectURL(objectUrl);
      objectUrl = URL.createObjectURL(file);
      localVideo.src = objectUrl;
      frame.classList.add('has-video');
      cancelAnimationFrame(rafId);
      statusEl.textContent = `Reproduciendo: ${file.name}`;
      localVideo.play().catch(() => {});
    });

    replayBtn.addEventListener('click', () => {
      frame.classList.remove('has-video');
      localVideo.pause();
      animStart = performance.now();
      statusEl.textContent = 'Galaxia reiniciada.';
      startGalaxy();
    });

    window.addEventListener('resize', () => {
      if (idx === 6 && !frame.classList.contains('has-video')) {
        resizeCanvas();
      }
    });

    (function spawnPetals() {
      const container = document.getElementById('petals');
      if (!container) return;
      for (let i = 0; i < 18; i++) {
        const petal = document.createElement('span');
        petal.className = 'petal';
        petal.style.left = `${Math.random() * 100}%`;
        petal.style.animationDuration = `${7 + Math.random() * 8}s`;
        petal.style.animationDelay = `${-Math.random() * 10}s`;
        petal.style.transform = `scale(${0.7 + Math.random() * 0.85})`;
        container.appendChild(petal);
      }
    })();

    render();
  </script>
</body>
</html>
