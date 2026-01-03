<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Restaurant Marea - Rabat</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f8f8f8;
  color: #333;
}
header {
  background: url('https://images.unsplash.com/photo-1528605248644-14dd04022da1') center/cover;
  color: white;
  text-align: center;
  padding: 80px 20px;
}
header h1 {
  font-size: 40px;
}
section {
  padding: 40px 20px;
  max-width: 1000px;
  margin: auto;
}
h2 {
  color: #0a4c6a;
}
.menu-item {
  background: white;
  padding: 15px;
  margin: 10px 0;
  border-radius: 8px;
}
.info {
  background: #0a4c6a;
  color: white;
  text-align: center;
  padding: 30px 20px;
}
.info a {
  color: white;
  text-decoration: none;
  font-weight: bold;
}
footer {
  text-align: center;
  padding: 15px;
  background: #222;
  color: #ccc;
}
button {
  background: #0a4c6a;
  color: white;
  border: none;
  padding: 12px 20px;
  margin: 10px;
  border-radius: 6px;
  font-size: 16px;
}
</style>
</head>

<body>

<header>
  <h1>Restaurant Marea</h1>
  <p>Restaurant – Fruits de mer & cuisine méditerranéenne</p>
  <p>⭐ 4,7 / 5 (1094 avis Google)</p>
</header>

<section>
  <h2>Présentation</h2>
  <p>
    Restaurant Marea vous accueille à Rabat dans un cadre élégant avec
    terrasse, salle à manger privée et excellents cocktails.
    Une cuisine raffinée à base de fruits de mer frais.
  </p>
</section>

<section>
  <h2>Menu populaire</h2>

  <div class="menu-item">🍤 Friture Marée Haute</div>
  <div class="menu-item">🥘 Paella aux fruits de mer</div>
  <div class="menu-item">🍮 Crème brûlée à la catalane</div>
  <div class="menu-item">🍰 Tiramisu au café Arabica Lavazza</div>
  <div class="menu-item">🥗 Salade César gambas & crevettes</div>
  <div class="menu-item">🍫 Fondant au chocolat noir</div>

  <p>💰 Prix moyen : 100 – 200 MAD / personne</p>
</section>

<section class="info">
  <h2>Informations</h2>
  <p>📍 9 rue Al Mariniyine, Rabat 10020</p>
  <p>📞 <a href="tel:0537721072">05377-21072</a></p>
  <p>🕒 Ouvert tous les jours – Ferme à 22:00</p>

  <button onclick="window.location.href='tel:0537721072'">Appeler</button>
  <button onclick="window.location.href='https://maps.google.com/?q=Restaurant+Marea+Rabat'">
    Itinéraire
  </button>
</section>

<footer>
  © 2026 Restaurant Marea – Tous droits réservés
</footer>

</body>
</html>
