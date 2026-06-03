<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KinShop - Boutique en ligne</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header>
  <h2><span class="logo">🌿</span> KinShop</h2>
  <div>
    <span id="userInfo" class="hidden"></span>
    <button class="btn" onclick="openModal('auth')">Compte</button>
    <button class="btn" onclick="openModal('cart')">Panier (<span id="cartCount">0</span>)</button>
  </div>
</header>

<section class="hero">
  <h1>Bienvenue chez KinShop</h1>
  <p>Mode & Accessoires - Livraison rapide au Congo</p>
</section>

<div class="products" id="productList"></div>

<!-- Modal Auth -->
<div class="modal" id="authModal">
  <div class="modal-content">
    <h3 id="authTitle">Connexion KinShop</h3>
    <input id="email" type="email" placeholder="Votre email">
    <input id="password" type="password" placeholder="Mot de passe">
    <button class="btn" onclick="signup()">S'inscrire</button>
    <button class="btn" onclick="login()">Se connecter</button>
    <button onclick="logout()" id="logoutBtn" class="hidden">Déconnexion</button>
    <button onclick="closeModal('auth')" style="background:#9ca3af;margin-top:10px">Fermer</button>
  </div>
</div>

<!-- Modal Panier -->
<div class="modal" id="cartModal">
  <div class="modal-content">
    <h3>Votre Panier KinShop</h3>
    <div id="cartItems">Vide</div>
    <button class="btn" onclick="checkout()">Commander</button>
    <button onclick="closeModal('cart')" style="background:#9ca3af;margin-top:10px">Fermer</button>
  </div>
</div>

<footer>
  © 2026 KinShop - Tous droits réservés | Brazzaville, Congo
</footer>

<script src="script.js"></script>
</body>
</html>
