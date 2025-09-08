# EcoTips
EcoTips adalah website edukasi lingkungan yang menyajikan tips sederhana untuk menjaga bumi, mulai dari mengurangi plastik, hemat energi, hingga gaya hidup ramah lingkungan. Dengan tampilan ringan dan mudah dipahami, EcoTips mengajak semua orang berkontribusi melalui langkah kecil yang berdampak besar.
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>EcoTips 🌱</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #eaf7ea;
      margin: 0;
      padding: 0;
      text-align: center;
      color: #2e4e2e;
    }
    header {
      background: #3b7a57;
      color: white;
      padding: 20px;
      font-size: 1.5em;
    }
    .container {
      margin: 40px auto;
      max-width: 600px;
      background: white;
      padding: 20px;
      border-radius: 15px;
      box-shadow: 0px 4px 10px rgba(0,0,0,0.1);
    }
    button {
      margin-top: 20px;
      padding: 10px 20px;
      font-size: 1em;
      border: none;
      border-radius: 10px;
      background: #3b7a57;
      color: white;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      background: #2e5c42;
    }
    footer {
      margin-top: 40px;
      padding: 10px;
      background: #3b7a57;
      color: white;
      font-size: 0.9em;
    }
  </style>
</head>
<body>
  <header>
    🌱 EcoTips – Langkah Kecil, Dampak Besar
  </header>

  <div class="container">
    <h2>Tips Hari Ini</h2>
    <p id="tip">Klik tombol di bawah untuk mendapatkan tips ramah lingkungan!</p>
    <button onclick="showTip()">Dapatkan EcoTip</button>
  </div>

  <footer>
    &copy; 2025 EcoTips | Edukasi Lingkungan
  </footer>

  <script>
    const tips = [
      "Bawa botol minum sendiri untuk mengurangi plastik sekali pakai.",
      "Matikan lampu saat tidak digunakan untuk hemat energi.",
      "Gunakan transportasi umum atau sepeda untuk mengurangi polusi.",
      "Daur ulang sampah organik menjadi kompos.",
      "Kurangi penggunaan kantong plastik, ganti dengan tas kain.",
      "Hemat air dengan menutup keran saat tidak dipakai.",
      "Tanam pohon di sekitar rumah untuk udara lebih segar.",
      "Gunakan barang bekas untuk kerajinan tangan kreatif."
    ];

    function showTip() {
      const randomIndex = Math.floor(Math.random() * tips.length);
      document.getElementById("tip").innerText = tips[randomIndex];
    }
  </script>
</body>
</html>
