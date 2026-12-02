# EduPlan — SaaS de planification académique

**Nature :** projet logiciel personnel en développement.  
**Technologies :** Python, Django REST Framework, PostgreSQL, Redis, Celery, OR-Tools CP-SAT, Next.js/React, TypeScript.

## Problème métier
Préparer un emploi du temps oblige à coordonner les enseignants, leurs disponibilités, les groupes, les salles, les périodes et les volumes horaires. Les tableurs et les ajustements manuels rendent difficiles la détection des conflits et la traçabilité des validations.

## Approche technique
- **Multi-tenant** : base PostgreSQL et compte SQL dédiés par établissement, contrôle de l'hôte, audience des jetons et adhésion active.
- **Backend Django** : référentiels, administration centrale des établissements, circuits de propositions, approbation et publication.
- **Solveur OR-Tools CP-SAT** : modèles de contraintes sur les créneaux, groupes, salles, capacités, disponibilités, alternance A/B et déplacements inter-campus ; vérification indépendante des propositions.
- **Traitements asynchrones** : lancement des calculs via Celery et Redis.
- **Frontend Next.js** : parcours de configuration, planification et suivi. Une partie des écrans reste simulée.

## Éléments vérifiables
Le dépôt privé comporte des branches distinctes pour le backend, le frontend et l'intégration Keycloak. Les tests backend couvrent notamment des scénarios de contraintes, de provisionnement et de séparation des établissements. Le nombre de tests annoncé dans sa documentation n'est pas présenté ici comme une exécution indépendante.

## État et limites
**Prototype en développement**, non présenté comme une plateforme commerciale entièrement déployée. Certaines interfaces ne sont pas encore reliées, les courriels ne sont pas branchés et le coffre de secrets de développement doit être remplacé avant une mise en production. Les branches ne forment pas encore une version intégrée unique.

**Accès au code :** dépôt privé ; toute consultation nécessite une autorisation. Une description publique est fournie ici sans divulgation du code ou des données.
