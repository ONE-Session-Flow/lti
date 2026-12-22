# SPI • LTI Gestion (app installable)

Page d'installation de SPI • LTI Gestion : le suivi des tâches du collège et du comité de service. Chrome (Android,
ordinateur) ou Safari (iPhone) l'installe comme une application, avec son icône et sans barre d'adresse, et y affiche
l'app, servie par Google Apps Script. On s'y connecte avec son adresse e-mail (code reçu par mail), sur invitation.
Aucune donnée ici : la page ne contient que l'habillage.

- `index.html` : l'app en pleine page, dans un cadre sans cookies ; garde sa copie locale (connexion, thème).
- `manifest.webmanifest` : nom, icônes, affichage sans barre d'adresse (`id` `/lti/`, propre à cette app sur le site).
- `sw.js` : garde la page et les icônes pour un lancement rapide ; l'app passe toujours par le réseau.
- `icons/` : coche blanche sur le bleu de l'app, en carré arrondi et en version pleine (sources `icon.svg`, `maskable.svg`).

Installer : Android, Chrome, menu ⋮, "Installer l'application" · iPhone, Safari, Partager, "Sur l'écran d'accueil" ·
ordinateur, Chrome ou Edge, icône d'installation dans la barre d'adresse.
