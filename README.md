<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mineyoutube Wiki</title>
<style>
* { box-sizing: border-box; }
body{font-family:Arial,sans-serif;background:#1a1a1a;color:#fff;margin:0;padding:0;overflow-x:hidden}
header{background:#00c853;padding:15px;display:flex;align-items:center;gap:15px}
header h1{margin:0;font-size:28px}
header p{margin:5px 0 0 0;font-size:14px}
.container{max-width:900px;margin:auto;padding:15px;width:100%}
.infobox{background:#222;border:2px solid #00c853;border-radius:12px;padding:15px;margin-bottom:20px}
.infobox h2{background:#00c853;color:#fff;padding:10px;border-radius:8px;text-align:center;margin:0}
section{background:#222;border:1px solid #333;border-radius:12px;padding:20px;margin-bottom:20px;width:100%}
h2{color:#00ff6a}
ul{line-height:1.8}
a{color:#00ff6a}
footer{text-align:center;color:#888;padding:20px;font-size:13px}
img{max-width:100%}
.card{background:#2a2a2a;border:1px solid #333;border-radius:12px;padding:15px;margin-bottom:12px;display:flex;gap:15px;align-items:center}
.card img{height:90px;image-rendering:pixelated;flex-shrink:0}
.card h3{margin:0 0 5px 0}
.card p{margin:0;color:#ccc;font-size:14px}
.btn{background:#00c853;color:#fff;padding:8px 14px;border-radius:20px;border:none;cursor:pointer;display:inline-block;margin-top:8px;font-size:15px}
.menu-btn{background:#fff;color:#000;border:none;width:50px;height:50px;min-width:50px;font-size:28px;border-radius:10px;cursor:pointer;flex-shrink:0}
.sidebar{position:fixed;top:0;left:-320px;width:300px;max-width:85vw;height:100%;background:#222;border-right:3px solid #00c853;padding:15px;transition:0.3s;z-index:200;overflow-y:auto;overflow-x:hidden}
.sidebar.open{left:0}
.overlay{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.6);z-index:150}
.overlay.show{display:block}
.onglet{background:#333;color:#fff;border:none;width:100%;text-align:left;padding:13px;border-radius:10px;margin-bottom:8px;font-size:16px;cursor:pointer;white-space:normal;word-break:break-word}
.sous-menu{display:none;padding-left:0}
.sous-menu.open{display:block}
.sous-menu button{display:block;width:100%;max-width:100%;text-align:left;color:#fff;background:#2a2a2a;border:none;border-left:4px solid #00c853;padding:11px;border-radius:8px;margin-bottom:8px;cursor:pointer;font-size:15px;white-space:normal;word-break:break-word}
.page{display:none}
.page.active{display:block}
.search-box{background:#222;border:2px solid #00c853;border-radius:12px;padding:15px;margin-bottom:20px}
.search-box input{width:100%;padding:12px;border-radius:10px;border:none;font-size:16px;background:#333;color:#fff;outline:none}
.search-result{display:flex;gap:12px;align-items:center;background:#2a2a2a;border:1px solid #333;border-radius:12px;padding:10px;margin-top:10px;cursor:pointer}
.search-result img{height:60px;image-rendering:pixelated}
.search-result b{color:#fff}
.search-result small{color:#aaa}
</style>
</head>
<body>

<div class="overlay" id="overlay" onclick="toggleMenu()"></div>

<div class="sidebar" id="sidebar">
<button onclick="toggleMenu()" style="background:#ff3d00;color:#fff;border:none;padding:8px 14px;border-radius:10px;cursor:pointer;margin-bottom:15px">✕ Fermer</button>
<h2 style="color:#00ff6a">⛏️ Mineyoutube Wiki</h2>
<button class="onglet" onclick="showPage('accueil');toggleMenu()">🏠 Accueil</button>
<button class="onglet" onclick="toggleSousMenu('menu-youtubeurs')">🎬 Youtubeurs ▼</button>
<div class="sous-menu" id="menu-youtubeurs">
<button onclick="showPage('fuze');toggleMenu()">Fuze III</button>
<button onclick="showPage('frigiel');toggleMenu()">Frigiel</button>
<button onclick="showPage('aypierre');toggleMenu()">Aypierre</button>
<button onclick="showPage('minoc');toggleMenu()">Minoc</button>
<button onclick="showPage('laylo');toggleMenu()">Laylo</button>
<button onclick="showPage('dart');toggleMenu()">Dart</button>
<button onclick="showPage('wyktaur');toggleMenu()">Wyktaur</button>
<button onclick="showPage('wixo');toggleMenu()">Wixo</button>
<button onclick="showPage('ninjaxx');toggleMenu()">Ninjaxx</button>
<button onclick="showPage('naiver');toggleMenu()">Naiver</button>
</div>
<button class="onglet" onclick="toggleSousMenu('menu-serveurs')">🖥️ Serveurs ▼</button>
<div class="sous-menu" id="menu-serveurs">
<button onclick="showPage('paladium');toggleMenu()">Paladium</button>
<button onclick="showPage('nationsglory');toggleMenu()">NationsGlory</button>
<button onclick="showPage('recube');toggleMenu()">Hyping</button>
</div>
</div>

<header>
<button class="menu-btn" onclick="toggleMenu()">☰</button>
<div>
<h1>⛏️ Mineyoutube Wiki</h1>
<p>Le wiki de TOUS les youtubeurs Minecraft FR</p>
</div>
</header>

<div class="container">

<!-- BARRE DE RECHERCHE -->
<div class="search-box">
<input type="text" id="search" placeholder="🔍 Rechercher un youtubeur, un serveur, un thème... ex : Laylo, redstone, horreur" oninput="rechercher()">
<div id="results"></div>
</div>

<!-- ACCUEIL -->
<div id="accueil" class="page active">
<section>
<h2>Bienvenue !</h2>
<p>Retrouve ici les fiches de tous les youtubeurs Minecraft Français.<br>Qu'ils soient de petits youtubeurs ou de gros youtubeurs nous essayons de les documenter !<br><br>Une suggestion ?<br>Contactez nous via cette adresse E-mail</p>
</section>
<section>
<h2>⭐ Youtubeurs</h2>
<div class="card"><img src="https://minotar.net/body/FuzeIII/100.png"><div><h3>Fuze III</h3><p>Paladium, Recube. 3,13 M d'abonnés.</p><button class="btn" onclick="showPage('fuze')">Voir sa fiche →</button></div></div>
<div class="card"><img src="https://minotar.net/body/Frigiel/100.png"><div><h3>Frigiel</h3><p>RP, histoires.</p><button class="btn" onclick="showPage('frigiel')">Voir sa fiche →</button></div></div>
<div class="card"><img src="https://minotar.net/body/Aypierre/100.png"><div><h3>Aypierre</h3><p>Redstone.</p><button class="btn" onclick="showPage('aypierre')">Voir sa fiche →</button></div></div>
<div class="card"><img src="https://minotar.net/body/Minoc/100.png"><div><h3>Minoc</h3><p>Survie hardcore, 100 jours.</p><button class="btn" onclick="showPage('minoc')">Voir sa fiche →</button></div></div>
<div class="card"><img src="https://minotar.net/body/Laylo_/100.png"><div><h3>Laylo</h3><p>Survie hardcore, défis.</p><button class="btn" onclick="showPage('laylo')">Voir sa fiche →</button></div></div>
<div class="card"><img src="https://minotar.net/body/Darteuh/100.png"><div><h3>Dart</h3><p>Survie harcord, PVP.</p><button class="btn" onclick="showPage('dart')">Voir sa fiche →</button></div></div>
<div class="card"><img src="https://minotar.net/body/Wyktaur/100.png"><div><h3>Wyktaur</h3><p>Survie harcord.</p><button class="btn" onclick="showPage('wyktaur')">Voir sa fiche →</button></div></div>
<div class="card"><img src="https://minotar.net/body/Wixo_Metrage/100.png"><div><h3>Wixo</h3><p>Concepts, youtubeurs piégés.</p><button class="btn" onclick="showPage('wixo')">Voir sa fiche →</button></div></div>
<div class="card"><img src="https://minotar.net/body/Ninjaxx/100.png"><div><h3>Ninjaxx</h3><p>Trolls, horreur, From The Fog.</p><button class="btn" onclick="showPage('ninjaxx')">Voir sa fiche →</button></div></div>
<div class="card"><img src="https://minotar.net/body/Naiver/100.png"><div><h3>Naiver</h3><p>Résolution d'escapes games.</p><button class="btn" onclick="showPage('naiver')">Voir sa fiche →</button></div></div>
</section>
</div>

<!-- FUZE III -->
<div id="fuze" class="page">
<div class="infobox"><h2>Fuze III</h2><p style="text-align:center;margin:10px 0"><img src="https://minotar.net/body/FuzeIII/200.png" style="height:200px;image-rendering:pixelated"></p><p><b>Vrai nom :</b> Julien Guichon</p><p><b>Né le :</b> 15 octobre 1998 à Paris (28 ans)</p><p><b>Nationalité :</b> Française</p><p><b>Pseudo Minecraft :</b> FuzeIII, Fuzay, LeVraiFuze</p><p><b>Chaînes YouTube :</b> FuzeIII, Fiouze, Fuzay et Fuze Shorts</p><p><b>Abonnés :</b> 3,13 millions</p><p><b>Vidéos :</b> + de 3 200</p><p><b>Vues totales :</b> 1,88 milliard</p><p><b>Discord :</b> discord.gg/fuzeiii</p><p><b>Twitch :</b> FuzeIII</p><p><b>TikTok :</b> @fuzeiii_yt</p></div>
<section><h2>Qui c'est ?</h2><p><b>Fuze III</b>, de son vrai nom <b>Julien Guichon</b>, est un vidéaste français connu pour ses vidéos <b>Minecraft</b>.</p><p>Il débute sur YouTube à 12 ans sous le pseudo <b>mk83</b>, puis crée sa chaîne FuzeIII à 13 ans en 2011.</p><p>Il devient célèbre avec sa série <b>RedWood</b>, puis avec son serveur <b>Paladium</b>.</p></section>
<section><h2>Ses 3 chaînes</h2><ul><li><b>Fuze III - 3,13 M :</b> Divertissement, IRL</li><li><b>Fiouze - ~750 k :</b> 100% Gaming / Minecraft</li><li><b>Fuzay² - ~540 k :</b> Entrepreneuriat, coulisses de YouTube</li><li><b>Fuze Shorts : ~399k :</b> shorts sur de nombreux concepts minecraft</li></ul></section>
<section><h2>Ses séries cultes</h2><ul><li><b>Paladium :</b> Serveur PVP-Faction moddé. Miner du Paladium, factions, pillages, métiers</li><li><b>Minecraft Moddé :</b> Survie moddée, saison 6 sur la Fuze Corp</li><li><b>2B2T :</b> Le serveur anarchie le plus dur du monde</li><li><b>EarthMC :</b> Il crée FuzeCity et le Queensland</li><li><b>EarthNG :</b> il y fait trois saisons</li></ul></section>
<section><h2>Paladium, c'est quoi ?</h2><p>Paladium est un serveur Minecraft créé le 9 mars 2015 par Fuze, avec Goldorak85 et Lorn87.</p><p>C'est un serveur <b>PVP-Faction Moddé</b> : nouveaux minerais, métiers, pillage de bases, claims, quêtes.</p><p>Il est actuellement en <b>V11</b>.</p></section>
<section><h2>Recube</h2><p>En 2024, après un drama avec nation glory, Fuze annonce la création de recube, une fusion de Palladium et de Nationglory.</p></section>
<section><h2>Entrepreneur</h2><ul><li><b>Paladium Games :</b> Le serveur Paladium + Modded</li><li><b>BlockMedia / SandBlock Studios :</b> Studio de construction Minecraft pour des marques</li><li><b>FuzeShop :</b> Boutique, peluche Didier, BD "Fuze et Didier"</li><li><b>GetCollab :</b> Agence pour les collaborations de créateurs</li></ul><p>Il est connu pour être très transparent : il montre ses chiffres et même ses échecs.</p></section>
<section><h2>Dates clés</h2><ul><li><b>2011 :</b> Création de la chaîne FuzeIII</li><li><b>2015 :</b> Lancement de Paladium et de sa chaine Fiouze</li><li><b>19 oct. 2019 :</b> 1 million d'abonnés</li><li><b>16 mai 2021 :</b> 2 millions d'abonnés</li><li><b>2022 :</b> Fuze Tournament à la Paris Games Week</li><li><b>2025-2026 :</b> Plus de 3,1 millions d'abonnés</li></ul></section>
<button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button>
</div>

<!-- FRIGIEL -->
<div id="frigiel" class="page">
<div class="infobox"><h2>Frigiel</h2><p style="text-align:center;margin:10px 0"><img src="https://minotar.net/body/Frigiel/200.png" style="height:200px;image-rendering:pixelated"></p><p><b>Vrai nom :</b> Alexandre</p><p><b>Pseudo Minecraft :</b> Frigiel</p><p><b>Chaîne YouTube :</b> Frigiel</p><p><b>Abonnés :</b> ~2,8 millions</p><p><b>Connu pour :</b> RP, histoires Minecraft</p><p><b>Compagnon :</b> Fluffy le chien</p></div>
<section><h2>Qui c'est ?</h2><p><b>Frigiel</b> est un des plus anciens youtubeurs Minecraft FR. Il est connu pour ses vidéos <b>RP et histoires</b>, avec des personnages, des voix et des scénarios, comme une série animée.</p><p>Son personnage porte un bonnet et est toujours accompagné de <b>Fluffy</b>, son chien.</p></section>
<section><h2>Ses séries cultes</h2><ul><li><b>Frigiel et Fluffy :</b> Sa série principale, des aventures avec son chien</li><li><b>Les histoires :</b> Des RP complets avec des méchants, des quêtes, des mondes</li><li><b>Les lives / rediffusions :</b> Survie et délires avec sa communauté</li></ul></section>
<section><h2>Son style</h2><p>Frigiel fait du Minecraft <b>familial et scénarisé</b>. Moins de PVP, plus d'histoire, d'humour et de construction.</p></section>
<section><h2>Dates clés</h2><ul><li><b>2011 :</b> Débuts sur YouTube</li><li><b>2012-2015 :</b> Il devient une référence du Minecraft FR</li><li><b>2019 :</b> Plus de 2 millions d'abonnés</li><li><b>2025-2026 :</b> Plus de 2,8 millions d'abonnés</li></ul></section>
<button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button>
</div>

<!-- AYPIERRE -->
<div id="aypierre" class="page">
<div class="infobox"><h2>Aypierre</h2><p style="text-align:center;margin:10px 0"><img src="https://minotar.net/body/Aypierre/200.png" style="height:200px;image-rendering:pixelated"></p><p><b>Vrai nom :</b> Pierre</p><p><b>Pseudo Minecraft :</b> Aypierre</p><p><b>Chaîne YouTube :</b> Aypierre</p><p><b>Abonnés :</b> ~1,6 million</p><p><b>Connu pour :</b> Redstone, survie technique</p></div>
<section><h2>Qui c'est ?</h2><p><b>Aypierre</b> est le youtubeur de la <b>redstone et de la technique</b>. Il explique comment marche Minecraft en profondeur : fermes, machines, automatisation.</p><p>Il a aussi fait de très grosses survies techniques, où il construit des bases immenses et 100% automatiques.</p></section>
<section><h2>Ses séries cultes</h2><ul><li><b>Survie technique :</b> Des mondes où tout est automatisé</li><li><b>Tutos redstone :</b> Fermes à XP, fermes à fer, systèmes de tri</li><li><b>Les défis :</b> Finir Minecraft avec des contraintes</li></ul></section>
<section><h2>Son style</h2><p>Des vidéos calmes, pédagogiques, avec beaucoup d'explications. C'est le youtubeur à regarder si tu veux comprendre Minecraft à fond.</p></section>
<section><h2>Dates clés</h2><ul><li><b>2013 :</b> Débuts sur YouTube</li><li><b>2017-2019 :</b> Il explose avec la redstone et la survie</li><li><b>2021 :</b> Plus de 1 million d'abonnés</li></ul></section>
<button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button>
</div>

<!-- MINOC -->
<div id="minoc" class="page">
<div class="infobox"><h2>Minoc</h2><p style="text-align:center;margin:10px 0"><img src="https://minotar.net/body/Minoc/200.png" style="height:200px;image-rendering:pixelated"></p><p><b>Pseudo Minecraft :</b> Minoc</p><p><b>Chaîne YouTube :</b> @Minoc</p><p><b>Abonnés :</b> ~450 k</p><p><b>Connu pour :</b> 100 jours, hardcore, défis</p></div>
<section><h2>Qui c'est ?</h2><p><b>Minoc</b> est un youtubeur Minecraft FR connu pour ses <b>longs défis en hardcore</b>. Il prend un concept fou et il y joue pendant 100 jours, avec une narration très marrante.</p><p>Il fait très souvent des vidéos avec <b>Laylo, Dart, Wyktaur et Jivreuh.</b></p></section>
<section><h2>Ses séries cultes</h2><ul><li><b>100 jours :</b> 100 jours avec de la lave qui monte, 100 jours avec From The Fog, 100 jours traqué par des youtubeurs...</li><li><b>Survivre 1000 jours en hardcore :</b> Son film complet</li><li><b>Pixelmon / Cobblemon :</b> Survie avec des Pokémon</li></ul></section>
<section><h2>Son style</h2><p>Des vidéos longues, 30 à 60 minutes, très montées, avec beaucoup d'humour et de panique quand ça tourne mal en hardcore.</p></section>
<section><h2>Dates clés</h2><ul><li><b>2017 :</b> Création de la chaîne</li><li><b>2022-2024 :</b> Il perce avec les 100 jours</li><li><b>2026 :</b> ~450 k abonnés</li></ul></section>
<button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button>
</div>

<!-- LAYLO -->
<div id="laylo" class="page">
<div class="infobox"><h2>Laylo</h2><p style="text-align:center;margin:10px 0"><img src="https://minotar.net/body/Laylo_/200.png" style="height:200px;image-rendering:pixelated"></p><p><b>Pseudo Minecraft :</b> Laylo_</p><p><b>Chaîne YouTube :</b> @Laylo</p><p><b>Abonnés :</b> ~630 k</p><p><b>Connu pour :</b> survie en hardcore, défis</p><p><b></p><p><b>Serveur :</b> play.laylo.fr / Hyping</p></div>
<section><h2>Qui c'est ?</h2><p><b>Laylo</b> est un youtubeur Minecraft FR spécialiste des <b>survies hardcore géantes</b>. Son concept le plus connu : survivre en hardcore.</p><p>Il a son propre serveur minecraft : <b>Hyping</b>.</p></section>
<section><h2>Ses séries cultes</h2><ul><li><b>J'ai survécu en hardcore :</b> Son film le plus vu</li><li><b>J'ai survécu 100 jours sur 1 seul bloc :</b> Autre film complet</li><li><b>On doit finir Minecraft mais...</b> Améliorer tous les items, fusionner les items...</li><li><b>Cobblemon / Pixelmon :</b> Défis Pokémon sur Minecraft</li></ul></section>
<section><h2>Son style</h2><p>Des vidéos très travaillées, des grosses constructions, des restaurations de cités, et beaucoup de défis en équipe.</p></section>
<section><h2>Dates clés</h2><ul><li><b>2016 :</b> Création de la chaîne</li><li><b>2022 :</b> Le film des 1000 jours hardcore cartonne</li><li><b>2026 :</b> ~630 k abonnés</li></ul></section>
<button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button>
</div>

<!-- DART -->
<div id="dart" class="page">
<div class="infobox"><h2>Dart</h2><p style="text-align:center;margin:10px 0"><img src="https://minotar.net/body/Darteuh/200.png" style="height:200px;image-rendering:pixelated"></p><p><b>Pseudo Minecraft :</b> Darteuh</p><p><b>Chaîne YouTube :</b> @Darteuh</p><p><b>Connu pour :</b> Défis</p></div>
<section><h2>Qui c'est ?</h2><p><b>Dart</b>, de son pseudo Minecraft <b>Darteuh</b>, est un youtubeur Minecraft FR qui apparait beaucoup avec Laylo, Minoc, Wyktaur et Jivreuh.</p><p>On le voit dans énormément de vidéos en équipe : finir Minecraft avec un twist, se transformer en mobs, boucles temporelles...</p></section>
<section><h2>Ses séries cultes</h2><ul><li><b>Vidéosdéfis :</b> Finir Minecraft mais tout change toutes les 5 minutes</li><li><b>Défis en équipe :</b> Survie, mobs, items améliorés</li><li><b>Ses propres défis :</b> Survie et concepts sur sa chaîne</li></ul></section>
<section><h2>Son style</h2><p>Beaucoup d'humour, de troll et de fun en équipe. C'est souvent lui qui met l'ambiance dans les vidéos de groupe.</p></section>
<button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button>
</div>

<!-- WYKTAUR -->
<div id="wyktaur" class="page">
<div class="infobox"><h2>Wyktaur</h2><p style="text-align:center;margin:10px 0"><img src="https://minotar.net/body/Wyktaur/200.png" style="height:200px;image-rendering:pixelated"></p><p><b>Pseudo Minecraft :</b> Wyktaur</p><p><b>Chaîne YouTube :</b> Wyktaur1</p><p><b>Connu pour :</b> Survie harcord, vidéos entre potes</p></div>
<section><h2>Qui c'est ?</h2><p><b>Wyktaur</b> est un youtubeur Minecraft FR. Il fait des survies harcord, des défis en équipe et des concepts où tout part en vrille.</p><p>Il a aussi une chaîne secondaire où il fait du PokeCraft / survie Pokémon.</p></section>
<section><h2>Ses séries cultes</h2><ul><li><b>Survies harcord :</b></li><li><b>PokeCraft :</b> Survie Pokémon</li><li><b>Survies et défis :</b> Sur sa chaîne principale</li></ul></section>
<section><h2>Son style</h2><p>Des vidéos très dynamiques, beaucoup de montages, et toujours en équipe avec Dart, Minoc, Laylo et Jivreuh.</p></section>
<button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button>
</div>

<!-- WIXO -->
<div id="wixo" class="page">
<div class="infobox"><h2>Wixo</h2><p style="text-align:center;margin:10px 0"><img src="https://minotar.net/body/Wixo_Metrage/200.png" style="height:200px;image-rendering:pixelated"></p><p><b>Pseudo Minecraft :</b> Wixo_Metrage</p><p><b>Chaîne YouTube :</b> @Wixo_Metrage</p><p><b>Connu pour :</b> Concepts géants, youtubeurs piégés</p></div>
<section><h2>Qui c'est ?</h2><p><b>Wixo</b> est un youtubeur Minecraft FR connu pour ses <b>gros concepts scénarisés</b>. Il enferme plein de youtubeurs dans un endroit et ils doivent survivre à des jeux mortels, des épreuves, des mystères.</p></section>
<section><h2>Ses séries cultes</h2><ul><li><b>15 youtubeurs piégés dans un vaisseau spatial :</b> Son gros concept, avec Laylo, ToMiiX, Flyonix...</li><li><b>Youtubeurs piégés :</b> Des concepts où tout le monde doit survivre ensemble</li><li><b>Se transformer en mobs :</b> Shorts et concepts fun</li></ul></section>
<section><h2>Son style</h2><p>Des vidéos très travaillées, comme des films : scénario, décors construits par des builders, voix, suspense. C'est du Minecraft mais en mode émission.</p></section>
<button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button>
</div>

<!-- NINJAXX -->
<div id="ninjaxx" class="page">
<div class="infobox"><h2>Ninjaxx</h2><p style="text-align:center;margin:10px 0"><img src="https://minotar.net/body/Ninjaxx/200.png" style="height:200px;image-rendering:pixelated"></p><p><b>Vrai nom :</b> Tony</p><p><b>Né le :</b> 20 décembre 1998</p><p><b>Pseudo Minecraft :</b> Ninjaxx</p><p><b>Chaîne YouTube :</b> @Ninjaxx</p><p><b>Abonnés :</b> ~1,92 million</p><p><b>Connu pour :</b> Trolls, horreur, défis</p><p><b>Skin :</b> Une glace</p></div>
<section><h2>Qui c'est ?</h2><p><b>Ninjaxx</b>, de son vrai nom <b>Tony</b>, est un youtubeur Minecraft FR avec presque 2 millions d'abonnés. Son personnage Minecraft est une <b>crème glacée</b>.</p><p>Il est connu pour deux types de vidéos : les <b>trolls de noobs</b> et les <b>films d'horreur Minecraft</b>.</p></section>
<section><h2>Ses séries cultes</h2><ul><li><b>J'ai troll un noob avec...</b> Un seul bloc d'XP, le Wither Storm, l'Aether, des items WTF...</li><li><b>From The Fog : Le Film :</b> 100 jours avec des monstres horribles</li><li><b>From The Skye / Broken Script :</b> Ses séries horreur scénarisées</li><li><b>Catastrophes naturelles :</b> Il ajoute les catastrophes les plus réalistes dans Minecraft</li></ul></section>
<section><h2>Son style</h2><p>Des vidéos très montées, beaucoup de voix, d'humour, et de jumpscares dans les vidéos horreur. Il fait aussi des rediffs de lives sur sa chaîne secondaire.</p></section>
<section><h2>Dates clés</h2><ul><li><b>2014 :</b> Création de la chaîne</li><li><b>2016 :</b> Premières vidéos</li><li><b>2022 :</b> Les trolls de noobs explosent</li><li><b>2024 :</b> From The Fog : Le Film, 4,6 M de vues</li><li><b>2026 :</b> ~1,92 million d'abonnés</li></ul></section>
<button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button>
</div>

<!-- NAIVER -->
<div id="naiver" class="page">
<div class="infobox"><h2>Naiver</h2><p style="text-align:center;margin:10px 0"><img src="https://minotar.net/body/Naiver/200.png" style="height:200px;image-rendering:pixelated"></p><p><b>Pseudo Minecraft :</b> Naiver</p><p><b>Chaîne YouTube :</b> @Naiver</p><p><b>Connu pour :</b> résolution d'escapes games</p></div>
<section><h2>Qui c'est ?</h2><p><b>Naiver</b> est un youtubeur Minecraft qui résoud des prisons et expose les tricheries des autres youtubeurs lorsqu'ils résolvent des prisons minecraft</p></section>
<section><h2>Ses séries cultes</h2><ul><li>N'a fait que très peu de vidéos, principalement sur des escapes games</li></ul></section>
<section><h2>Son style</h2><p>Des vidéos longues et du storytelling.</p></section>
<button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button>
</div>

<!-- PALADIUM -->
<div id="paladium" class="page"><section><h2>Paladium</h2><p> Palladium est un serveur Minecraft créé le 9 mars 2015 par Fuze, Goldorak85 et Lorn87. C'est un serveur PVP-Faction Moddé sur lequel vous pourrez créer ou rejoindre factions et jouer en solo.</p><button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button></section></div>

<!-- NATIONSGLORY -->
<div id="nationsglory" class="page"><section><h2>🌍 NationsGlory</h2><p> Ce Serveur  a éré créé en 2013 par Balix et MisterSand. Son but est simple : créer son pays sur la carte de la Terre. Sur ce serveur de nombreux items modés tel que des hélicoptères ou des missiles ont été rajoutés.</p><button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button></section></div>

<!-- HYPING -->
<div id="recube" class="page"><section><h2> Hyping</h2><p>Hyping est un serveur multijoueurs basé sur le thème du skyblock.Il à été crée en ? par laylo.</p><button class="btn" onclick="showPage('accueil')">← Retour à l'accueil</button></section></div>

</div>

<footer>Mineyoutube Wiki - Site de fans non-officiel - 2026<br>Une remarque ? Une suggestion ? Contactez nous</footer>

<script>
const DATA = [
{id:'fuze', nom:'Fuze III', desc:'Paladium, Recube. 3,13 M', img:'https://minotar.net/body/FuzeIII/100.png', mots:'fuze julien guichon paladium recube entrepreneur modde 2b2t earthmc'},
{id:'frigiel', nom:'Frigiel', desc:'RP, histoires, Fluffy', img:'https://minotar.net/body/Frigiel/100.png', mots:'frigiel fluffy rp histoire alexandre'},
{id:'aypierre', nom:'Aypierre', desc:'Redstone, survie technique', img:'https://minotar.net/body/Aypierre/100.png', mots:'aypierre pierre redstone technique ferme machine'},
{id:'minoc', nom:'Minoc', desc:'Survie hardcore, 100 jours', img:'https://minotar.net/body/Minoc/100.png', mots:'minoc hardcore 100 jours 1000 jours coolos pixelmon'},
{id:'laylo', nom:'Laylo', desc:'Survie hardcore, défis, Hyping', img:'https://minotar.net/body/Laylo_/100.png', mots:'laylo hardcore 1000 jours 1 bloc hyping coolos'},
{id:'dart', nom:'Dart', desc:'Survie harcord, PVP', img:'https://minotar.net/body/Darteuh/100.png', mots:'dart darteuh coolos defi equipe mob pvp harcord'},
{id:'wyktaur', nom:'Wyktaur', desc:'Survie harcord', img:'https://minotar.net/body/Wyktaur/100.png', mots:'wyktaur wictaur coolos pokecraft harcord'},
{id:'wixo', nom:'Wixo', desc:'Concepts, youtubeurs piégés', img:'https://minotar.net/body/Wixo_Metrage/100.png', mots:'wixo metrage piege vaisseau spatial concept'},
{id:'ninjaxx', nom:'Ninjaxx', desc:'Trolls, horreur, From The Fog', img:'https://minotar.net/body/Ninjaxx/100.png', mots:'ninjaxx tony troll noob horreur fog skye glace'},
{id:'naiver', nom:'Naiver', desc:'Résolution d escapes games, prisons', img:'https://minotar.net/body/Naiver/100.png', mots:'naiver escape game prison triche'},
{id:'paladium', nom:'Paladium', desc:'Serveur PVP-Faction moddé de Fuze', img:'', mots:'paladium serveur pvp faction fuze'},
{id:'nationsglory', nom:'NationsGlory', desc:'Serveur des pays', img:'', mots:'nationsglory serveur pays guerre balix mistersand'},
{id:'recube', nom:'Hyping', desc:'Serveur skyblock de Laylo', img:'', mots:'hyping recube serveur skyblock laylo'}
];
function toggleMenu(){document.getElementById('sidebar').classList.toggle('open');document.getElementById('overlay').classList.toggle('show');}
function toggleSousMenu(id){document.getElementById(id).classList.toggle('open');}
function showPage(id){let pages=document.querySelectorAll('.page');pages.forEach(p=>p.classList.remove('active'));document.getElementById(id).classList.add('active');document.getElementById('search').value='';document.getElementById('results').innerHTML='';window.scrollTo(0,0);}
function rechercher(){
let q=document.getElementById('search').value.toLowerCase().trim();
let box=document.getElementById('results');
if(q.length<2){box.innerHTML='';return;}
let found=DATA.filter(d=>(d.nom.toLowerCase()+d.desc.toLowerCase()+d.mots).includes(q));
if(found.length==0){box.innerHTML='<p style="color:#aaa;margin:10px 0">Aucun résultat pour "'+q+'"</p>';return;}
box.innerHTML=found.map(d=>'<div class="search-result" onclick="showPage(\''+d.id+'\')">'+(d.img?'<img src="'+d.img+'">':'<span style="font-size:30px">🖥️</span>')+'<div><b>'+d.nom+'</b><br><small>'+d.desc+'</small></div></div>').join('');
}
</script>

</body>
</html>
