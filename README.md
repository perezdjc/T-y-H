# T-y-H
Temperatura y humedad de la central de esterilizacion
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Registro Central de Esterilización</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f4f7fb;
    }

    header {
      background: #003a8f;
      color: white;
      padding: 15px;
      text-align: center;
    }

    .container {
      padding: 20px;
      max-width: 1200px;
      margin: auto;
    }

    .card {
      background: white;
      padding: 15px;
      border-radius: 10px;
      margin-bottom: 20px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }

    input, select, button {
      padding: 8px;
      margin: 5px;
      border-radius: 5px;
      border: 1px solid #ccc;
    }

    button {
      background: #0078d4;
      color: white;
      cursor: pointer;
    }

    button:hover {
      background: #005fa3;
    }

    table {
      width: 100%;
      border-collapse: collapse;
    }

    th, td {
      padding: 10px;
      border-bottom: 1px solid #ddd;
      text-align: center;
    }

    .ok { color: green; font-weight: bold; }
    .bad { color: red; font-weight: bold; }

    .calendar {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 5px;
    }

    .day {
      padding: 10px;
      text-align: center;
      border-radius: 5px;
      cursor: pointer;
    }

    .green { background: #c8f7c5; }
    .red { background: #f7c5c5; }

  </style>
</head>
<body>

<header>
  <h1>Registro Diario - Central de Esterilización</h1>
</header>

<div class="container">

  <div class="card">
    <h2>Nuevo Registro</h2>
    <input type="date" id="fecha">
    <select id="zona">
      <option>Zona estéril</option>
      <option>Zona limpia</option>
    </select>
    <input type="number" id="temp" placeholder="Temperatura °C">
    <input type="number" id="hum" placeholder="Humedad %">
    <input type="text" id="persona" placeholder="Responsable">
    <button onclick="guardarRegistro()">Guardar</button>
  </div>

  <div class="card">
    <h2>Registros</h2>
    <table id="tabla">
      <thead>
        <tr>
          <th>Fecha</th>
          <th>Hora</th>
          <th>Zona</th>
          <th>Temp</th>
          <th>Humedad</th>
          <th>Responsable</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </div>

  <div class="card">
    <h2>Gráficos</h2>
    <canvas id="grafico"></canvas>
  </div>

  <div class="card">
    <h2>Calendario</h2>
    <div class="calendar" id="calendar"></div>
  </div>

  <div class="card">
    <button onclick="exportarExcel()">Exportar a Excel</button>
  </div>

</div>

<script>

let registros = JSON.parse(localStorage.getItem('registros')) || [];

const limites = {
  tempMin: 18,
  tempMax: 25,
  humMin: 30,
  humMax: 60
};

function guardarRegistro() {
  const fecha = document.getElementById('fecha').value;
  const hora = new Date().toLocaleTimeString();
  const zona = document.getElementById('zona').value;
  const temp = parseFloat(document.getElementById('temp').value);
  const hum = parseFloat(document.getElementById('hum').value);
  const persona = document.getElementById('persona').value;

  if (!fecha || !temp || !hum || !persona) {
    alert('Completa todos los campos');
    return;
  }

  registros.push({ fecha, hora, zona, temp, hum, persona });
  localStorage.setItem('registros', JSON.stringify(registros));

  actualizarTabla();
  actualizarGrafico();
  generarCalendario();
}

function dentroRangoTemp(t) {
  return t >= limites.tempMin && t <= limites.tempMax;
}

function dentroRangoHum(h) {
  return h >= limites.humMin && h <= limites.humMax;
}

function actualizarTabla() {
  const tbody = document.querySelector('#tabla tbody');
  tbody.innerHTML = '';

  registros.forEach((r, i) => {
    const tr = document.createElement('tr');

    tr.innerHTML = `
      <td>${r.fecha}</td>
      <td>${r.hora}</td>
      <td>${r.zona}</td>
      <td class="${dentroRangoTemp(r.temp) ? 'ok' : 'bad'}">${r.temp}</td>
      <td class="${dentroRangoHum(r.hum) ? 'ok' : 'bad'}">${r.hum}</td>
      <td>${r.persona}</td>
      <td>
        <button onclick="eliminar(${i})">❌</button>
      </td>
    `;

    tbody.appendChild(tr);
  });
}

function eliminar(i) {
  registros.splice(i, 1);
  localStorage.setItem('registros', JSON.stringify(registros));
  actualizarTabla();
  actualizarGrafico();
  generarCalendario();
}

let chart;

function actualizarGrafico() {
  const ctx = document.getElementById('grafico');

  const labels = registros.map(r => r.fecha + ' ' + r.hora);
  const temps = registros.map(r => r.temp);
  const hums = registros.map(r => r.hum);

  if (chart) chart.destroy();

  chart = new Chart(ctx, {
    type: 'line',
    data: {
      labels: labels,
      datasets: [
        { label: 'Temperatura', data: temps },
        { label: 'Humedad', data: hums }
      ]
    }
  });
}

function generarCalendario() {
  const cal = document.getElementById('calendar');
  cal.innerHTML = '';

  const dias = {};

  registros.forEach(r => {
    dias[r.fecha] = true;
  });

  for (let i = 1; i <= 31; i++) {
    const dia = document.createElement('div');
    const fecha = new Date();
    fecha.setDate(i);

    const f = fecha.toISOString().split('T')[0];

    dia.textContent = i;
    dia.className = 'day ' + (dias[f] ? 'green' : 'red');

    dia.onclick = () => filtrarPorFecha(f);

    cal.appendChild(dia);
  }
}

function filtrarPorFecha(fecha) {
  const filtrados = registros.filter(r => r.fecha === fecha);
  alert(JSON.stringify(filtrados, null, 2));
}

function exportarExcel() {
  let csv = 'Fecha,Hora,Zona,Temp,Humedad,Responsable\n';

  registros.forEach(r => {
    csv += `${r.fecha},${r.hora},${r.zona},${r.temp},${r.hum},${r.persona}\n`;
  });

  const blob = new Blob([csv], { type: 'text/csv' });
  const url = window.URL.createObjectURL(blob);

  const a = document.createElement('a');
  a.href = url;
  a.download = 'registros.csv';
  a.click();
}

actualizarTabla();
actualizarGrafico();
generarCalendario();

</script>

</body>
</html>
