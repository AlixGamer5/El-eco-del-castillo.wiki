<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>El Eco del Castillo</title>
  <style>
    body {
      background-color: #121220;
      color: #ffffff;
      font-family: 'Georgia', serif;
      text-align: center;
      padding: 40px;
    }

    h1, h2 {
      color: #cc99ff;
    }

    .pantalla {
      display: none;
      max-width: 700px;
      margin: auto;
      background-color: #1e1e2f;
      padding: 30px;
      border-radius: 15px;
      border: 2px solid #444;
    }

    .mapa {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 20px;
      margin-top: 30px;
    }

    .area, .puerta, .boton {
      padding: 15px;
      background-color: #2f2f4f;
      border: 2px solid #666;
      border-radius: 10px;
      cursor: pointer;
      transition: 0.3s;
      margin-top: 15px;
    }

    .area:hover, .puerta:hover, .boton:hover {
      background-color: #403f6f;
      border-color: #aa77ff;
      transform: scale(1.03);
      box-shadow: 0 0 15px #a774ff88;
    }

    #efectoMagico {
      display: none;
      font-style: italic;
      color: #ccf;
      font-size: 18px;
      margin-top: 25px;
      animation: brillo 2s infinite alternate;
    }

    #resultado, #pistaGato, #pistaEspiritu {
      margin-top: 20px;
      font-style: italic;
      color: #ccf;
      font-size: 18px;
    }

    #inventario {
      position: fixed;
      top: 10px;
      right: 10px;
      background-color: #2f2f4f;
      border: 2px solid #666;
      border-radius: 10px;
      padding: 10px;
      font-size: 14px;
    }

    @keyframes brillo {
      from { opacity: 0.3; transform: scale(1); }
      to { opacity: 1; transform: scale(1.05); }
    }
  </style>
</head>
<body onload="iniciarJuego()">

  <audio id="musicaFondo" src="https://cdn.pixabay.com/audio/2022/03/23/audio_463152d690.mp3" autoplay loop></audio>
  <audio id="sonidoMagico" src="https://cdn.pixabay.com/audio/2021/08/08/audio_9b7a12c369.mp3"></audio>

  <div id="inventario">🎒 Inventario:<br><ul id="listaObjetos"></ul></div>

  <div class="pantalla" id="inicio" style="display: block;">
    <h1>El Eco del Castillo</h1>
    <p>Lina despierta en un castillo antiguo. No recuerda cómo llegó aquí, pero sabe que debe encontrar a su familia.</p>
    <div class="boton" onclick="mostrarPantalla('mapa')">Explorar el castillo</div>
  </div>

  <div class="pantalla" id="mapa">
    <h2>Mapa del Castillo</h2>
    <p>¿A dónde quieres llevar a Lina?</p>
    <div class="mapa">
      <div class="area" onclick="mostrarPantalla('torre')">Torre del Tiempo</div>
      <div class="area" onclick="mostrarPantalla('biblioteca')">Biblioteca Oculta</div>
      <div class="area" onclick="mostrarPantalla('jardin')">Jardín Encantado</div>
      <div class="area" onclick="mostrarPantalla('sotano')">Sótano Oscuro</div>
    </div>
    <div class="boton" onclick="mostrarPantalla('inicio')">Volver</div>
  </div>

  <div class="pantalla" id="torre">
    <h2>Torre del Tiempo</h2>
    <p>Lina sube por la espiral de piedra. Dos puertas la esperan en lo alto...</p>
    <div class="puerta" onclick="elegir('izquierda')">Entrar por la puerta izquierda</div>
    <div class="puerta" onclick="elegir('derecha')">Entrar por la puerta derecha</div>
    <div id="resultado"></div>
    <div class="boton" onclick="mostrarPantalla('espejo')">Subir a la habitación mágica</div>
    <div class="boton" onclick="mostrarPantalla('mapa')">Volver al mapa</div>
  </div>

  <div class="pantalla" id="espejo">
    <h2>Habitación del Espejo</h2>
    <p>Lina entra a una habitación silenciosa. Un gran espejo antiguo brilla débilmente...</p>
    <div class="boton" onclick="activarMagia()">Acercarse al espejo</div>
    <div id="efectoMagico">
      <p>El espejo brilla intensamente...</p>
      <p>“Lina... tu madre te espera en la torre del tiempo.”</p>
    </div>
    <div class="boton" onclick="mostrarPantalla('mapa')">Volver al mapa</div>
  </div>

  <div class="pantalla" id="biblioteca">
    <h2>Biblioteca Oculta</h2>
    <p>Estantes infinitos llenos de libros. Un gato negro te observa desde una repisa...</p>
    <div class="boton" onclick="agregarInventario('Libro Antiguo')">Tomar un libro antiguo</div>
    <div class="boton" onclick="mostrarPista('gato')">Hablar con el gato</div>
    <div id="pistaGato"></div>
    <div class="boton" onclick="mostrarPantalla('mapa')">Volver al mapa</div>
  </div>

  <div class="pantalla" id="jardin">
    <h2>Jardín Encantado</h2>
    <p>Las flores se mueven al ritmo del viento... un espíritu canta cerca de la fuente.</p>
    <div class="boton" onclick="agregarInventario('Flor Brillante')">Tomar una flor mágica</div>
    <div class="boton" onclick="mostrarPista('espiritu')">Escuchar al espíritu</div>
    <div id="pistaEspiritu"></div>
    <div class="boton" onclick="mostrarPantalla('mapa')">Volver al mapa</div>
  </div>

  <div class="pantalla" id="sotano">
    <h2>Sótano Oscuro</h2>
    <p>Todo está cubierto de sombras. Un reloj dorado cuelga del techo, inmóvil.</p>
    <div class="boton" onclick="agregarInventario('Reloj Antiguo')">Tomar el reloj</div>
    <div class="boton" onclick="mostrarPantalla('mapa')">Volver al mapa</div>
  </div>

  <script>
    let inventario = [];

    function iniciarJuego() {
      const guardado = localStorage.getItem('inventario');
      if (guardado) {
        inventario = JSON.parse(guardado);
        actualizarInventario();
      }
    }

    function mostrarPantalla(id) {
      document.querySelectorAll('.pantalla').forEach(p => p.style.display = 'none');
      document.getElementById(id).style.display = 'block';
    }

    function activarMagia() {
      document.getElementById("efectoMagico").style.display = "block";
      document.getElementById("sonidoMagico").play();
    }

    function elegir(direccion) {
      const resultado = document.getElementById("resultado");
      if (direccion === 'izquierda') {
        resultado.innerHTML = "Un recuerdo aparece... su madre le canta de bebé. Has desbloqueado una pista.";
      } else {
        resultado.innerHTML = "Una sombra entrega un reloj antiguo... y desaparece.";
        agregarInventario('Reloj de Sombra');
      }
    }

    function agregarInventario(objeto) {
      if (!inventario.includes(objeto)) {
        inventario.push(objeto);
        actualizarInventario();
        localStorage.setItem('inventario', JSON.stringify(inventario));
      }
    }

    function actualizarInventario() {
      const lista = document.getElementById("listaObjetos");
      lista.innerHTML = "";
      inventario.forEach(obj => {
        const li = document.createElement("li");
        li.textContent = obj;
        lista.appendChild(li);
      });
    }

    function mostrarPista(origen) {
      if (origen === 'gato') {
        document.getElementById("pistaGato").innerText = "El gato maúlla: 'La flor y el reloj abrirán el pasaje final.'";
      } else {
        document.getElementById("pistaEspiritu").innerText = "El espíritu susurra: 'El espejo no muestra, recuerda.'";
      }
    }
  </script>
</body>
</html>
