# FLEETRA — Ce que j'ai développé chez Proxym

Chez Proxym, j'ai travaillé sur **FLEETRA**, une plateforme de gestion de flotte et de suivi GPS. C'est un projet qui m'a permis de prendre en charge des ensembles fonctionnels complets, et pas seulement d'intervenir sur quelques écrans ou API.

## Mon périmètre de développement

J'ai développé **entièrement la gestion des partenaires, du frontend au backend**. J'ai aussi réalisé **les fonctionnalités backend destinées à l'application mobile et aux utilisateurs particuliers**.

### La gestion des partenaires — frontend et backend

Il fallait pouvoir accueillir plusieurs organisations sur une même plateforme, tout en leur donnant des espaces et des droits adaptés.

J'ai travaillé sur les fonctionnalités de création et de configuration des partenaires, la gestion de leurs espaces et la liaison entre les interfaces et les services métier.

Côté backend, ce périmètre comprend notamment :
- la gestion des partenaires et de leurs paramètres ;
- la mise en place de leurs espaces, domaines et bases de données dédiées ;
- la gestion des comptes, des utilisateurs et des autorisations ;
- les services liés au portail partenaire et à la personnalisation de son espace.

Côté frontend, j'ai développé la partie correspondante de **gestion des partenaires**. Cette expérience m'a amené à réfléchir à la cohérence des parcours entre les écrans, les API et les données.

### Le backend du mobile et des particuliers

J'ai également réalisé l'ensemble des **fonctionnalités backend prévues pour le mobile et pour les utilisateurs particuliers**.

Ce travail implique notamment de structurer les services et les accès selon le type d'utilisateur, de fournir les données nécessaires aux interfaces et de composer avec les briques métier de la plateforme : comptes, véhicules, localisation, trajets et services associés.

Je distingue bien ce périmètre du développement de l'application Flutter elle-même : **ma responsabilité indiquée ici porte sur le backend mobile**, et non sur l'ensemble de l'interface mobile.

## Les principaux sujets techniques

Le code du projet comprend des modules de gestion des partenaires, de provisionnement, de gestion des utilisateurs, de permissions, d'isolation multi-tenant et des services dédiés aux particuliers. Le backend est développé notamment avec **NestJS, TypeScript, PostgreSQL, Prisma, Redis et Keycloak**.

L'un des défis était d'organiser des fonctionnalités destinées à plusieurs types d'utilisateurs, sans confondre les données ou les droits des partenaires et des particuliers.

## Ce que j'en retiens

FLEETRA m'a permis de travailler sur des développements de bout en bout : comprendre les besoins, concevoir les services, développer les interfaces de gestion et assurer le lien entre les différentes parties de la plateforme.

C'est ce type de travail que j'aime : construire des fonctionnalités qui s'intègrent dans un produit plus large et qui répondent à des usages concrets.

## À propos du code source

FLEETRA reste un **produit professionnel développé au sein d'une équipe** et appartenant à l'entreprise. Je présente ici **mon périmètre personnel de développement**, sans m'attribuer le travail des autres membres de l'équipe.

Le dépôt est privé. Cette présentation ne contient ni code propriétaire, ni données de clients, ni informations de déploiement confidentielles.
