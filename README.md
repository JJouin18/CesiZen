# CESIZen

Conception d'une plateforme publique d'information et de gestion du stress, commandée (de manière simulée) par le ministère de la Santé.

Projet individuel du Bachelor Concepteur Développeur d'Applications (CESI Orléans), bloc 1 « Concevoir les solutions logicielles ».
Auteur : Johan JOUIN, décembre 2026.

## Périmètre

- **Analyse générale** des six modules : Comptes, Informations, Diagnostics, Respiration, Activités de détente, Tracker d'émotions.
- **Spécifications détaillées** des modules Comptes, Informations et Tracker d'émotions.
- **Modélisation** : MCD et MLD (Merise), cas d'utilisation, séquence et classes (UML), architecture MVC.
- **Protection des données** : RGPD (données sensibles, art. 9), hébergement HDS en UE, chiffrement.

## Stack retenue

| Couche | Technologie |
| --- | --- |
| Front-end web | Angular (TypeScript) |
| Application mobile | Ionic + Capacitor |
| API | ASP.NET Core (C#), Entity Framework Core |
| Base de données | PostgreSQL |

Le choix est justifié par un comparatif de trois architectures dans le dossier (partie 3.4).

## Organisation du dépôt

```
docs/
  livrables/        dossier de conception (PDF et Word)
  01-besoin/        synthèse, parties prenantes, personas, bête à cornes, pieuvre
  02-analyse/       priorisation, planning, gestion des incidents
  03-fonctionnel/   vue d'ensemble, cas d'utilisation, parcours, arborescence
  04-donnees/       MCD, MLD
  05-architecture/  architecture technique, diagramme de séquence, diagramme de classes
  maquettes/        wireframes mobile et web, charte graphique
modelisation/
  uml/              sources PlantUML des diagrammes UML
  merise/           sources Graphviz du MCD et du MLD
backend/            API ASP.NET Core (bloc 2)
frontend/           client Angular et Ionic (bloc 2)
database/           scripts SQL PostgreSQL (bloc 2)
```

## Régénérer les diagrammes

```bash
# UML (PlantUML)
java -jar plantuml.jar modelisation/uml/*.puml

# Merise (Graphviz)
neato -n2 -Tpng modelisation/merise/mcd.dot -o mcd.png
neato -n2 -Tpng modelisation/merise/mld.dot -o mld.png
```

## Suite

- Bloc 2 : prototype des modules Comptes, Informations et Tracker, cahier de tests.
- Bloc 3 : déploiement, maintenance et plan de sécurisation.
