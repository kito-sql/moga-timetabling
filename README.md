# MOGA : emplois du temps universitaires

*A multi-objective genetic algorithm (NSGA-II), written from scratch in Python, for university timetabling. Documentation is in French.*

Ce projet génère des emplois du temps universitaires avec l'algorithme génétique **NSGA-II** (Deb et al., 2002), codé **à partir de zéro**, sans DEAP ni pymoo.

![Front de Pareto](docs/front_pareto.png)

## Sommaire

- [Démarrage rapide](#démarrage-rapide)
- [Choisir une version](#choisir-une-version)
- [Résultats](#résultats)
- [Fonctionnement](#fonctionnement)
- [Tests](#tests)
- [Structure du dépôt](#structure-du-dépôt)
- [Documentation](#documentation)

## Démarrage rapide

Il faut Python 3.8 ou plus récent.

**Interface web**

```bash
cd web-version
pip install -r requirements.txt
python app.py
```

Ouvrez ensuite <http://localhost:5000>.

**Terminal**

```bash
cd terminal-version
pip install -r requirements.txt
python terminal.py
```

## Choisir une version

| Dossier | Interface | Moteur | Dépendances |
|---|---|---|---|
| [`web-version`](web-version/README.md) | Navigateur, avec suivi en temps réel | Complet | `flask`, `numpy`, `pandas`, `matplotlib` |
| [`terminal-version`](terminal-version/README.md) | Console, avec grilles ASCII | Complet | `numpy`, `pandas`, `matplotlib` |
| `simple-web-version` | Navigateur, version légère | NSGA-II simplifié | `flask` |
| `simple-terminal-version` | Console, version légère | NSGA-II simplifié | Aucune |

Pour essayer la version la plus simple sans rien installer :

```bash
cd simple-terminal-version
python terminal.py --defaults
```

## Résultats

Problème de référence : 3 groupes (80 étudiants), 5 enseignants, 5 salles et 23 séances par semaine.

| Critère | Moyenne initiale | Solution obtenue | Évolution |
|---|:---:|:---:|:---:|
| Conflits d'horaires ($f_1$) | 29,69 | **0** | -100 % |
| Confort des étudiants ($f_2$) | 4,43 | **3,48** | -21,4 % |
| Inadéquation des salles ($f_3$) | 13,48 | **3,75** | -72,2 % |

Lors de cette exécution, un emploi du temps sans conflit a été atteint à la génération 60.

![Évolution des objectifs](docs/evolution_objectifs.png)

## Fonctionnement

L'algorithme affecte chaque cours à un **créneau** et à une **salle**, en minimisant trois objectifs :

$$\min_{X} \; [f_1(X), \; f_2(X), \; f_3(X)]$$

| Objectif | Ce qu'il mesure |
|---|---|
| $f_1$ : conflits | Salles, enseignants ou groupes occupés deux fois, et indisponibilités des enseignants |
| $f_2$ : confort | Heures creuses et répartition des cours sur la semaine |
| $f_3$ : salles | Places perdues, et forte pénalité (× 5) si la salle est trop petite |

**Choix techniques**

- **Dominance contrainte :** une solution sans conflit domine toujours une solution avec conflits.
- **Mutation dirigée :** une séance en conflit a 50 % de chances de muter, contre 5 % pour les autres.
- **Horaires variables :** 4 créneaux de 1 h 30 les lundi, mardi, jeudi et vendredi ; 3 créneaux les mercredi et samedi.

## Tests

```bash
cd simple-terminal-version
python test_terminal.py
```

## Structure du dépôt

```text
.
├── web-version/              # Interface web complète (Flask)
├── terminal-version/         # Interface console complète
├── simple-web-version/       # Interface web légère
├── simple-terminal-version/  # Interface console légère
└── docs/                     # Rapport PDF et graphiques
```

## Documentation

- [Rapport complet (PDF)](docs/rapport_moga_nsga2.pdf) : explications, mathématiques et résultats
- [Guide de la version web](web-version/README.md)
- [Guide de la version terminal](terminal-version/README.md)

---

Projet universitaire d'optimisation combinatoire.
