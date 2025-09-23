<!DOCTYPE html>
<html lang="en">
<head> 
  <meta charset="UTF-8">
  <title>Happy Anniversary ❤️</title>
  <style>
    body {
      margin: 0;
      font-family: 'Arial', sans-serif;
      background: linear-gradient(to right, #ffb6c1, #add8e6);
      color: #333;
      text-align: center;
    }
    header {
      padding: 50px 20px;
      background: rgba(255, 255, 255, 0.6);
    }
    header h1 {
      font-size: 3em;
      margin: 0;
    }
    .section {
      padding: 50px 20px;
    }
    .timeline {
      max-width: 800px;
      margin: 0 auto;
      text-align: left;
    }
    .timeline-item {
      margin-bottom: 30px;
      padding: 20px;
      background: rgba(255,255,255,0.8);
      border-radius: 15px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
      max-width: 900px;
      margin: 0 auto;
    }
    .gallery img {
      width: 100%;
      border-radius: 15px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    .love-note {
      font-size: 1.2em;
      margin: 20px auto;
      max-width: 600px;
      background: rgba(255,255,255,0.8);
      padding: 20px;
      border-radius: 15px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    .heart {
      font-size: 5em;
      color: red;
      animation: beat 1s infinite;
    }
    @keyframes beat {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.2); }
    }
    footer {
      padding: 30px;
      background: rgba(255, 255, 255, 0.6);
      margin-top: 40px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Happy 2 Years, My Love ❤️</h1>
    <p>Two years of laughter, love, and unforgettable memories.</p>
  </header>

  <section class="section">
    <h2>✨ Our Journey ✨</h2>
    <div class="timeline">
      <div class="timeline-item">
        <strong>Day 1:</strong> When we first met 💕
      </div>
      <div class="timeline-item">
        <strong>First Date:</strong> The butterflies and smiles 😍
      </div>
      <div class="timeline-item">
        <strong>Trips & Adventures:</strong> Our favorite memories 🌍
      </div>
      <div class="timeline-item">
        <strong>Today:</strong> Stronger and happier than ever 💖
      </div>
    </div>
  </section>

  <section class="section">
    <h2>📸 Our Gallery</h2>
    <div class="gallery">
      <img src="C:\Users\sambh\OneDrive\Pictures\PERSONAL\PICS\473550391_1002618638347560_9144973947968811182_n.jpg"
>
      <img src="C:\Users\sambh\OneDrive\Pictures\PERSONAL\PICS\462557961_456821757228295_114690438512478560_n.jpg">
      <img src="C:\Users\sambh\OneDrive\Pictures\PERSONAL\PICS\470793156_1239678393777690_9172011807534210917_n.jpg">
      <img src="C:\Users\sambh\OneDrive\Pictures\PERSONAL\PICS\474111953_533829326374207_5677943455889925832_n.jpg">
    </div>
  </section>

  <section class="section">
    <h2>💌 Love Notes</h2>
    <div class="love-note">
      Being with you these two years has been the best journey of my life.
    </div>
    <div class="love-note">
      You make my world brighter every single day 🌞
    </div>
    <div class="love-note">
      Here’s to forever and beyond 🚀
    </div>
  </section>

  <section class="section">
    <h2>🎁 A Surprise</h2>
    <div class="heart">❤️</div>
    <p>Click the heart to reveal a surprise!</p>
    <p id="surprise" style="display:none; font-size:1.5em; color:#d6336c;">You are my forever, my love 💖</p>
  </section>

  <footer>
    <p>Made with ❤️ by Your Patidev Jii</p>
  </footer>

  <script>
    document.querySelector('.heart').addEventListener('click', function() {
      document.getElementById('surprise').style.display = 'block';
    });
  </script>
</body>
</html>
