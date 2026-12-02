# EduPlan — Mon projet de gestion des établissements d'enseignement

J'ai commencé à travailler sur **EduPlan** après m'être intéressé à la façon dont les établissements organisent leurs cours. Préparer un emploi du temps paraît simple de l'extérieur, mais il faut composer avec les disponibilités des enseignants, les salles, les groupes, les volumes horaires et les imprévus.

Au départ, je voulais résoudre ce problème de planification. En réfléchissant aux autres tâches qui l'entourent, j'ai progressivement élargi l'idée : **construire une plateforme de gestion académique et administrative**, capable de relier les opérations plutôt que de les traiter séparément.

## Ce que je veux construire

Le point de départ est la gestion des emplois du temps. À terme, je souhaite que les établissements puissent aussi utiliser EduPlan pour :

- gérer leurs structures, départements, filières, classes et salles ;
- organiser les enseignants, leurs disponibilités et leurs affectations ;
- gérer les élèves et étudiants ainsi que leurs parcours ;
- suivre les présences des apprenants et des enseignants ;
- vérifier qu'un cours prévu a effectivement été assuré, enregistrer les heures réalisées et suivre les rattrapages ;
- préparer la rémunération des enseignants à partir des heures validées ;
- centraliser progressivement certains processus financiers et administratifs.

L'enjeu, pour moi, est de pouvoir passer d'un **cours planifié** à un **cours réellement effectué et validé**, puis d'utiliser cette information dans le suivi pédagogique et la paie, avec des contrôles et une traçabilité adaptés.

## Marie-Albert, établissement pilote prévu

J'envisage **l'Institut Universitaire Marie-Albert (IUMA)** comme premier établissement utilisateur pour tester EduPlan, confronter les parcours aux habitudes du personnel et consolider la plateforme à partir des retours du terrain.

L'établissement fait partie du [Groupe Marie-Albert](https://groupemariealbert.com/), qui présente sur son site différentes structures scolaires et l'Institut Universitaire Marie-Albert. Cette diversité renforce mon intérêt pour une solution configurable, plutôt qu'une application limitée à un seul organigramme.

Il s'agit d'une **phase pilote prévue**, et non d'un déploiement déjà terminé, d'une utilisation en production vérifiée ou d'une validation officielle de l'ensemble des modules.

## Où en est le développement ?

Aujourd'hui, le travail technique le plus avancé concerne **la planification académique** :

- configuration des établissements, de leurs ressources et de leur organisation ;
- backend Django et PostgreSQL, avec isolation des données des établissements ;
- moteur de génération des emplois du temps à partir de contraintes métier, développé avec **OR-Tools CP-SAT** ;
- propositions de planning, contrôles de conflits et circuits de validation ;
- frontend **Next.js**, avec une partie des parcours connectés et d'autres encore simulés ;
- tests backend sur l'isolation, les règles de planification et le provisionnement.

Le code est réparti sur plusieurs branches du dépôt privé ; les interfaces et les services ne constituent pas encore un produit entièrement intégré. Le README du backend décrit également des limites sur les recalculs, les notifications et le suivi d'exécution.

**La gestion complète des présences, des étudiants, de la paie et des finances représente la suite du projet ; je ne la présente pas comme déjà livrée.**

## Ce que ce projet m'apprend

EduPlan me pousse à penser au-delà des écrans. Je dois comprendre les règles des établissements, structurer les données, gérer les droits, concevoir des processus de validation et faire en sorte que plusieurs modules puissent partager des informations fiables.

Je travaille principalement avec **Python, Django REST Framework, PostgreSQL, Redis, Celery, OR-Tools, TypeScript et Next.js**.

Mon objectif est d'arriver à une plateforme suffisamment solide pour être testée au quotidien, améliorée avec les utilisateurs puis adaptée à d'autres établissements.

*Le dépôt source est privé. Cette étude de cas décrit le projet, son état d'avancement et la collaboration pilote envisagée, sans publier de données ou de code internes.*
