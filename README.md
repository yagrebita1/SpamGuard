# SpamGuard

Détection de SMS frauduleux : modèle scikit-learn + API FastAPI + application Android (TP Sup'Ptic, Licence 3).

## 1. Entraîner le modèle

```
python -m venv .venv
.venv\Scripts\activate        # Linux / macOS : source .venv/bin/activate
pip install -r requirements.txt
python ml/train.py
```

## 2. Lancer l'API

```
cd api
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Documentation : http://localhost:8000/docs

## 3. Lancer l'application

Ouvrir `android/` dans Android Studio, puis Run.

- Émulateur : l'adresse `10.0.2.2` est déjà configurée.
- Téléphone réel : mettre l'IP du PC sur le Wi-Fi dans `RetrofitClient.java` (`BASE_URL`) et dans `res/xml/network_security_config.xml`. Le PC et le téléphone doivent être sur le même réseau.

## Résultats obtenus (jeu de test, 1 115 SMS)

| Modèle | Exactitude | Précision spam | Rappel spam | F1 spam |
|---|---|---|---|---|
| Naive Bayes (retenu) | 0,987 | 0,993 | 0,913 | 0,951 |
| Régression logistique | 0,983 | 0,939 | 0,933 | 0,936 |

## Captures

| Analyse (arnaque) | Analyse (fiable) | Historique | Modèle |
|---|---|---|---|
| ![](captures/spam.png) | ![](captures/fiable.png) | ![](captures/historique.png) | ![](captures/modele.png) |

## Données

Almeida, T. & Hidalgo, J. (2011). SMS Spam Collection [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C5CC84 - licence CC BY 4.0

## Auteurs

- Prénom NOM (étudiant A) : modèle, API, écrans d'analyse et d'historique
- Prénom NOM (étudiant B) : à compléter avec ce que ton binôme a réellement fait