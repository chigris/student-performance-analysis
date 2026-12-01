# Analyse des facteurs influençant la réussite scolaire

## Objectif du projet
L'objectif de ce projet est d'explorer et d'analyser un jeu de données éducatif afin d'identifier les principaux facteurs qui influencent la réussite scolaire des étudiants. À travers des techniques de nettoyage de données, d'analyse statistique et de visualisation avec Python, cette étude vise à mettre en évidence l'impact de différentes variables sur les performances académiques.

---

## Jeu de Données (Dataset)
* **Source :** [UCI Machine Learning Repository - Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance)
* **Fichiers utilisés :** 
  * `student-mat.csv` : Performances des élèves en mathématiques (395 lignes, 33 colonnes).
  * `student-por.csv` : Performances des élèves en langue portugaise (649 lignes, 33 colonnes).
* **Principales variables étudiées :**
  * **Profil & Famille :** `sex` (sexe), `age` (âge), `Medu` / `Fedu` (niveau d'éducation des parents).
  * **Habitudes & Assiduité :** `studytime` (temps d'étude hebdomadaire), `failures` (échecs scolaires passés), `absences` (nombre d'absences), `goout` (sorties entre amis).
  * **Résultats :** `G1` (note 1er trimestre), `G2` (note 2ème trimestre), et `G3` (note finale sur 20).

## Technologies utilisées
* **Langage :** Python 3.14
* **Bibliothèques :**
  * `Pandas` & `NumPy` (manipulation et nettoyage des données)
  * `Matplotlib` (visualisation des données)

---

## 🔍 Étapes de l'Analyse
1. **Chargement et exploration initiale :** Inspection des dimensions (`shape`), des types de données et vérification des valeurs manquantes.
2. **Analyse comparative :** Comparaison des distributions des notes finales (`G3`) entre les mathématiques et le portugais.
3. **Analyse des corrélations et des facteurs clés :** Étude de l'impact du temps d'étude, des absences, des échecs antérieurs et du soutien familial sur la note finale.
4. **Visualisation :** Création de graphiques (histogrammes, boxplots, matrices de corrélation) pour illustrer les tendances observées.

---

## 📈 Principaux Résultats et Visualisations

### 1. Impact du temps d'étude sur les notes : Maths vs Portugais
![Graphique 1](images/graphique_1.png)
* **Observation :** Les notes moyennes augmentent avec le temps d'étude (jusqu'à 10h) et restent toujours plus élevées en portugais qu'en mathématiques.   

### 2. Impact des absences sur la note finale (avec régression linéaire) 
![Graphique 2](images/graphique_2.png)
* **Observation :** L'augmentation des absences fait baisser les notes en portugais, tandis qu'elle n'a pas d'impact négatif visible sur la tendance globale en mathématiques (influencée par quelques valeurs extrêmes).

### 3. Impact du soutien familial sur la note finale 
![Graphique 3](images/graphique_3.png)
* **Observation :** Le soutien familial (famsup) a un impact très limité sur la note finale, avec une légère hausse en portugais et une très faible baisse en mathématiques pour les élèves qui en bénéficient.

---

## 💡 Conclusion
Cette analyse met en évidence que la réussite scolaire ne dépend pas d'un seul facteur isolé, mais d'une combinaison d'éléments :
* **La régularité :** Les notes des trimestres précédents (`G1` et `G2`) sont les indicateurs les plus fiables de la note finale (`G3`).
* **L'engagement scolaire :** Un temps d'étude régulier et un faible taux d'absentéisme favorisent de meilleurs résultats.
* **L'historique scolaire :** Les échecs antérieurs ont un impact négatif significatif sur la performance actuelle.

---

## 📂 Structure du Projet

student-performance-analysis/
├── data/               # Jeux de données (student-mat.csv, student-por.csv)
├── images/             # Graphiques générés par le script
├── analyse.ipynb                # Code source Python
├── requirements.txt    # Dépendances du projet
├── .gitignore
└── README.md           # Documentation du projet
