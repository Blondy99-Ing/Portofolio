# FLEETRA — Étude de cas | Fleet management SaaS

**Patrick Blondy BIKA SAM — Ingénieur logiciel, responsable du développement chez Proxym**

> Plateforme professionnelle de gestion de flotte GPS, de leasing et de supervision opérationnelle. Produit développé en équipe ; code propriétaire.

## 1. Enjeu métier

Permettre à plusieurs entreprises de superviser leurs véhicules, leurs utilisateurs et leurs opérations depuis une plateforme commune, tout en séparant leurs données et leurs droits d'accès. Relier le suivi GPS aux processus de leasing et de recouvrement afin de réduire les interventions manuelles.

## 2. Mon rôle

- Architecture, conception, coordination technique et développement des composants de la plateforme.
- Développement de bout en bout de la gestion des partenaires : interfaces, API, configuration des espaces, provisionnement et autorisations.
- Développement des fonctionnalités backend destinées au mobile et aux particuliers.
- Conception et implémentation de l'intégration avec le service externe de recouvrement.
- Participation au suivi opérationnel, à la migration et à la résolution des incidents.

Le service Django de recouvrement est développé par une autre équipe. Mon périmètre mobile concerne le backend, et non la totalité de l'application Flutter.

## 3. Architecture fonctionnelle

Le schéma suivant est une représentation conceptuelle simplifiée, non un plan de déploiement.

```mermaid
flowchart TD
    A[Traceurs GPS] --> B[Collecte GPS]
    B --> C[Services backend NestJS]
    D[Authentification Keycloak] --> C
    C --> E[Registre des partenaires]
    C --> F[PostgreSQL - données isolées par partenaire]
    C <--> G[Redis - traitements asynchrones]
    C <--> H[Service externe de recouvrement et paiement]
    C --> I[Diffusion temps réel]
    I --> J[Portails web et application mobile]
```

| Composant | Technologies |
|---|---|
| API métier | NestJS, TypeScript, Prisma |
| Interfaces web | Next.js, React |
| Application mobile (équipe) | Flutter |
| Persistance | PostgreSQL |
| Traitements asynchrones | Redis, Bull |
| Temps réel | Socket.IO |
| Identité et autorisations | Keycloak, OIDC, JWT, RBAC |

## 4. Défis techniques et réponses

| Défi | Approche |
|---|---|
| Séparer les organisations | Contexte tenant, bases dédiées selon le mode d'hébergement, contrôle des accès et refus d'accès en cas d'échec de résolution du tenant. |
| Accueillir de nouveaux partenaires | Provisionnement des espaces, configuration et gestion des utilisateurs et permissions. |
| Exploiter les positions GPS | Collecte, persistance et diffusion des événements vers les interfaces de supervision. |
| Relier leasing et recouvrement | Intégration API avec le service externe ; prise en compte des règles métier et des échéances. |
| Automatiser les opérations | Mécanismes de coupure moteur en cas d'impayé dans l'écosystème FLEETRA, avec vérification des conditions métier et traçabilité. |
| Intégrer les paiements | Interopérabilité avec les services externes de paiement et de recouvrement, notamment Mobile Money. |

## 5. Résultats et maturité

La plateforme est utilisée dans un contexte opérationnel réel. Les enjeux de migration, de disponibilité des équipements GPS et de maintenance évolutive font partie de l'expérience acquise.

Les chiffres commerciaux et opérationnels détaillés ne sont pas publiés ici sans validation de l'entreprise. Les fonctionnalités et modes d'hébergement documentés ne sont pas tous nécessairement déployés.

## 6. Réalisations complémentaires — première génération

- [PartenaireTrackingWeb](https://github.com/Blondy99-Ing/PartenaireTrackingWeb) : portail partenaires, leasing et règles métier.
- [ProxymTrackingWeb](https://github.com/Blondy99-Ing/ProxymTrackingWeb) : back-office de supervision.
- [WebhookTempsReelTracking](https://github.com/Blondy99-Ing/WebhookTempsReelTracking) : transmission des événements GPS, traitement incrémental et reprise sur erreur.

## 7. Compétences démontrées

Conception SaaS multi-tenant, développement full stack, modélisation de données, intégration de services, sécurité applicative, systèmes temps réel et coordination technique.

## Confidentialité et attribution

Cette étude de cas présente mon périmètre professionnel sans revendiquer le travail des autres membres de l'équipe. Elle ne publie aucun code privé, identifiant, donnée client ou détail sensible de déploiement. Les liens vers les dépôts publics restent soumis aux autorisations de l'entreprise.

[Retour au portfolio](../README.md) · [Profil GitHub](https://github.com/Blondy99-Ing)
