# FLEETRA — Étude de cas | Fleet management SaaS

**Ingénieur logiciel et responsable du développement chez Proxym**

Plateforme professionnelle de gestion de flotte GPS, de leasing et de supervision opérationnelle, développée en équipe et exploitée quotidiennement par plusieurs partenaires.

## 1. Enjeu métier

J'ai travaillé sur la conception d'une plateforme permettant aux entreprises de centraliser le suivi de leurs véhicules, la gestion de leurs équipes et leurs opérations de leasing, tout en conservant des environnements indépendants. L'objectif est de relier les données terrain aux décisions opérationnelles et financières, en réduisant les interventions répétitives.

## 2. Mon rôle

J'assure la responsabilité du développement, de la conception architecturale et de la coordination technique de FLEETRA. Mon périmètre couvre la gestion des partenaires de bout en bout, les interfaces web associées, les services backend destinés au mobile et aux particuliers, les intégrations métier, les migrations et le suivi de production.

J'ai participé à la conception du service externe de recouvrement et réalisé son intégration à FLEETRA. Son code Django est développé par une autre équipe. Mon périmètre mobile concerne le backend, et non l'intégralité de l'application Flutter.

## 3. Architecture multi-tenant et automatisation

J'ai conçu une architecture SaaS avec isolation des données par partenaire et administration centralisée. Chaque organisation dispose de son propre environnement, de son identité visuelle et de ses accès.

- Provisionnement automatisé des bases de données et des services dédiés de collecte GPS, avec Docker.
- Gestion des domaines et sous-domaines associés aux partenaires.
- Mise à disposition d'un environnement en **une à deux minutes** dans les conditions habituelles observées.
- Automatisation des migrations multi-bases avec reprise au dernier partenaire traité après relance du script.

La cohérence des versions de schéma à mesure que le nombre de partenaires augmente constitue un enjeu de maintenance que j'anticipe. Certaines erreurs de déploiement des conteneurs nécessitent encore une intervention manuelle. Le provisionnement actuellement exploité repose sur un VPS ; les autres modes d'hébergement restent des perspectives d'évolution.

## 4. Traitement des données GPS et supervision temps réel

J'ai mis en place une chaîne de traitement séparant les données brutes des positions exploitables. Les données reçues sont conservées, puis soumises à des contrôles de cohérence géographique avant leur restitution. Cette approche limite les effets des sauts de position sur la supervision tout en préservant les données sources.

La collecte périodique et la diffusion via WebSocket permettent d'actualiser les interfaces de suivi. Les équipements transmettent régulièrement leurs positions ; le volume journalier exact et la capacité maximale n'ont pas été mesurés ici.

J'ai également développé un moteur d'alertes distinct de la collecte, organisé en modules métier :

- Disponibilité et alimentation des équipements GPS.
- Surveillance géographique (geofencing) et des véhicules stationnés.
- Contrôle des plages de circulation et de la vitesse.
- Gestion du cycle de vie des alertes, prévention des doublons, résolution automatique ou manuelle selon le cas et rappels périodiques pour les équipements indisponibles.

Les notifications alimentent les espaces partenaires et les opérations du centre de supervision.

## 5. Leasing et automatisation des décisions métier

J'ai intégré les données du service de recouvrement à un moteur de règles permettant de gérer des contrats principaux et des sous-contrats, leurs échéances et leurs conditions opérationnelles indépendantes.

Le moteur orchestre les décisions d'immobilisation liées aux impayés, en tenant compte des conditions de sécurité du véhicule et de la fiabilité des données disponibles. Les opérations sont différées lorsque les conditions requises ne sont pas réunies.

J'ai également intégré des mécanismes de dérogation avant et après immobilisation, individuels ou groupés. Les partenaires conservent la décision de remise en service après régularisation ; une autorisation de pardon peut déclencher automatiquement la commande correspondante.

La traçabilité couvre les décisions, les motifs de report et les confirmations reçues des équipements. Ces mécanismes sont exploités quotidiennement en production.

## 6. Exploitation, déploiement et protection des données

Je prends en charge les scripts de déploiement, les contrôles préalables des ressources serveur et la maintenance des environnements partenaires.

- Sauvegarde de la production et vérification de sa restaurabilité avant chaque déploiement.
- Sauvegardes quotidiennes automatisées et externalisées sur un NAS distinct.
- Exécution supervisée des migrations sensibles avant le déploiement applicatif.
- Pipeline GitHub Actions et PM2 en cours de mise en place.

Les restaurations périodiques des sauvegardes quotidiennes et le monitoring continu restent des axes d'amélioration. Je ne présente pas ces mécanismes comme déjà validés.

## 7. Résultats et compétences démontrées

FLEETRA est utilisé en conditions opérationnelles réelles par plusieurs organisations. Le provisionnement rapide, la supervision continue des flottes et l'automatisation des règles métier illustrent les résultats concrets de mon travail.

| Domaine | Technologies et pratiques |
|---|---|
| Backend | NestJS, TypeScript, Prisma, API REST |
| Frontend | Next.js, React |
| Données | PostgreSQL, Redis, traitement de données GPS |
| Temps réel | Socket.IO, WebSocket |
| Identité | Keycloak, OIDC, RBAC |
| Infrastructure | Linux, Docker, PM2, scripts de déploiement |
| Coordination | Conception, intégration, migration, maintenance et suivi de production |

## Première génération de FLEETRA

- [Portail partenaires](https://github.com/Blondy99-Ing/PartenaireTrackingWeb)
- [Backoffice interne](https://github.com/Blondy99-Ing/ProxymTrackingWeb)
- [Synchronisation GPS](https://github.com/Blondy99-Ing/WebhookTempsReelTracking)

Cette étude de cas présente mes contributions à un produit professionnel développé en équipe. Elle ne divulgue ni code propriétaire, ni données clients, ni paramètres de sécurité ou détails sensibles de déploiement.

[Retour au portfolio](../README.md) · [Profil GitHub](https://github.com/Blondy99-Ing)
