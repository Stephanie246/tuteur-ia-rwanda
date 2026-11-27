# Tuteur IA – Rwanda

Tuteur IA pour élèves du secondaire rwandais, basé sur un modèle de langage et ancré dans le contenu des manuels scolaires (RAG). Projet réalisé pour le défi « L'IA dans le système éducatif rwandais » (Digital Umuganda / Deep Learning IndabaX Cameroun).

- **Démo en ligne :** https://huggingface.co/spaces/Stephanie246/tuteur-ia-rwanda
- **Statut :** 🚧 en cours de développement (dernière mise à jour : 27/11/2026)

## Objectif

Montrer qu'un tuteur artificiel peut aider efficacement des élèves rwandais, en répondant uniquement à partir du programme scolaire, en citant la page source, en donnant des indices avant les réponses, et en fonctionnant en anglais et en kinyarwanda.

## Cas d'usage choisi

- **Matière et niveau :** [à confirmer, ex. sciences, seconde]
- **Corpus :** [nombre] chapitres numérisés, avec tableaux et équations
- **Utilisateurs visés :** élèves, enseignants, administrateurs

## Fonctionnalités prévues

- [ ] Extraction et structuration des chapitres (métadonnées : matière, thème, page)
- [ ] RAG : réponse uniquement à partir du contenu, citation de la page, refus explicite si l'information est absente
- [ ] Consigne pédagogique : indices avant réponses, explication des erreurs, adaptation à l'âge
- [ ] Support anglais / kinyarwanda, y compris contenu anglais expliqué en kinyarwanda
- [ ] Application web responsive avec sélecteur de langue
- [ ] Modèle cloud et modèle ouvert exécuté localement
- [ ] Évaluation (30 questions, grille, comparaison de 3 modèles) et tests adverses (25 invites)
- [ ] Application mobile avec rôles (admin, enseignant, élève) et mode hors ligne

## Architecture

*Schéma à ajouter dans `docs/architecture.png`.*

Chaîne prévue : documents numérisés → extraction → découpage et métadonnées → index vectoriel → récupération des passages → modèle de langage → réponse avec citation de la page.

## Structure du dépôt

```
tuteur-ia-rwanda/
├── app.py              # interface web (Gradio)
├── data/               # chapitres et données extraites
├── src/                # extraction, RAG, consignes pédagogiques
├── evaluation/         # questions, grille, résultats
├── docs/               # plan de travail, registre des risques, schéma, note de recommandation
├── tests/
├── requirements.txt
└── README.md
```

## Installation

*À compléter une fois le code en place. Objectif : lancer le projet en moins de 30 minutes.*

```bash
git clone https://github.com/Stephanie246/tuteur-ia-rwanda.git
cd tuteur-ia-rwanda
pip install -r requirements.txt
python app.py
```

## Documentation

- Plan de travail sur 10 jours : `docs/plan_de_travail.md`
- Registre des risques (confidentialité, biais, dépendance, triche) : `docs/registre_des_risques.md`
- Estimation des coûts et de la latence : `docs/couts_latence.md`

## Limites connues

*Section tenue à jour honnêtement au fil du projet.*

## Auteure

Sorel Stephanie Tchemmoe – Master Informatique (Data Science)
