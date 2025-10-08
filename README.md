# calculadoraIC

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Calculadora de 12 horas con countdown</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f2f2f2;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .container {
      background-color: white;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0px 0px 10px #ccc;
      text-align: center;
    }
    input, button {
      padding: 10px;
      font-size: 16px;
      margin: 10px 0;
      border-radius: 5px;
      border: 1px solid #ccc;
    }
    button {
      cursor: pointer;
      background-color: #4CAF50;
      color: white;
      border: none;
    }
    #resultado, #countdown {
      font-weight: bold;
      margin-top: 20px;
      font-size: 18px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Calcula tu hora de regreso</h1>
    <p>Ingresa la hora de salida:</p>
    <input type="time" id="horaSalida" step="1">
    <br>
    <button onclick="iniciarCountdown()">Iniciar countdown</button>
    <div id="resultado"></div>
    <div id="countdown"></div>
  </div>

  <script>
    let countdownInterval;

    function iniciarCountdown() {
      clearInterval(countdownInterval); // Si había un countdown anterior, lo detenemos

      const input = document.getElementById('horaSalida').value;
      if (!input) {
        alert('Por favor, ingresa una hora.');
        return;
      }

      const [hora, minuto, segundo] = input.split(':').map(Number);

      // Creamos el momento de regreso sumando 12 horas
      const regreso = new Date();
      regreso.setHours(hora);
      regreso.setMinutes(minuto);
      regreso.setSeconds(segundo);
      regreso.setMilliseconds(0);
      regreso.setHours(regreso.getHours() + 12);

      // Mostramos la hora de regreso
      const horaFormateada = regreso.getHours().toString().padStart(2, '0');
      const minutoFormateado = regreso.getMinutes().toString().padStart(2, '0');
      const segundoFormateado = regreso.getSeconds().toString().padStart(2, '0');
      document.getElementById('resultado').innerText =
        `Debes volver a las ${horaFormateada}:${minutoFormateado}:${segundoFormateado}`;

      // Función para actualizar el countdown
      countdownInterval = setInterval(() => {
        const ahora = new Date();
        let diff = regreso - ahora;

        if (diff <= 0) {
          clearInterval(countdownInterval);
          document.getElementById('countdown').innerText = "⏰ ¡Suerte en el graffo! 🎨";
          return;
        }

        const horas = Math.floor(diff / (1000 * 60 * 60));
        diff -= horas * 1000 * 60 * 60;
        const minutos = Math.floor(diff / (1000 * 60));
        diff -= minutos * 1000 * 60;
        const segundos = Math.floor(diff / 1000);

        document.getElementById('countdown').innerText =
          `Tiempo restante: ${horas.toString().padStart(2,'0')}:${minutos.toString().padStart(2,'0')}:${segundos.toString().padStart(2,'0')}`;
      }, 1000);
    }
  </script>
</body>
</html>
