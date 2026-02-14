# 03-Interactividad-y-Estilo-Pro
Aprendiendo a conectar HTML, CSS y JavaScript para crear funciones reales
<!DOCTYPE html>
<html>
<head>
  <style>
    body {
      background: black;
      color: white;
      text-align: center;
      font-family: sans-serif;
    }
    #dias {
      font-size: 100px;
    }
    h2 {
      color: cyan;
    }
  </style>
</head>
<body>

  <h1>Faltan para Semana Santa</h1>
  <div id="dias"></div>
  <h2>Andrés,Tefy,Cris,Vicky</h2>

  <script>
    const final = new Date('March 29, 2026').getTime();
    const hoy = new Date().getTime();
    const dif = final - hoy;
    const total = Math.floor(dif / (1000 * 60 * 60 * 24));
    document.getElementById('dias').innerHTML = total;
  </script>

</body>
</html>
