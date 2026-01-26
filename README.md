<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Tidal Core · Contacto</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
/* ===== RESET ===== */
* {
    box-sizing: border-box;
}

/* ===== ESTILOS GENERALES ===== */
body {
    margin: 0;
    font-family: "Segoe UI", Arial, sans-serif;
    background-color: #f4f9f9;
    color: #333;
}

/* ===== ANIMACIONES BASE ===== */
@keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

/* ===== TYPEWRITER ===== */
.texto-type {
    overflow: hidden;
    white-space: nowrap;
    border-right: 3px solid rgba(255,255,255,0.75);
    width: 0;
    animation: escribir 2.5s steps(20) forwards, cursor 0.7s infinite;
}

@keyframes escribir {
    to { width: 100%; }
}

@keyframes cursor {
    50% { border-color: transparent; }
}

/* ===== TEXTO POR LÍNEAS ===== */
.texto-lineas {
    opacity: 0;
    transform: translateY(20px);
    animation: fadeUp 1.2s ease forwards;
    animation-delay: 0.8s;
}

/* ===== EFECTO RESPIRAR ===== */
.respirar {
    animation: respirar 6s ease-in-out infinite;
}

@keyframes respirar {
    0% { transform: scale(1); opacity: 0.9; }
    50% { transform: scale(1.03); opacity: 1; }
    100% { transform: scale(1); opacity: 0.9; }
}

/* ===== TEXTO SCROLL ===== */
.texto-scroll {
    opacity: 0;
    transform: translateY(30px);
    transition: all 1s ease;
}

.texto-scroll.activo {
    opacity: 1;
    transform: translateY(0);
}

/* ===== HERO ===== */
.hero {
    background: linear-gradient(135deg, #00a1b3, #00574C);
    color: white;
    text-align: center;
    padding: 90px 20px;
    animation: fadeUp 1s ease forwards;
}

.hero h1 {
    font-size: 44px;
    margin-bottom: 15px;
}

/* ===== CONTENEDOR ===== */
.contenedor {
    max-width: 1100px;
    margin: auto;
    padding: 40px 20px;
}

/* ===== SECCIÓN ===== */
.seccion {
    background: white;
    margin-top: 40px;
    border-radius: 10px;
    padding: 50px 30px;
}

/* ===== CONTACTO ===== */
.contacto {
    display: flex;
    flex-wrap: wrap;
    gap: 40px;
}

/* ===== INFO ===== */
.info-contacto {
    flex: 1 1 350px;
}

/* ===== FORMULARIO ===== */
.formulario {
    flex: 1 1 400px;
}

.formulario input,
.formulario textarea {
    width: 100%;
    padding: 14px;
    margin-bottom: 15px;
    border-radius: 6px;
    border: 1px solid #ccc;
    font-size: 15px;
    transition: border-color 0.3s, box-shadow 0.3s;
}

.formulario input:focus,
.formulario textarea:focus {
    outline: none;
    border-color: #00a1b3;
    box-shadow: 0 0 0 2px rgba(0,161,179,0.2);
}

.formulario button {
    width: 100%;
    padding: 15px;
    background: #00a1b3;
    color: white;
    border: none;
    border-radius: 6px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s, background 0.3s;
}

.formulario button:hover {
    background: #00574C;
    transform: translateY(-2px);
    box-shadow: 0 6px 15px rgba(0,0,0,0.15);
}

#respuesta-formulario {
    margin-top: 15px;
    font-weight: 500;
    opacity: 0;
}

/* ===== FOOTER ===== */
.footer {
    text-align: center;
    padding: 25px;
    font-size: 14px;
    color: #666;
    animation: fadeIn 1.5s ease forwards;
}
/* ===== MODO OSCURO ===== */
body.dark-mode {
    background-color: #0f1f22;
    color: #ffffff;
}

/* Secciones */
body.dark-mode .seccion {
    background: #162b2f;
}

/* Texto general */
body.dark-mode p,
body.dark-mode h1,
body.dark-mode h2,
body.dark-mode h3,
body.dark-mode h4,
body.dark-mode strong,
body.dark-mode span {
    color: #ffffff;
}

/* Footer */
body.dark-mode .footer {
    color: #bbbbbb;
}

/* Info contacto */
body.dark-mode .info-contacto p {
    color: #ffffff;
}
/* ===== CHECKBOX LEGAL ===== */
.checkbox-legal {
  margin: 15px 0 20px;
  font-size: 14px;
  line-height: 1.5;
}

.checkbox-legal label {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  cursor: pointer;
}

.checkbox-legal input[type="checkbox"] {
  margin-top: 3px;
}

.checkbox-legal a {
  color: #00a1b3;
  text-decoration: underline;
}

.checkbox-legal a:hover {
  color: #00574C;
}

/* ===== MODO OSCURO ===== */
body.dark-mode .checkbox-legal {
  color: #ffffff;
}

body.dark-mode .checkbox-legal a {
  color: #7fdce5;
}

body.dark-mode .checkbox-legal a:hover {
  color: #00a1b3;
}

</style>
</head>

<body>

<!-- HERO -->
<section class="hero">
    <h1 class="texto-type">Tidal Core</h1>
    <p class="texto-lineas respirar">
        Yoga y Pilates para conectar cuerpo, mente y respiración.<br>
        Escríbenos y empieza tu práctica consciente.
    </p>
</section>

<div class="contenedor">

<section class="seccion">
    <div class="contacto">

        <div class="info-contacto">
            <h2 class="texto-lineas">Contacto</h2>
            <p class="texto-scroll">
                En <strong>Tidal Core</strong> te acompañamos en tu camino hacia el equilibrio,
                la fuerza interior y el bienestar.
            </p>

            <div class="datos texto-scroll">
                <p>📍 Sevilla</p>
                <p>📞 +34 600 000 000</p>
                <p>✉️ info@tidalcore.com</p>
            </div>
        </div>

        <div class="formulario texto-scroll">
            <form id="form-contacto">
                <input type="text" id="nombre" placeholder="Nombre" required>
                <input type="email" id="email" placeholder="Correo electrónico" required>
                <textarea id="mensaje" rows="5" placeholder="Mensaje" required></textarea>
                <div class="checkbox-legal">
  <label>
    <input type="checkbox" id="acepto-privacidad" required>
    He leído y acepto la
    <a href="http://localhost/wordpress/index.php/politica-privacidad/" target="_blank">
      Política de Privacidad
    </a>
  </label>
</div>
<button type="submit" id="btn-enviar">Enviar mensaje</button>
            </form>
            <p id="respuesta-formulario"></p>
        </div>

    </div>
</section>

</div>

<div class="footer">
    © 2026 · Tidal Core · Yoga & Pilates
</div>

<script>
document.addEventListener("DOMContentLoaded", () => {

    /* ===== FORMULARIO ===== */
    const form = document.getElementById("form-contacto");
    const respuesta = document.getElementById("respuesta-formulario");
    const boton = document.getElementById("btn-enviar");

    form.addEventListener("submit", (e) => {
        e.preventDefault();

        const nombre = document.getElementById("nombre").value.trim();
        const email = document.getElementById("email").value.trim();
        const mensaje = document.getElementById("mensaje").value.trim();

        if (!nombre || !email || !mensaje) {
            mostrarMensaje("Por favor, completa todos los campos.", false);
            return;
        }

        boton.disabled = true;
        boton.textContent = "Enviando...";

        setTimeout(() => {
            mostrarMensaje("✨ Mensaje enviado con éxito. Te contactaremos pronto.", true);
            form.reset();
            boton.disabled = false;
            boton.textContent = "Enviar mensaje";
        }, 1500);
    });

    function mostrarMensaje(texto, exito) {
        respuesta.textContent = texto;
        respuesta.style.color = exito ? "#00574C" : "#b00020";
        respuesta.style.opacity = "1";
    }

    /* ===== SCROLL TEXT ===== */
    const textosScroll = document.querySelectorAll(".texto-scroll");

    const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                entry.target.classList.add("activo");
            }
        });
    }, { threshold: 0.3 });

    textosScroll.forEach(el => observer.observe(el));

});
const checkboxPrivacidad = document.getElementById("acepto-privacidad");

form.addEventListener("submit", (e) => {
  if (!checkboxPrivacidad.checked) {
    e.preventDefault();
    mostrarMensaje(
      "Debes aceptar la Política de Privacidad para enviar el formulario.",
      false
    );
    return;
  }
});

</script>

</body>
</html>

