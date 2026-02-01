# 1-A-o-
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Feliz 1 Año Nayeli ❤️</title>
<style>
  :root{
    --bg:#050005;
    --card-bg:linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.01));
    --accent:#ff6b9a;
    --text:#fff;
    --muted:rgba(255,255,255,0.7);
  }

  *{box-sizing:border-box}
  body{
    margin:0;
    font-family: "Segoe UI", Roboto, Arial, sans-serif;
    background: radial-gradient(1200px 600px at 10% 10%, rgba(255,107,154,0.06), transparent),
                radial-gradient(1000px 500px at 90% 90%, rgba(0,149,255,0.03), transparent),
                var(--bg);
    color:var(--text);
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    text-align:center;
    overflow-x:hidden;
    padding-bottom:40px;
  }

  header{padding:20px 16px 10px}
  h1{
    margin:0;
    font-size:1.8rem;
    letter-spacing:0.4px;
  }

  .meta{
    margin-top:6px;
    color:var(--muted);
    font-size:0.95rem;
  }

  main{
    max-width:940px;
    margin:18px auto;
    padding:0 16px;
  }

  #contador{
    margin:18px auto;
    font-size:1rem;
    background:var(--card-bg);
    display:inline-block;
    padding:10px 16px;
    border-radius:10px;
    color:var(--text);
    box-shadow:0 6px 18px rgba(0,0,0,0.6);
  }

  .mensaje{
    margin:18px auto;
    max-width:760px;
    font-size:1.05rem;
    line-height:1.6;
    padding:18px;
    background:rgba(255,255,255,0.02);
    border-radius:12px;
    color:var(--text);
  }

  .controls{
    display:flex;
    gap:12px;
    justify-content:center;
    margin-top:12px;
    flex-wrap:wrap;
  }

  .btn{
    appearance:none;
    border:2px solid transparent;
    background:linear-gradient(90deg,var(--accent), #ff8db8);
    color:#fff;
    padding:10px 16px;
    border-radius:10px;
    font-weight:600;
    cursor:pointer;
    box-shadow:0 8px 20px rgba(0,0,0,0.45);
  }
  .btn.secondary{
    background:transparent;
    border:1px solid rgba(255,255,255,0.08);
  }
  .btn:focus{outline:3px solid rgba(255,107,154,0.22); outline-offset:3px}

  .galeria{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:14px;
    justify-items:center;
    margin-top:20px;
  }
  .galeria figure{
    margin:0;
    width:100%;
    max-width:260px;
    background:rgba(255,255,255,0.02);
    border-radius:14px;
    overflow:hidden;
    box-shadow:0 10px 30px rgba(0,0,0,0.6);
  }
  .galeria img{
    display:block;
    width:100%;
    height:auto;
    transform-origin:center;
    transition:transform .35s ease;
  }
  .galeria figure:hover img{ transform:scale(1.04) }

  figcaption{
    padding:8px 10px;
    text-align:left;
    font-size:0.86rem;
    color:var(--muted);
  }

  /* corazones (rendimiento: usan transform). */
  .heart{
    position:fixed;
    top:-40px;
    font-size:20px;
    pointer-events:none;
    will-change:transform,opacity;
    transform:translateY(-10px) scale(1);
    opacity:0.95;
    filter:drop-shadow(0 6px 14px rgba(0,0,0,0.55));
  }

  @media (max-width:900px){
    .galeria{grid-template-columns:repeat(2,1fr)}
  }
  @media (max-width:560px){
    h1{font-size:1.4rem}
    .galeria{grid-template-columns:repeat(1,1fr)}
    .mensaje{font-size:1rem}
    .btn{padding:10px 14px}
  }

  /* Respect user preference: reduce motion */
  @media (prefers-reduced-motion: reduce){
    .heart{display:none}
    .galeria img{transition:none}
  }
</style>
</head>
<body>
<header>
  <h1>Feliz 1 Año, Nayeli ❤️</h1>
  <div class="meta">Una carta pequeña hecha con mucho cariño — toca o pulsa el botón para leerla</div>
</header>

<main>
  <div id="contador" role="status" aria-live="polite" aria-atomic="true">Calculando...</div>

  <section class="mensaje" id="texto" role="region" aria-live="polite" aria-atomic="true">
    Toca el botón para leer mi carta...
  </section>

  <div class="controls" role="group" aria-label="Controles de la carta">
    <button id="revelar" class="btn" aria-controls="texto" aria-pressed="false">Leer carta</button>
    <button id="repetir" class="btn secondary" aria-controls="texto">Repetir carta</button>
  </div>

  <section class="galeria" aria-label="Galería de fotos">
    <figure>
      <img src="foto1.jpg" alt="Nayeli y yo sonriendo en el parque" loading="lazy">
      <figcaption>Recordando aquel día en el parque</figcaption>
    </figure>
    <figure>
      <img src="foto2.jpg" alt="Nuestra primera salida juntos" loading="lazy">
      <figcaption>Nuestra primera salida</figcaption>
    </figure>
    <figure>
      <img src="foto3.jpg" alt="Un abrazo que nunca olvidaré" loading="lazy">
      <figcaption>Tu abrazo</figcaption>
    </figure>
    <figure>
      <img src="foto4.jpg" alt="Atardecer juntos" loading="lazy">
      <figcaption>Atardecer contigo</figcaption>
    </figure>
    <figure>
      <img src="foto5.jpg" alt="Riendo juntos" loading="lazy">
      <figcaption>Risas compartidas</figcaption>
    </figure>
  </section>
</main>

<script>
/* ---------- CONFIGURACIÓN ---------- */
/* Fecha de inicio: cambia aquí si quieres usar otra fecha/hora.
   Use 'Z' si prefieres hora UTC: "2025-02-03T00:00:00Z"
   Sin 'Z' se interpreta en la zona horaria local del visitante. */
const START_DATE_ISO = "2025-02-03T00:00:00"; // modificar si se desea

/* Mensajes de la carta */
const mensajes = [
  "Nayeli, hoy cumplimos un año y todavía siento mariposas cuando te veo.",
  "Eres la mejor parte de mis días, mi paz y mi felicidad.",
  "Gracias por cada risa, cada abrazo y cada momento juntos.",
  "No necesito nada más en este mundo si te tengo a ti.",
  "Prometo seguir eligiéndote todos los días de mi vida.",
  "Te amo con todo mi corazón. — Marco ❤️"
];

/* ---------- ACCESIBILIDAD / ESTADOS ---------- */
const textoEl = document.getElementById("texto");
const contadorEl = document.getElementById("contador");
const revelarBtn = document.getElementById("revelar");
const repetirBtn = document.getElementById("repetir");

let indexMensaje = 0;
let cartaLeida = false;

/* Mostrar siguiente mensaje (se usa por botón/teclado) */
function mostrarSiguienteMensaje(){
  if(indexMensaje < mensajes.length){
    textoEl.textContent = mensajes[indexMensaje];
    indexMensaje++;
    // actualizar estado aria
    revelarBtn.setAttribute("aria-pressed", "false");
    if(indexMensaje >= mensajes.length){
      // último mensaje mostrado
      revelarBtn.setAttribute("aria-pressed","true");
      revelarBtn.textContent = "Carta leída";
      cartaLeida = true;
    }
  }
}

/* Reiniciar la carta para poder repetir */
function reiniciarCarta(){
  indexMensaje = 0;
  cartaLeida = false;
  textoEl.textContent = "Toca el botón para leer mi carta...";
  revelarBtn.textContent = "Leer carta";
  revelarBtn.setAttribute("aria-pressed","false");
  revelarBtn.focus();
}

/* Soporte por teclado: Enter o Espacio en el botón ya funciona por defecto.
   También permitir teclas globales (opcional): R para repetir, L para leer. */
document.addEventListener("keydown", (e) => {
  if(e.key.toLowerCase() === "r"){ reiniciarCarta(); }
  if(e.key.toLowerCase() === "l" && !cartaLeida){ mostrarSiguienteMensaje(); }
});

/* Event listeners de los botones */
revelarBtn.addEventListener("click", mostrarSiguienteMensaje);
repetirBtn.addEventListener("click", reiniciarCarta);

/* ---------- CONTADOR (actualiza cada segundo) ---------- */
const startDate = new Date(START_DATE_ISO);

function formateaUnidad(value, singular, plural){
  return `${value} ${Math.abs(value) === 1 ? singular : plural}`;
}

function actualizarContador(){
  const ahora = new Date();
  let diff = ahora - startDate; // ms (positivo si ahora > inicio)
  let futuro = diff < 0;

  let absDiff = Math.abs(diff);

  const seg = Math.floor(absDiff / 1000 % 60);
  const min = Math.floor(absDiff / (1000*60) % 60);
  const horas = Math.floor(absDiff /
  
