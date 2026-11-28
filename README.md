<div align="center">

<img src="icon-512.png" alt="Logo Givréo" width="128">

# Givréo

**Le guidage GPS du salage hivernal – Itinéraire n°3 (Soissons)**

Voies prioritaires, puis voies secondaires · points numérotés · noms de rues · journal · sel · incidents · carte hors-ligne

### 👉 [Ouvrir l'application](https://guerguet-matisse.github.io/GIVREO/) 👈

![Gratuit](https://img.shields.io/badge/gratuit-oui-5be39a)
![Hors-ligne](https://img.shields.io/badge/mode-hors--ligne-3ea8ff)
![Licence](https://img.shields.io/badge/licence-tous%20droits%20r%C3%A9serv%C3%A9s-ff5a4d)

</div>

---

## 📱 Installer l'application sur ton téléphone

Ouvre **https://guerguet-matisse.github.io/GIVREO/** sur ton téléphone.

| Téléphone | Comment faire |
|---|---|
| **Android** (Chrome) | Menu **⋮** → **Installer l'application** |
| **iPhone** (Safari) | **Partager** → **Sur l'écran d'accueil** |

> 💡 Ouvre l'application une première fois **avec du réseau** : la carte se met en mémoire et l'application démarre ensuite instantanément, même avec une mauvaise connexion.

---

## 🧭 Premier lancement : caler le circuit (1 minute)

Les points viennent d'un plan papier. Pour qu'ils tombent sur les bonnes rues, fais ce calage **une seule fois** :

1. Ouvre l'onglet **Tournée** → **Caler le circuit**.
2. Touche sur la carte l'endroit de chaque repère demandé :
   1. le **point n°1** : début du circuit, avenue de Coucy ;
   2. le **rond-point des États-Unis** (point n°6) ;
   3. le **pont sur l'Aisne vers Pasly** (point n°12).
3. L'application recale le circuit et le colle sur les rues. Attends le message de confirmation.

> 🎯 **Pour une précision parfaite** : roule le circuit une fois avec **Enregistrer ma trace** (voir plus bas). Ta vraie trace GPS remplace alors le tracé approximatif.

---

## 🚚 Pendant la tournée

Appuie sur **Démarrer** et autorise la localisation.

- **La plaque de rue** en haut affiche la rue du prochain point, son numéro, la distance et la direction.
- **La barre de progression** indique le pourcentage fait, les kilomètres restants et l'**heure de fin estimée**.
- **Les points se valident tout seuls** à l'approche (35 m par défaut). Après les voies prioritaires, l'application enchaîne sur les secondaires.
- **Les alertes d'approche** (à 300 m puis 100 m) préviennent avant chaque point, et surtout avant chaque **demi-tour**, par bannière, vibration et voix.
- **« Hors itinéraire »** s'affiche en rouge si tu t'écartes de plus de 80 m du tracé.
- L'**écran reste allumé** pendant le guidage.

### Les boutons du bas

| Bouton | Action |
|---|---|
| **Démarrer / Arrêter** | active ou coupe le GPS |
| **◀ ▶** | point précédent / suivant à la main |
| **⚠** (à droite de la carte) | signaler un incident ou marquer une voie impraticable |
| **Tournée** | liste des points, outils, météo |
| **Sel** | dose conseillée, consommation, stock restant dans le camion |
| **Journal** | heures, kilomètres, sel, notes, export |
| **Réglages** | thème, taille du texte, voix, distance de validation |

À droite de la carte : le bouton **⌖** garde la carte centrée sur toi (il se désactive si tu déplaces la carte), le bouton **☾** bascule jour / nuit.

---

## 🛰️ Précision du GPS et alertes

- **Position lissée** (filtre de Kalman) : les fixes imprécis (± 60 m et plus) sont écartés. Le voyant 🟢🟠🔴 de la barre d'état donne la précision et la vitesse.
- **Marqueur fluide** avec flèche de cap ; la carte garde de la **place devant le camion**.
- **Vitesse et cap calculés** à partir des positions si le téléphone ne les donne pas.
- **Signal perdu** : alerte après 15 s, relance automatique du GPS après 30 s, reprise au retour sur l'appli.
- **Alertes saleuse** : vitesse trop élevée (réglable), hors itinéraire plus de 8 s, saleuse en marche à l'arrêt, fin de circuit, sel insuffisant pour finir.
- **Bilan** : vitesse moyenne et maximale, temps d'arrêt.
- **Simuler un parcours** (onglet Tournée) : un faux camion roule sur le circuit pour tout tester sans sortir.

---

## ✅ Check-list de départ

Avant chaque tournée, **Démarrer** ouvre une check-list (lame, saleuse, sel noté, gyrophare, carburant, téléphone chargé). Coche chaque point, ajoute ou retire des éléments, puis **Démarrer la tournée**. Tu peux la désactiver dans **Réglages**.

---

## ⚠️ Incidents et voies bloquées

Le bouton rouge **⚠** à droite de la carte ouvre le signalement :

- **Incident** : choisis un type (véhicule gênant, arbre tombé, verglas persistant, accident, autre), ajoute une note et, si tu veux, une **photo**. L'application enregistre la **position** et l'**heure**. Les incidents des dernières 48 h s'affichent en rouge sur la carte.
- **Voie impraticable** : « Sauter ce point » marque la voie comme bloquée, l'application passe au point suivant et le note dans le journal. Les voies bloquées sont barrées dans la liste et grisées sur la carte. Touche-en une dans la liste pour la débloquer, ou utilise **Tournée → Débloquer les voies**.

---

## 🧂 Sel : dose, consommation, stock

L'onglet **Sel** s'appuie sur la météo pour proposer une dose, que tu peux modifier :

| Situation | Dose conseillée |
|---|---|
| Pas de gel | aucun salage |
| Gel possible | 10 g/m² (préventif) |
| Verglas probable | 20 g/m² (curatif), davantage par grand froid |

- **Consommation** : dose × largeur salée = kg par kilomètre (par exemple 20 g/m² × 6 m = 120 kg/km).
- **Stock** : indique le sel dans le camion au départ. Avec **Saleuse active**, l'application décompte le sel selon la distance roulée, affiche le sel restant et te prévient s'il **manque du sel** pour finir la tournée.

> ⚠️ Dose indicative : suis les consignes de ton service.

---

## ❄️ Météo et risque de verglas

L'onglet **Tournée** et la barre du haut affichent la température et un indicateur calculé sur les 12 prochaines heures (source : Open-Meteo, sans compte) :

| Indicateur | Signification |
|---|---|
| 🟢 **Pas de gel** | rien à signaler |
| 🟠 **Gel possible** | température ou sol proche de 0 °C, à surveiller |
| 🔴 **Verglas probable** | gel et précipitations prévus, salage conseillé |

> ⚠️ Indicatif seulement : il ne remplace pas la vigilance Météo-France.

---

## 📒 Journal de tournée

Une tournée démarre quand tu appuies sur **Démarrer** et se termine à la fin du circuit (ou avec **Terminer la tournée**). L'application note :

- l'heure de départ et de fin, la durée et les **kilomètres** parcourus ;
- l'**heure de passage à chaque point** ;
- la **quantité de sel** (à saisir) et tes **notes** ;
- la météo au départ.

Touche une tournée de l'historique pour la sélectionner :

- **Partager le bilan**, **Bilan par SMS** ou **Bilan WhatsApp** : un résumé prêt à envoyer (durée, kilomètres, sel, incidents).
- **Rejouer sur la carte** : la tournée se rejoue à vitesse accélérée (×10 à ×300) à partir de ta trace GPS, gardée pour les 10 dernières tournées.
- **Exporter CSV** s'ouvre dans Excel, **Imprimer / PDF** génère un compte rendu avec les incidents.

### 📊 Statistiques

Sous le journal : durée moyenne et kilomètres par circuit, **comparaison de la dernière tournée avec la moyenne des précédentes**, et **sel utilisé par mois**.

---

## 🛰️ Enregistrer ta vraie trace (précision maximale)

1. Onglet **Tournée** → **Enregistrer ma trace**.
2. Roule la partie du circuit concernée (prioritaires ou secondaires).
3. Appuie sur **Arrêter l'enregistrement**, puis accepte de **recaler les numéros de points** sur ta trace.

La trace est simplifiée (quelques mètres de tolérance) pour rester légère. **Effacer ma trace** revient au tracé calculé.

---

## 📴 Carte hors-ligne

**Réglages → Carte hors-ligne → Télécharger la zone** enregistre les tuiles du circuit et de ses environs (environ 800 m autour, zooms 13 à 16, de l'ordre de 10 Mo). Fais-le une fois avec du réseau : la carte ne reste plus grise dans une zone sans couverture. Aux zooms plus proches, les tuiles sont gardées au fil de ta navigation.

---

## 🗺️ Autres circuits : import et export

- **Importer GPX / JSON** : ajoute un autre circuit (itinéraire n°1, n°2…). Un GPX avec des points de passage devient une liste de points numérotés, un GPX avec une trace devient un tracé. Il apparaît dans le menu **Tournée**.
- **Exporter GPX** : la partie en cours, avec ses points et sa trace, lisible dans les autres applications GPS.
- **Exporter JSON** : sauvegarde les points de la tournée.

---

## ✏️ Corriger un point

**Tournée → Éditer les points** : glisse un point à la bonne place, ou touche-le pour renommer la rue. Tes corrections restent enregistrées sur ton téléphone.

---

## ♿ Confort de conduite

- **Thème Auto / Nuit / Jour** : en Auto, la nuit tombe à 18 h et se lève à 7 h.
- **Taille du texte** Normal / Grand / Très grand (**Réglages**).
- Boutons larges, utilisables avec des gants.

---

## ❓ Problèmes fréquents

| Problème | Solution |
|---|---|
| Le GPS ne démarre pas | Autorise la localisation pour le site dans les réglages du navigateur |
| La carte reste grise | Vérifie ta connexion, puis recharge la page |
| Les tracés sont en pointillés | **Tournée → Aligner sur les rues** (réseau nécessaire) |
| Les points sont décalés | Refais le calage, ou enregistre ta trace |
| L'ancienne version s'affiche | Ferme complètement l'application, puis rouvre-la |

---

## ⚠️ À savoir

- Tant que le calage n'est pas fait, les positions sont **approximatives**, et certaines voies secondaires portent un nom générique.
- Le **suivi en direct des camions** et les **notifications quand l'application est fermée** ne sont pas inclus : ils demandent un serveur.
- Les cartes viennent des serveurs publics d'OpenStreetMap, prévus pour un usage léger : le téléchargement hors-ligne est volontairement modeste et espacé.
- Cette application est une **aide à la navigation** : respecte toujours le code de la route et la signalisation.

---

## 🛠️ Pour les développeurs

Application web (PWA) en HTML / CSS / JavaScript pur, sans framework ni étape de build.
Composants tiers : [Leaflet](https://leafletjs.com) · [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL) · [OSRM](https://project-osrm.org) · [Open-Meteo](https://open-meteo.com).

```
GIVREO/
├── index.html            structure de l'interface
├── style.css             thèmes nuit / jour, plaque de rue, panneaux
├── app.js                carte, guidage, GPS, trace, journal, météo, import/export
├── lib.js                calculs purs (géométrie, GPX, CSV, verglas) – testés sous Node
├── data.js               points des deux itinéraires + calage GPS
├── sw.js                 service worker (hors-ligne, zone téléchargée, tuiles plafonnées à 1 200)
├── manifest.webmanifest  installation sur téléphone
├── icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, favicon-*.png   icônes
└── LICENSE               licence propriétaire
```

Performance : rendu des tracés en canvas, marqueurs mis à jour uniquement quand ils changent, logique GPS limitée à ~2 calculs par seconde, traces simplifiées (Douglas-Peucker), sauvegardes différées, chargement instantané grâce au cache.

Tester en local : `python -m http.server 8000`, puis <http://localhost:8000>.
Déploiement : GitHub Pages, branche `main`, dossier `/ (root)`.

---

## 📜 Licence

© 2026 Matisse Guerguet – **Tous droits réservés.**
Le code, les données d'itinéraires et l'interface sont la propriété exclusive de l'auteur : toute copie, modification, redistribution ou réutilisation sans autorisation écrite est interdite. L'utilisation de l'application en ligne reste libre.
Les composants tiers (Leaflet, OpenStreetMap, OSRM, Open-Meteo) gardent leurs propres licences. Voir le fichier [LICENSE](LICENSE).
