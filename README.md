# Application ECL IFRS 9 avec Calculateur RWA

Cette application web développée avec Streamlit permet de :
- Calculer les Expected Credit Losses (ECL) selon la norme IFRS 9
- Calculer les Risk Weighted Assets (RWA) selon deux méthodes :
  - Méthode Standard
  - Méthode Avancée (IRB)

## Installation

1. Cloner le repository :
```bash
git clone https://github.com/GITMHAROUECH/ecl_web_app.git
cd ecl_web_app
```

2. Créer un environnement virtuel et installer les dépendances :
```bash
python -m venv .venv
source .venv/bin/activate  # Sur Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

3. Lancer l'application :
```bash
streamlit run ecl_web_app/app.py
```

## Structure du Projet

```
ecl_web_app/
├── app.py                 # Application principale
├── modules/              # Modules de l'application
│   ├── ecl_module.py     # Calcul ECL
│   ├── rwa_module.py     # Interface RWA
│   └── ...
├── rwa_calculator.py     # Calculateur RWA (Standard et Avancé)
├── data/                # Données d'entrée
└── results/             # Résultats générés
```

## Fonctionnalités

1. **Calcul ECL**
   - Staging des expositions
   - Calcul des provisions IFRS 9

2. **Calcul RWA**
   - Méthode Standard avec pondérations fixes
   - Méthode Avancée (IRB) selon Bâle III
   - Prise en compte des garanties et notations

## Documentation

- [Guide d'utilisation](guide_utilisation_rwa.txt)
- [Explications du calcul RWA](explication_calcul_rwa.txt)
- [Guide de déploiement](DEPLOYMENT_GUIDE.md)
