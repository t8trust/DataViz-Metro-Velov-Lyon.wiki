Welcome to the DataViz-Metro-Velov-Lyon wiki!

<html>
<body>
<!--StartFragment--><h1><strong>Wiki du Projet : Analyse de l’impact des stations de métro sur l’utilisation des vélos en libre-service à Lyon</strong></h1><h2><strong>Introduction</strong></h2><h3>Objectifs</h3><ul><li>Étudier la corrélation entre les stations de métro et l’utilisation des stations Vélo'v à proximité.</li><li>Visualiser les variations spatio-temporelles des emprunts de vélos.</li></ul><h3>Datasets Utilisés</h3><ol><li><strong>Stations de Métro (SYTRAL-TCL)</strong><ul><li>Description : Liste des stations avec leurs coordonnées GPS.</li></ul></li><li><strong>Historique Vélo'v (Grand Lyon)</strong><ul><li>Description : Disponibilités des vélos aux stations.</li></ul></li><li><strong>Localisation des stations Vélo'v</strong><ul><li>Coordonnées GPS des stations.</li></ul></li></ol><hr>

<h2><strong>Chronologie du Projet</strong></h2>
<table>
  <thead>
    <tr>
      <th>Date</th>
      <th>Activité</th>
      <th>Détails</th>
      <th>Problèmes rencontrés</th>
      <th>Solutions apportées</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>20/12/2024</td>
      <td>Réunion de lancement</td>
      <td>Définition du plan</td>
      <td>Manque de données TCL sur horaires précis</td>
      <td>Analyse sans heure précise</td>
    </tr>
    <tr>
      <td>23/12/2024</td>
      <td>Premier prototype</td>
      <td>Carte avec points stations Vélo'v</td>
      <td>Données non synchronisées</td>
      <td>Ajout d’un slider pour ajuster plages horaires</td>
    </tr>
    <tr>
      <td>27/12/2024</td>
      <td>Visualisation Heatmap</td>
      <td>Ajout de la heatmap des vélos empruntés</td>
      <td>Difficulté avec la librairie leaflet-heat</td>
      <td>Chargement correct via CDN</td>
    </tr>
    <tr>
      <td>02/01/2025</td>
      <td>Intégration des graphiques</td>
      <td>Courbes horaires et journalières</td>
      <td>Long chargement des données</td>
      <td>Chargement asynchrone des CSV</td>
    </tr>
    <tr>
      <td>07/01/2025</td>
      <td>Test des filtres dynamiques</td>
      <td>Affinage des plages horaires</td>
      <td>Problème de rendu des données sur 30 minutes</td>
      <td>Correction des index minute et hour</td>
    </tr>
    <tr>
      <td>14/01/2025</td>
      <td>Présentation initiale</td>
      <td>Présentation des résultats et méthodologie</td>
      <td>Voir section "Améliorations demandées"</td>
      <td></td>
    </tr>
    <tr>
      <td>21/01/2025</td>
      <td>Rendus finaux</td>
      <td>Intégration des améliorations demandées</td>
      <td>Problèmes résolus</td>
      <td></td>
    </tr>
  </tbody>
</table>
  

<hr><h2><strong>Développement Technique</strong></h2><h3>Visualisation des Données</h3><ol><li><p><strong>Carte interactive avec Leaflet.js</strong></p><ul><li>Affichage des stations Vélo'v et de métro avec des marqueurs.</li><li>Heatmap pour visualiser l’intensité des emprunts de vélos (calcul basée sur la disponibilité par station).</li></ul></li><li><p><strong>Graphiques temporels avec D3.js</strong></p><ul><li>Courbes horaires et journalières pour analyser les tendances d’utilisation des Vélo'v.</li></ul></li></ol><h3>Problèmes Techniques et Solutions</h3><ul><li><p><strong>Synchronisation des plages horaires</strong></p><ul><li><strong>Problème</strong> : Décalages dans les plages horaires des départs/arrivées.</li><li><strong>Solution</strong> : Slider interactif pour ajuster les périodes temporelles.</li></ul></li><li><p><strong>Chargement des datasets volumineux</strong></p><ul><li><strong>Problème</strong> : Long délai pour charger les fichiers CSV (~100 000 lignes).</li><li><strong>Solution</strong> : Découpage des fichiers par jour via un script Python et chargement progressif en JSON.</li></ul></li></ul><hr><h2><strong>Analyse des Résultats</strong></h2><ul><li><strong>Corrélation observée</strong> : Les pics d’emprunt de Vélo'v coïncident souvent avec les stations de métro proches, notamment à <strong>Charpennes</strong> et <strong>Bellecour</strong>.</li><li><strong>Anomalies</strong> : Faible utilisation le dimanche matin en dehors des centres commerciaux.</li></ul><hr><h2><strong>Améliorations Demandées (post-14/01/2025)</strong></h2><ol><li><strong>Intégration Heatmap et Disponibilité</strong> : Finalisé.</li><li><strong>Correction des barres (Vue moyenne vélos)</strong> : Résolu.</li><li><strong>Fusion des vues sur une seule page</strong> : Implémenté.</li><li><strong>Meilleur choix des valeurs par défaut</strong> : Ajusté.</li><li><strong>Vue "Average Bikes" - Correction des bugs</strong> : Finalisé.</li><li><strong>Laps temporel élargi (1 mois)</strong> : Intégré (supprime eventuellement, voir la video dans la racine du projet).</li><li><strong>Meilleurs sélecteurs temporels</strong> : Implémentés.</li></ol><hr><h2><strong>Rendus Finaux</strong></h2><ul><li>Date : <strong>21/01/2025</strong></li><li>Description : Intégration des améliorations et soumission des livrables finaux.</li><li>Changements majeurs :<ul><li>Slider temporel optimisé pour 1 mois.</li><li>Meilleure expérience utilisateur grâce à une fusion des vues.</li><li>Visualisation enrichie pour la présentation des données.</li></ul></li></ul><!--EndFragment-->
</body>
</html>