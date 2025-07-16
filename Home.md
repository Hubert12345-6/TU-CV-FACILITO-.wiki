<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Tu CV Profesional Sideral</title>
  <style>
    body {
      font-family: 'Comic Sans MS', cursive, sans-serif;
      background: linear-gradient(to right, #150050, #3F0071);
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    h1 {
      font-size: 2.5rem;
      margin-bottom: 10px;
    }
    form {
      max-width: 600px;
      margin: auto;
      background: #ffffff20;
      padding: 20px;
      border-radius: 15px;
    }
    label {
      display: block;
      margin-top: 15px;
      font-weight: bold;
    }
    input, textarea {
      width: 90%;
      padding: 10px;
      margin: 8px 0;
      border: none;
      border-radius: 8px;
    }
    .random-btn {
      margin: 5px;
      padding: 5px 10px;
      border: none;
      border-radius: 8px;
      background-color: #ff00c8;
      color: white;
      cursor: pointer;
    }
    .random-btn:hover {
      background-color: #d100b7;
    }
    .cv-box {
      margin-top: 30px;
      background-color: #ffffff10;
      padding: 20px;
      border-radius: 10px;
      text-align: left;
      max-width: 700px;
      margin-left: auto;
      margin-right: auto;
    }
    .footer {
      margin-top: 50px;
      font-size: 0.9rem;
      opacity: 0.8;
    }
  </style>
</head>
<body>
  <h1>🚀 TU CV FACILITO</h1>
  <p>Genera tu currículum profesional humorístico al estilo sideral</p>

  <form>
    <label>Nombre completo:</label>
    <input type="text" id="nombre" />

    <label>DNI:</label>
    <input type="text" id="dni" />

    <label>Correo electrónico:</label>
    <input type="email" id="correo" />

    <label>Edad:</label>
    <input type="number" id="edad" />

    <label>Teléfono:</label>
    <input type="text" id="telefono" />

    <label>Grado de estudios:</label>
    <textarea id="grado"></textarea>
    <button type="button" class="random-btn" onclick="randomizar('grado', grados)">🎲 Aleatorio</button>

    <label>Carrera:</label>
    <textarea id="carrera"></textarea>
    <button type="button" class="random-btn" onclick="randomizar('carrera', carreras)">🎲 Aleatorio</button>

    <label>Trabajos anteriores:</label>
    <textarea id="trabajos"></textarea>
    <button type="button" class="random-btn" onclick="randomizar('trabajos', trabajosAnteriores)">🎲 Aleatorio</button>

    <label>Dirección:</label>
    <textarea id="direccion"></textarea>
    <button type="button" class="random-btn" onclick="randomizar('direccion', direcciones)">🎲 Aleatorio</button>

    <label>Habilidades:</label>
    <textarea id="habilidades"></textarea>
    <button type="button" class="random-btn" onclick="randomizar('habilidades', habilidadesList)">🎲 Aleatorio</button>

    <label>Frase profesional final:</label>
    <textarea id="frase"></textarea>
    <button type="button" class="random-btn" onclick="randomizar('frase', frases)">🎲 Aleatorio</button>

    <br><br>
    <button type="button" class="random-btn" onclick="generarCV()">✨ Generar CV</button>
  </form>

  <div class="cv-box" id="cv-box"></div>

  <div class="footer">App creada por Hubert © 2025</div>

  <script>
    const grados = [
      "Doctorado en Existencialismo de Oficina", 
      "Técnico en Excusas Creativas",
      "Maestría en Memes y Multimedia", 
      "Licenciado en Ciencias del Sueño"
    ];

    const carreras = [
      "Ingeniero en Nada Aplicada", 
      "Licenciado en Multitareas Innecesarias",
      "Diplomado en Filosofía de los Viernes", 
      "Arquitecto de Procrastinación"
    ];

    const trabajosAnteriores = [
      "Administrador de chismes corporativos", 
      "Encargado del microondas de la oficina",
      "Consultor senior de decisiones impulsivas", 
      "Practicante en escapismo laboral"
    ];

    const direcciones = [
      "Calle del desempleo s/n", 
      "Barrio del 'ya voy saliendo'", 
      "Esquina del Sueño Roto con Esperanza", 
      "Av. Siempre Tarde, bloque B"
    ];

    const habilidadesList = [
      "Dominar reuniones que pudieron ser un correo", 
      "Gestión avanzada del botón 'Reenviar'",
      "Multitasking emocional y laboral", 
      "Maestro del silencio incómodo en entrevistas"
    ];

    const frases = [
      "Busco estabilidad (emocional, pero el trabajo ayuda)",
      "Disponible de lunes a viernes, pero con alma de domingo",
      "No sé mucho, pero tengo buena letra", 
      "Trabajo bien bajo presión... especialmente cuando el jefe pasa"
    ];

    function randomizar(id, lista) {
      document.getElementById(id).value = lista[Math.floor(Math.random() * lista.length)];
    }

    function generarCV() {
      const cv = `
        <h2>📄 CURRÍCULUM SIDERAL</h2>
        <p><strong>Nombre:</strong> ${document.getElementById('nombre').value}</p>
        <p><strong>DNI:</strong> ${document.getElementById('dni').value}</p>
        <p><strong>Correo:</strong> ${document.getElementById('correo').value}</p>
        <p><strong>Edad:</strong> ${document.getElementById('edad').value}</p>
        <p><strong>Teléfono:</strong> ${document.getElementById('telefono').value}</p>
        <p><strong>Grado de estudios:</strong> ${document.getElementById('grado').value}</p>
        <p><strong>Carrera:</strong> ${document.getElementById('carrera').value}</p>
        <p><strong>Trabajos anteriores:</strong> ${document.getElementById('trabajos').value}</p>
        <p><strong>Dirección:</strong> ${document.getElementById('direccion').value}</p>
        <p><strong>Habilidades:</strong> ${document.getElementById('habilidades').value}</p>
        <p><strong>Frase:</strong> "${document.getElementById('frase').value}"</p>
        <p>🚀 App creada por Hubert</p>
      `;
      document.getElementById("cv-box").innerHTML = cv;
    }
  </script>
</body>
</html>