# Première lecture du projet - KerLogis

Projet : Analyse de risques et maquette d'infrastructure
Entreprise : KerLogis
Équipe : KerSecure
Version : 0.2 - Analyse complétée après échange avec le PO  
Date : 29 Novembre 2026
Statut : Document de travail

## 1. Présentation générale du client
KerLogis est une entreprise spécialisée dans la logistique et le transport régional, notamment pour la grande distribution et le commerce en ligne.

Elle possède actuellement deux sites :
- Brest (site principal)
- Lorient (site secondaire)

Un troisième site doit ouvrir à Rennes dans six mois.

L'entreprise comporte 65 collaborateurs et l'activité est plus importante entre novembre et janvier. Une croissance d'activité de 20 à 30 % est prévue sur les deux prochaines années.

L'infrastructure informatique actuelle fonctionne sur un serveur physique qui est ancien, ce serveur héberge des services critiques.

## 2. Problématiques identifiées

A partir du cahier des charges, plusieurs problèmes majeurs ont été trouvés :

- Aucune supervision de l'infrastructure
- Aucune centralisation de logs
- Matériel et systèmes anciens
- Difficultés pour maintenir l'infrastructure
- Infrastructure peu évolutive pour un nouveau site
- Pas de restauration de sauvegarde prévue
- Risque d'interruption de services essentiels à l'entreprise
- Aucune visibilité sur les incidents et l'origine

## 3. Premiers pas DevCloud

Nous allons étudier : 
- La mise en place d'une supervision
- Centralisation et exploitation des logs
- L'automatisation des déploiement et configuration des infrastructures avec outils IaaC
- Intégration d'une chaine CI/CD
- Les possibilités d'hébergement sur un Cloud public

A préciser avec le PO

## 4. Echanges avec le PO

À la suite de nos questions, Mr Menguy, représentant de KerLogis, a apporté plusieurs précisions sur les besoins et les contraintes de l'entreprise.

### 4.1 Budget

Aucun budget définitif n'est encore fixé. Cependant, les premiers échanges indiquent une budget proche de 40 000€ d'investissement, hors temps de travail de l'équipe interne.

KerLogis souhaite comparer trois scénarios :
- 20 000€ : proposition minimale
- 40 000€ : proposition cible
- 60 000€ : proposition renforcée

Le budget sera décidé en fonction des propositions présentées.

KerLogis privilégie un investissement progressif, avec des résultats visibles à chaque étape.

### 4.2 Priorités métier

1. Assurer la disponibilité de l'ERP Odoo et des scanners
2. Éviter la perte de données en cas de panne
3. Pouvoir rassurer le client grand compte et l'assureur sur le niveau de sécurité de l'infrastructure

### 4.3 Continuité d'activité

Une indisponibilité de quelques heures empêche les préparateurs d'utiliser les scanners. Les départs de camions commencent à prendre du retard dès la deuxième heure.

Une interruption d'une journée peut entraîner :
- Des retards de livraison
- Des pénalités sur les contrats
- Une perte de confiance des clients

Le fonctionnement manuel sur papier est possible pendant une demi-journée au maximum.

Les services indispensables, particulièrement entre novembre et janvier, sont :
- L'ERP Odoo
- Les scanners et le Wi-Fi de l'entrepôt
- Les échanges de fichiers avec les transporteurs

Le portail client est important, mais peut tolérer une courte indisponibilité.

### 4.4 Evolution de l'entreprise

L'ouverture du site de Rennes est prévue dans environ six mois.

Cette évolution doit être prise en compte dès la conception de l'infrastructure afin d'éviter de refaire le réseau sur le site de Rennes.

Une augmentation de l'activité de 20 à 30 % est estimée sur les deux prochaines années. L'augmentation des employées concernera principalement le site de Rennes.

Le financement de ce futur site n'est pas prévu dans le budget actuel.

### 4.5 Hébergement et Cloud

KerLogis n'est pas opposée à un hébergement externe ou à l'utilisation d'un Cloud public, sous certaines conditions :
- Les choix doivent être justifiés et maîtrisés
- Les coûts doivent rester raisonnables
- L'entreprise ne souhaite pas dépendre d'un seul prestataire
- Les scanners doivent continuer à fonctionner en cas de coupure internet
- La liaison Internet de Lorient, moins fiable que celle de Brest, doit être prise en compte
- La localisation et la confidentialité des données doivent être protégées, notamment pour les données clients et la géolocalisation des chauffeurs

L'utilisation du Cloud devra donc être étudiée en tenant compte de la disponibilité, des coûts, de la sécurité et de la dépendance aux fournisseurs.

### 4.6 Attentes et contraintes opérationnelles

À la fin du semestre, KerLogis attend :
- Une analyse claire des risques
- Un plan d'action priorisé et chiffré
- Une démonstration concrète des premières améliorations
- Des éléments permettant de répondre au questionnaire de sécurité du client grand compte

Plusieurs contraintes doivent être respectées :
- Aucune coupure en semaine pendant les heures d'activité
- Les interventions doivent être privilégiées la nuit ou le week-end
- Un seul administrateur système est disponible et celui-ci est déjà très occupé
- Le budget reste limité
- Le calendrier du client grand compte peut évoluer

## 5. Périmètre provisoire du projet

Les axes de travail envisagés sont :

| Domaine | Périmètre étudié |
|---|---|
| Supervision | Surveillance des serveurs, équipements et services critiques |
| Journalisation | Centralisation des logs et suivi des incidents |
| Automatisation | Déploiement et configuration automatisés avec Terraform et/ou Ansible |
| CI/CD | Automatisation des tests et déploiements |
| Cloud | Étude comparative des solutions d'hébergement public et de leurs coûts |
| Évolutivité | Préparation de l'infrastructure à l'ouverture du site de Rennes |

Les solutions techniques et le périmètre précis doivent rester à définir avec le Product Owner.

## 6. Contraintes et points de vigilance

Les principaux points de vigilance du projet sont :

- Maintenir la disponibilité de l'ERP et des scanners
- Prévoir un fonctionnement adapté aux coupures Internet
- Garantir la fiabilité des sauvegardes et tester les restaurations
- Limiter la complexité d'administration pour l'unique administrateur système
- Respecter les contraintes de confidentialité et de localisation des données
- Éviter une dépendance excessive à un fournisseur Cloud
- Anticiper la croissance de l'entreprise et l'ouverture de Rennes
- Respecter les horaires d'intervention autorisés
