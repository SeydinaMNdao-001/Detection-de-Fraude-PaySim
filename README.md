# Détection de fraude sur des transactions de mobile money
 
Modèle de machine learning qui détecte les transactions frauduleuses de mobile money, servi par une **API FastAPI** avec une **interface web**.
 
Le projet couvre tout le cycle : analyse exploratoire, préparation des données, comparaison de modèles et de méthodes de rééquilibrage, choix du seuil de décision, puis déploiement.
 
![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-F7931E?logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.139-009688?logo=fastapi&logoColor=white)
 
<!-- Ajoutez ici une capture de l'interface : ![Interface](docs/interface.png) -->
 
---
 
## Résultats
 
Modèle retenu : **Random Forest** entraîné sur les données d'origine, sans rééquilibrage, avec un **seuil de décision optimisé à 0,53**.
 
| Métrique (classe fraude, jeu de test) | Valeur |
|---|---|
| Précision | **0,774** : 77 % des alertes sont de vraies fraudes |
| Rappel | **0,462** : 46 % des fraudes sont détectées |
| F1-score | **0,579** |
| PR-AUC | **0,546** |
| ROC-AUC | 0,838 |
 
Le jeu de test contient 1 272 524 transactions, dont 1 643 fraudes.
 
> **Pourquoi la PR-AUC plutôt que la ROC-AUC ?** Avec seulement 0,13 % de fraudes, la ROC-AUC reste élevée même quand le modèle génère beaucoup de fausses alertes. La PR-AUC mesure directement la qualité des alertes sur la classe rare : c'est la métrique la plus honnête ici.
 
---
 
## Données
 
- **Source** : [PaySim, Synthetic Financial Datasets For Fraud Detection](https://www.kaggle.com/datasets/ealaxi/paysim1) (Kaggle). Ce sont des transactions de mobile money simulées à partir de journaux réels d'un service opérant dans un pays africain.
- **Volume** : 6 362 620 transactions sur 30 jours (744 heures).
- **Classe cible** : `isFraud`, avec **8 213 fraudes (0,13 %)**. Le jeu est donc très déséquilibré.
 
Le fichier `mobile_money.csv` (environ 490 Mo) **n'est pas versionné**. Téléchargez-le sur Kaggle et placez-le dans `ML/` sous ce nom.
 
---
 
## Démarche
 
### 1. Préparation des données
- `step` (heure de simulation) est transformé en **`day`** (1–31) et **`hour`** (0–23).
- Les colonnes de soldes (`oldbalanceOrg`, `newbalanceOrig`, `oldbalanceDest`, `newbalanceDest`) sont **supprimées**. Les transactions frauduleuses sont annulées dans ce jeu, donc ces colonnes révèlent la réponse : c'est une **fuite de données**, comme le recommande la documentation du jeu.
- `nameOrig` est supprimé (identifiants presque tous uniques).
- `nameDest` devient **`isMerchantDest`** (le destinataire est-il un marchand ?).
- `type` est encodé en variables binaires (`type_CASH_OUT`, `type_DEBIT`, `type_PAYMENT`, `type_TRANSFER`).
- `isFlaggedFraud` est écarté : ses 16 alertes sont toutes de vraies fraudes, mais il en manque 8 197. C'est un sous-ensemble de la cible, pas une variable explicative.
 
**Variables finales** : `amount`, `day`, `hour`, `type_CASH_OUT`, `type_DEBIT`, `type_PAYMENT`, `type_TRANSFER`, `isMerchantDest`.
 
### 2. Découpage
Train / test en 80 / 20, **stratifié** sur `isFraud` (`random_state=42`) pour garder la même proportion de fraudes dans les deux jeux.
 
### 3. Comparaison des modèles
Deux modèles × quatre traitements du déséquilibre (bibliothèque `imbalanced-learn`). Scores sur la classe fraude, au seuil par défaut de 0,5 :
 
| Modèle | Rééquilibrage | Précision | Rappel | F1 |
|---|---|---|---|---|
| **Random Forest** | **Aucun** | **0,746** | **0,469** | **0,576** |
| Random Forest | Oversampling | 0,521 | 0,486 | 0,503 |
| Random Forest | SMOTE | 0,052 | 0,629 | 0,096 |
| Random Forest | Undersampling | 0,010 | 0,899 | 0,020 |
| Gradient Boosting | Aucun | 0,504 | 0,292 | 0,370 |
| Gradient Boosting | SMOTE | 0,015 | 0,794 | 0,029 |
| Gradient Boosting | Oversampling | 0,015 | 0,890 | 0,029 |
| Gradient Boosting | Undersampling | 0,012 | 0,904 | 0,023 |
 
**Constat** : le rééquilibrage augmente le rappel, mais fait s'effondrer la précision, avec des milliers de fausses alertes. Le Random Forest gère déjà bien le déséquilibre grâce au bagging. Il donne de loin le meilleur compromis sur les données d'origine.
 
### 4. Choix du seuil
À partir de la courbe précision-rappel du modèle retenu, le seuil qui **maximise le F1-score** est **0,53**. Au-dessus de ce seuil de probabilité, la transaction est signalée comme frauduleuse.
 
---
 
## Structure du projet
 
```
.
├── api/
│   ├── main.py            # API FastAPI : charge le modèle et expose /predict
│   └── static/            # Interface web (HTML, CSS, JavaScript)
├── ML/
│   ├── ml.ipynb           # Notebook : EDA, modélisation, évaluation
│   ├── info.txt           # Description du jeu de données
│   ├── mobile_money.csv   # Données (à télécharger, non versionnées)
│   └── modele_fraude_random_forest.pkl   # Modèle entraîné
└── requirements.txt
```
 
---
 
## Installation et lancement
 
Prérequis : **Python 3.14**. Utilisez la même version de scikit-learn que celle du `requirements.txt` (1.9.0), sinon le fichier `.pkl` risque de ne pas se charger.
 
```bash
git clone <url-du-depot>
cd <nom-du-depot>
 
python3 -m venv venv
source venv/bin/activate          # Windows : venv\Scripts\activate
pip install -r requirements.txt
```
 
Si le modèle `ML/modele_fraude_random_forest.pkl` n'est pas présent, exécutez le notebook `ML/ml.ipynb` jusqu'au bout pour le générer.
 
Lancez l'API **depuis la racine du projet** :
 
```bash
uvicorn api.main:app --reload
```
 
Puis ouvrez :
- **http://127.0.0.1:8000** : l'interface web
- **http://127.0.0.1:8000/docs** : la documentation interactive de l'API (Swagger)
 
---
 
## Utiliser l'API
 
`POST /predict`
 
**Requête** (une transaction réelle du jeu de test, frauduleuse) :
 
```json
{
  "amount": 1275236.30,
  "day": 13,
  "hour": 23,
  "type_CASH_OUT": 1,
  "type_DEBIT": 0,
  "type_PAYMENT": 0,
  "type_TRANSFER": 0,
  "isMerchantDest": 0
}
```
 
**Réponse** :
 
```json
{
  "probabilite_fraude": 0.85,
  "est_fraude": true,
  "seuil_utilise": 0.53
}
```
 
Avec `curl` :
 
```bash
curl -X POST http://127.0.0.1:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"amount":1275236.30,"day":13,"hour":23,"type_CASH_OUT":1,"type_DEBIT":0,"type_PAYMENT":0,"type_TRANSFER":0,"isMerchantDest":0}'
```
 
Le type `CASH_IN` correspond à la catégorie de référence : toutes les variables `type_…` valent alors 0.
 
---
 
## Limites et pistes d'amélioration
 
- **Rappel de 46 %** : plus de la moitié des fraudes passent encore. Selon le coût d'une fraude manquée par rapport à une fausse alerte, on peut baisser le seuil pour détecter plus de fraudes, au prix de plus d'alertes.
- **Peu de variables** : sans les soldes, le modèle s'appuie surtout sur le montant, le type et le moment de la transaction. Des variables comportementales (fréquence par compte, montant habituel du client, transactions TRANSFER puis CASH_OUT enchaînées) amélioreraient sans doute la détection.
- **Données synthétiques** : PaySim reproduit des schémas réels, mais un modèle en production devrait être réentraîné et validé sur de vraies données.
- **Hyperparamètres** : le Random Forest utilise les réglages par défaut. Une recherche d'hyperparamètres (par exemple `RandomizedSearchCV`) est une suite naturelle.
 
---
 
## Auteur
 
**Seydina Mouhamed Ndao**, data scientist et data analyst à Dakar
[LinkedIn](https://www.linkedin.com/in/seydina-mouhamed-ndao-421940297) · [GitHub](https://github.com/SeydinaMNdao-001)
