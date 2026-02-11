# CartaAmor
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para el amor de mi vida</title>

<style>
body{
  margin:0;
  font-family: Arial, sans-serif;
  background:#f6e7d8;
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
}

.contenedor{
  display:flex;
  align-items:center;
  gap:60px;
  width:90%;
  max-width:1100px;
}

.texto{
  width:45%;
}

.texto h2{
  margin-top:0;
}

/* Cursor */
.cursor{
  display:inline-block;
  width:2px;
  background:black;
  margin-left:3px;
  animation:blink 1s infinite;
}

@keyframes blink{
  0%{opacity:1;}
  50%{opacity:0;}
  100%{opacity:1;}
}

#contador{
  font-weight:bold;
  margin-top:10px;
  font-size:18px;
}

/* Árbol */
.arbol{
  position:relative;
  width:350px;
  height:400px;
}

.tronco{
  position:absolute;
  bottom:0;
  left:155px;
  width:40px;
  height:170px;
  background:#8B4513;
  border-radius:5px;
}

.corazon{
  position:absolute;
  width:16px;
  height:16px;
  transform:rotate(45deg);
}

.corazon::before,
.corazon::after{
  content:"";
  position:absolute;
  width:16px;
  height:16px;
  background:inherit;
  border-radius:50%;
}

.corazon::before{
  top:-8px;
  left:0;
}

.corazon::after{
  left:-8px;
  top:0;
}
</style>
</head>
<body>

<div class="contenedor">

  <div class="texto">
    <h2 id="titulo"></h2>
    <p id="linea1"></p>
    <p id="linea2"></p>
    <h3 id="love"></h3>

    <p id="inicio"></p>
    <p id="contador"></p>
  </div>

  <div class="arbol">
    <div class="tronco"></div>
  </div>

</div>

<script>

/* FUNCIÓN ESCRIBIR */
function escribirTexto(elemento, texto, velocidad, callback){
  let i = 0;
  const cursor = document.createElement("span");
  cursor.classList.add("cursor");
  elemento.appendChild(cursor);

  function escribir(){
    if(i < texto.length){
      elemento.insertBefore(document.createTextNode(texto[i]), cursor);
      i++;
      setTimeout(escribir, velocidad);
    } else {
      cursor.remove();
      if(callback) callback();
    }
  }
  escribir();
}

/* SECUENCIA DE TEXTO */
escribirTexto(document.getElementById("titulo"),
  "Para el amor de mi vida:", 50);

setTimeout(()=>{
  escribirTexto(document.getElementById("linea1"),
    "Si pudiera elegir un lugar seguro, sería a tu lado.", 35);
},1500);

setTimeout(()=>{
  escribirTexto(document.getElementById("linea2"),
    "Cuanto más tiempo estoy contigo más te amo.", 35);
},4000);

setTimeout(()=>{
  escribirTexto(document.getElementById("love"),
    "— I Love You!", 60);
},6500);

setTimeout(()=>{
  escribirTexto(document.getElementById("inicio"),
    "Mi amor por ti comenzó hace...", 40, iniciarContador);
},8500);


/* CONTADOR */
const fechaInicio = new Date("2025-02-20T00:00:00");

function iniciarContador(){
  actualizarContador();
  setInterval(actualizarContador,1000);
}

function actualizarContador(){
  const ahora = new Date();
  const diferencia = ahora - fechaInicio;

  const segundos = Math.floor(diferencia/1000);
  const minutos = Math.floor(segundos/60);
  const horas = Math.floor(minutos/60);
  const dias = Math.floor(horas/24);

  const texto =
    dias+" días "+
    (horas%24)+" horas "+
    (minutos%60)+" minutos "+
    (segundos%60)+" segundos";

  document.getElementById("contador").innerText = texto;
}


/* ÁRBOL FORMA CORAZÓN */
const arbol = document.querySelector(".arbol");

for(let i=0;i<400;i++){

  const corazon = document.createElement("div");
  corazon.classList.add("corazon");

  const t = Math.random()*Math.PI*2;
  const r = 130 * Math.sqrt(Math.random());

  const x = r * 16 * Math.pow(Math.sin(t),3);
  const y = -r * (13*Math.cos(t) - 5*Math.cos(2*t)
          - 2*Math.cos(3*t) - Math.cos(4*t));

  corazon.style.left = (170 + x*0.05)+"px";
  corazon.style.top  = (140 + y*0.05)+"px";

  const colores = ["#ff4d6d","#ff758f","#ff8fa3","#ff1744","#ffb3c1"];
  corazon.style.background =
    colores[Math.floor(Math.random()*colores.length)];

  arbol.appendChild(corazon);
}

</script>

</body>
</html>
