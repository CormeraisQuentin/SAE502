# Planning des Releases - KerSecure / KerLogis

## 1. Objectif

Ce document présente le découpage du projet KerSecure en cinq releases, de R0 à R4, sur une période de 10 séances.

Chaque release correspond à un objectif concret et à des livrables permettant de suivre progressivement l'avancement du projet.

Le planning prend en compte :
- Les priorités métier de KerLogis.
- Les risques identifiés avec EBIOS Risk Manager.
- Les contraintes budgétaires et opérationnelles.
- Les exigences du client grand compte et de l'assureur.
- La réalisation progressive de la maquette.
- La production continue de la documentation et du plan d'action.

## 2. Vue d'ensemble des Releases

| Release | Séances | Objectif principal | Résultat attendu |
|---|---|---|---|
| R0 | S1–S2 | Cadrage du projet | Besoins, parcours utilisateurs et backlog validés |
| R1 | S3–S4 | Analyse des risques et architecture | Risques évalués et architecture cible justifiée |
| R2 | S5–S6 | Socle technique et sauvegarde des fichiers | Maquette Proxmox, segmentation et restauration du serveur de fichiers |
| R3 | S7–S8 | Résilience, supervision et automatisation | Démonstration de la restauration Odoo, alertes et déploiements automatisés |
| R4 | S9–S10 | Recette et restitution | Maquette validée, plan d'action chiffré et documentation finale |

---

## 3. Détail des Releases

### R0 - Cadrage et compréhension du besoin

Séances : S1 à S2

Objectif : comprendre le fonctionnement de KerLogis, identifier les besoins métier et définir le périmètre du projet.

Travaux prévus :
- Recueillir les besoins et contraintes du Product Owner.
- Identifier les parties prenantes.
- Formaliser les trois parcours utilisateurs : préparateur, administrateur en situation d'incident et administrateur en situation de déploiement.
- Construire le Story Mapping.
- Construire et prioriser le Product Backlog.
- Récupérer les preuves de sécurité, le questionnaire client et le courrier de l'assureur.
- Demander le schéma réseau et l'inventaire du parc informatique.

Livrables :
- Analyse de la demande.
- Questions et réponses du PO.
- Parcours utilisateurs.
- Story Mapping.
- Product Backlog.
- Exigences et contraintes.
- Premiers éléments de l'analyse de l'existant.

---

### R1 - Analyse des risques et conception de l'architecture cible

Séances : S3 à S4

Objectif : identifier les risques majeurs de KerLogis et concevoir une architecture cible répondant aux besoins métier et aux exigences de sécurité.

Travaux prévus :
- Analyser les preuves de sécurité existantes.
- Étudier le questionnaire de sécurité de Distri Ouest et le courrier de l'assureur.
- Exploiter le schéma réseau et l'inventaire disponibles.
- Réaliser les ateliers 1 à 4 d'EBIOS Risk Manager.
- Identifier et hiérarchiser les scénarios de risques.
- Réaliser l'atelier 5 d'EBIOS afin de définir les mesures de traitement.
- Concevoir l'architecture cible à partir des risques identifiés.
- Étudier la continuité des scanners en cas de coupure Internet.
- Prendre en compte la liaison Brest–Lorient et l'intégration future de Rennes.
- Commencer la comparaison des scénarios budgétaires de 20 000 €, 40 000 € et 60 000 €.

Livrables :
- Analyse EBIOS RM et synthèse des risques.
- Plan initial de traitement des risques.
- Schéma d'architecture cible.
- Premières propositions de segmentation et de sécurisation des liaisons.
- Première estimation budgétaire.
- Premières réponses documentées aux exigences du client et de l'assureur.

---

### R2 - Réalisation du socle technique et sauvegarde du serveur de fichiers

Séances : S5 à S6

Objectif : mettre en place les premières briques techniques de la maquette et démontrer la sauvegarde et la restauration d'un serveur de fichiers.

Travaux prévus :
- Installer et configurer Proxmox.
- Déployer le serveur de fichiers pilote avec des données fictives.
- Mettre en place la segmentation réseau.
- Configurer le pare-feu et les règles de filtrage.
- Mettre en place une liaison inter-sites chiffrée dans la maquette.
- Automatiser les sauvegardes vers un stockage isolé.
- Tester la restauration de fichiers après une suppression simulée.
- Vérifier l'intégrité des données restaurées.
- Documenter les procédures d'administration.
- Affiner le premier scénario budgétaire en fonction des choix techniques.

Livrables :
- Maquette Proxmox opérationnelle.
- Serveur de fichiers pilote.
- Schéma de segmentation réseau.
- Configuration du pare-feu.
- Démonstration de sauvegarde et de restauration.
- Rapport de test avec durée de restauration mesurée.
- Documentation technique du socle.
- Première version affinée du plan d'action.

---

### R3 - Résilience d'Odoo, supervision et automatisation

Séances : S7 à S8

Objectif : démontrer la protection du service le plus critique, améliorer la détection des incidents et automatiser les opérations de déploiement.

Travaux prévus :
- Déployer une instance Odoo avec des données fictives.
- Mettre en place la sauvegarde de la base de données et de l'application.
- Tester la restauration d'Odoo.
- Installer et configurer l'outil de supervision.
- Superviser Proxmox, les services pilotes et la liaison inter-sites.
- Configurer les alertes et mesurer le délai de détection.
- Centraliser les journaux des systèmes critiques.
- Mettre en place des scripts et playbooks d'automatisation.
- Construire un pipeline de déploiement.
- Tester les snapshots et les procédures de retour arrière.
- Réaliser l'étude comparative d'une éventuelle migration vers le cloud public.
- Affiner les scénarios budgétaires et les réponses aux exigences de sécurité.

Livrables :
- Instance Odoo de démonstration.
- Rapport de sauvegarde et de restauration Odoo.
- Plateforme de supervision et démonstration des alertes.
- Configuration de centralisation et de rétention des journaux.
- Scripts et pipeline d'automatisation.
- Procédure de retour arrière.
- Étude comparative du cloud.
- Deuxième version du plan d'action chiffré.

---

### R4 - Recette globale, conformité et restitution finale

Séances : S9 à S10

Objectif : vérifier le fonctionnement global de la maquette et remettre à KerLogis les livrables techniques, organisationnels et budgétaires.

Travaux prévus :
- Réaliser les tests de bout en bout.
- Vérifier les objectifs de reprise et de perte de données.
- Tester les scénarios de panne et de restauration.
- Vérifier la segmentation et les règles de filtrage.
- Vérifier les alertes et l'automatisation.
- Finaliser le dossier de preuves de sécurité.
- Finaliser le questionnaire de sécurité du client grand compte.
- Consolider les recommandations destinées à l'assureur.
- Finaliser les trois scénarios budgétaires.
- Produire le plan d'action priorisé et chiffré.
- Définir les responsabilités post-projet entre l'administrateur KerLogis, le prestataire actuel et les éventuels prestataires complémentaires.
- Finaliser les procédures d'exploitation et la documentation.
- Préparer la démonstration et la présentation finale.

**Livrables :**
- Rapport de recette globale.
- Dossier de preuves de sécurité.
- Questionnaire client complété et documenté.
- Dossier de recommandations pour l'assureur.
- Plan d'action priorisé et chiffré.
- Comparaison des scénarios à 20 000 €, 40 000 € et 60 000 €.
- Matrice des responsabilités post-projet (RACI).
- Documentation technique et manuel d'exploitation.
- Rapport final et présentation.

---

## 4. Travaux sur l'ensemble des Releases

Certains travaux ne doivent pas être concentrés sur la dernière release. Ils sont réalisés progressivement.

| Travail transversal | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Documentation technique | Début | Mise à jour | Mise à jour | Finalisation |
| Analyse des exigences client et assureur | Analyse | Premières preuves | Compléments | Finalisation |
| Plan d'action chiffré | Première estimation | Affinage | Consolidation | Validation finale |
| Scénarios budgétaires | Comparaison initiale | Ajustement | Affinage | Finalisation |
| Recommandations de sécurité | Identification | Premières mesures | Compléments | Synthèse |
| Responsabilités post-projet | Identification des acteurs | Répartition initiale | Ajustement | Matrice RACI finale |
| Gestion des risques | EBIOS RM | Suivi des mesures | Réévaluation | Synthèse finale |

La documentation est produite au fur et à mesure des réalisations afin d'éviter une accumulation de travail en R4.

Le plan d'action et les budgets sont également construits progressivement, à partir des risques identifiés et des choix techniques effectués.

---

## 5. Dépendances entre les Releases

L'ordre des releases respecte les dépendances techniques et méthodologiques du projet.

1. R0 vers R1 : les besoins métier, les contraintes et les documents disponibles servent de base à l'analyse EBIOS.
2. R1 vers R2 : les risques et les mesures de traitement orientent les choix d'architecture et la réalisation du socle technique.
3. R2 vers R3 : le socle Proxmox, le réseau segmenté et les mécanismes de sauvegarde constituent la base des démonstrations complémentaires.
4. R3 vers R4 : les services, outils et procédures réalisés sont soumis à une recette globale avant la restitution.

L'architecture cible peut être ajustée au cours des releases si les tests ou les analyses révèlent de nouveaux risques ou des limites techniques.

---

## 6. Jalons et validations avec le Product Owner

| Jalon | Moment | Validation attendue |
|---|---|---|
| Démo R0 | Fin S2 | Validation du cadrage, des parcours et du backlog |
| Démo R1 | Fin S4 | Validation de l'analyse des risques et de l'architecture cible |
| Démo R2 | Fin S6 | Démonstration Proxmox, segmentation et restauration des fichiers |
| Démo R3 | Fin S8 | Démonstration Odoo, supervision et automatisation |
| Démo R4 | Fin S10 | Validation des livrables, de la recette et du plan d'action |

Les documents destinés au PO doivent lui être transmis au moins 48 heures avant la démonstration de R0, conformément à sa demande. Cette règle sera également appliquée aux autres démonstrations lorsque cela est possible.

---

## 7. Contraintes de planification

Le planning doit respecter les contraintes suivantes :

- Aucune intervention planifiée en semaine pendant les heures d'activité.
- Les interventions techniques sont prévues le dimanche entre 20 h et 4 h, hors haute saison.
- Les opérations de la maquette doivent rester isolées de la production.
- Toutes les démonstrations utilisent des données fictives.
- Les travaux doivent rester compatibles avec les ressources limitées de l'administrateur KerLogis.
- Les objectifs de reprise et de sauvegarde sont mesurés sur la maquette et ne constituent pas une garantie de service en production.

Période de haute saison : novembre à janvier. Les interventions susceptibles d'affecter les services de production ne doivent pas être programmées pendant cette période.

---

## 8. Périmètre final du projet

À la fin de R4, KerSecure doit avoir produit :

- Une analyse des risques EBIOS RM.
- Une architecture cible justifiée.
- Une maquette technique fonctionnelle sur Proxmox.
- Une démonstration de sauvegarde et de restauration.
- Une démonstration de segmentation et de filtrage réseau.
- Une supervision avec alertes.
- Une automatisation des déploiements.
- Des preuves et éléments de réponse pour le client et l'assureur.
- Un plan d'action chiffré et priorisé.
- Une documentation exploitable par l'administrateur KerLogis.

La migration de l'infrastructure de production, le remplacement du matériel, le déploiement généralisé des mesures hors maquette et la maintenance à long terme restent hors périmètre.
