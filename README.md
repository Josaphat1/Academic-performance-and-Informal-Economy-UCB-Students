 # Performance académique et exercice d'une activité informelle
**Cas des étudiants de la Faculté des Sciences Économiques et de Gestion - UCB**

## 📌 Présentation du projet
Ce projet analyse l'impact du travail informel sur la réussite académique (moyenne générale/validation des crédits) des étudiants de l'Université Catholique de Bukavu (UCB).

## 📊 Données & Méthodologie
- **Collecte :** Enquête auprès de 384 étudiants via KoboCollect.
- **Variables clés :**
  - *Dépendante :* Performance académique mésurée par la moyenne générale annuelle.
  - *Indépendante d'intérêt :* Statut d'emploi informel (Heures travaillées/semaine, type d'activité).
  - *Contrôles :* Genre, niveau d'étude, revenu du ménage, assiduité.
- **Modèle économétrique :** Régression linéaire (MCO) et modèle Logit binominal pour mesurer la probabilité de réussite.

## 📈 Résultats clés
*(Insérez ici une figure clé issue du dossier outputs/figures)*
![Distribution des notes](outputs/figures/graph_main.png)

- L'exercice d'une activité informelle de plus de $X$ heures par semaine réduit la moyenne académique de $\beta$ points ($p < 0.05$).
- [Autre constatation économétrique clé].

## 🛠️ Structure & Reproductibilité
1. Executer `scripts/01_cleaning.do` sur les données brutes.
2. Executer `scripts/03_econometrics.do` pour régénérer les tableaux de régression dans `outputs/tables/`.
