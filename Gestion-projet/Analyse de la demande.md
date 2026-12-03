# Analyse de la demande - KerLogis

Projet : Analyse de risques, architecture cible et maquette d'infrastructure
Entreprise : KerLogis (Sites de Brest, Lorient et futur site de Rennes)
Équipe : Equipe KerSecure
Version : 1.0 - Cadrage consolidé après échanges avec le PO et analyse des exigences externes
Date : 3 décembre 2026
Statut : Document validé pour R0

## 1. Présentation générale du client

KerLogis est une entreprise bretonne spécialisée dans la logistique et le transport régional, notamment pour la grande distribution (dont le client grand compte Distri Ouest SA) et le commerce en ligne.

- Implantation : Deux sites actifs à Brest (site principal et hébergement central) et Lorient (site secondaire), avec l'ouverture prévue d'un troisième site à Rennes dans six mois.
- Effectifs et saisonnalité : 65 collaborateurs, avec un pic d'activité critique en **haute saison (novembre à janvier)**. Une croissance de 20 à 30 % est anticipée sur les deux prochaines années, principalement portée par l'ouverture de Rennes.
- Existant technique : L'infrastructure repose actuellement sur un serveur physique ancien hébergeant l'ensemble des services critiques (ERP Odoo, serveur de fichiers, échanges transporteurs). L'exploitation quotidienne est assurée par un administrateur système unique, appuyé ponctuellement par un prestataire externe.

## 2. Problématiques identifiées

L'étude initiale du cahier des charges et des échanges avec KerLogis met en évidence plusieurs vulnérabilités majeures :

- Disponibilité et matériel vieillissant : Serveur physique unique et systèmes anciens exposant l'entreprise à un risque d'arrêt total (SPOF).
- Absence de visibilité : Aucune supervision proactive ni centralisation des logs, rendant la détection et le diagnostic d'incidents lents.
- Sauvegardes non éprouvées : Absence de copie isolée du réseau de production et aucun test de restauration documenté (vulnérabilité critique face aux rançongiciels).
- Fragilité réseau et inter-sites : Liaison Internet de Lorient moins fiable que celle de Brest ; forte dépendance des scanners Wi-Fi et d'Odoo à la connectivité.
- Manque d'évolutivité et de maintenabilité : Architecture difficile à maintenir par un administrateur seul et non préparée à l'intégration du site de Rennes.
- Écarts de conformité : Absence de double authentification (MFA), présence de comptes administrateur partagés et manque de preuves formalisées pour l'assureur et les clients.

## 3. Priorités métier et exigences opérationnelles (SLA)

A la suite des échanges avec les représentants de KerLogis, les priorités et engagements cibles suivants ont été arrêtés :

### 3.1. Hiérarchie des priorités métier

1. Assurer la disponibilité des services critiques : Maintenir l'ERP Odoo, les scanners et le Wi-Fi de l'entrepôt, les échanges de fichiers avec les transporteurs et l'application de tournées.
2. Garantir l'intégrité et la récupération des données : Éviter toute perte de données majeure grâce à des sauvegardes automatisées, isolées et testées.
3. Assurer la continuité en mode dégradé : Permettre aux préparateurs de poursuivre l'activité en cas de coupure Internet ou de défaillance de la liaison Brest–Lorient.
4. Répondre aux exigences de sécurité externes : Produire les preuves de maîtrise des risques et de conformité demandées par l'assureur cyber-risques et le client grand compte Distri Ouest SA.
5. Préparer l'ouverture de Rennes : Concevoir une architecture réseau et serveur standardisée, reproductible sans refonte de l'existant.

### 3.2. Objectifs de reprise (RTO) et de perte de données maximale (RPO)

| Service / Périmètre | RTO Haute saison (nov. – janv.) | GTR Hors haute saison | RPO (Perte max) | Mode dégradé / Contrainte |
| :--- | :--- | :--- | :--- | :--- |
| **ERP Odoo** | < 2 heures | < 4 heures** (1/2 journée) | < 1 heure | Retard camions dès la 2e heure ; bascule papier limitée à 1/2 journée max hors saison. |
| **Scanners Wi-Fi, Transporteurs & Tournées** | < 2 heures | < 4 heures (1/2 journée) | Temps réel / flux | Poursuite des opérations possibles en local lors d'une coupure Internet ; reprise sans doublon. |
| **Serveur de fichiers bureautiques** | < 2 heures | < 4 heures | < 24 heures | Récupération des fichiers de la veille suffisante ; au moins une copie isolée/immuable. |
| **Portail clients** | Tolérance modérée | Tolérance modérée | < 24 heures | Important pour la relation client mais non bloquant pour la préparation physique immédiate. |

---

## 4. Exigences réglementaires et contractuelles externes

L'analyse intègre désormais les conditions précises issues des deux documents transmis par KerLogis :

### 4.1. Mutuelle Océane Assurances (Contrat Cyber-risques n° CR-2021-04817)

- Échéance critique : Production d'une attestation de mise en conformité avant le 1er mars 2027 (audit documentaire possible du 1er au 15 mars 2027).
- Enjeu financier : Le respect des 6 mesures exigées maintient la prime à 6 800 € HT/an (plafond 500 000 €). En cas de non-conformité : majoration de prime jusqu'à +35 %, franchise portée de 5 000 € à 25 000 €, et limitation ou exclusion de la garantie rançongiciel.
- Mesures exigées et recommandées :
  - Exigées : MFA (accès distants, messagerie, comptes admin), sauvegardes automatiques avec copie isolée (hors ligne ou non modifiable), test de restauration documenté (< 12 mois), correctifs critiques sous 30 jours et arrêt des OS/logiciels exposés hors support, protection antivirus/EDR, suppression des comptes admin partagés.
  - Recommandées : Segmentation réseau (incluant Wi-Fi invités), conservation des journaux critiques pendant 12 mois, plan de réponse à incident avec déclaration à l'assureur sous 48 heures, sensibilisation annuelle au phishing.

### 4.2. Distri Ouest SA (Questionnaire sécurité fournisseur – Directive NIS2)

- Échéance critique : Remise du questionnaire complété avant le 30 avril 2027 (audit sur site possible à partir de mai 2027 avec préavis de 15 jours).
- Enjeu commercial : Atteindre au moins 80 % des exigences obligatoires pour conserver le statut de fournisseur référencé (ou plan d'action daté sous 6 mois entre 50 % et 80 %).
- Exigences techniques et organisationnelles clés :
  - Chiffrement des liaisons inter-sites (Brest–Lorient) et des accès distants.
  - Conservation des journaux des systèmes critiques pendant 12 mois minimum.
  - Hébergement des données dans l'Union européenne et tenue d'un registre des traitements (RGPD).
  - Révocation des accès sous 48 heures lors du départ d'un collaborateur.
  - Notification de tout incident de sécurité sous 24 heures à Distri Ouest SA et engagement de reprise sous 4 heures ouvrées.

---

## 5. Contraintes budgétaires, opérationnelles et organisationnelles

- Enveloppe budgétaire de référence :
  - 40 000 € en investissement (CAPEX), hors temps de travail interne et hors financement spécifique de l'équipement physique du futur site de Rennes.
  - 8 000 € par an en fonctionnement (OPEX).
  - Approche retenue : Chiffrage construit au fil de l'eau, justifié par le risque couvert et l'apport métier, avec possibilité de présenter des variantes budgétaires si pertinent.
- Fenêtre de maintenance stricte :
  - Aucune interruption planifiée en semaine pendant les heures d'activité, ni durant toute la haute saison (novembre à janvier).
  - Interventions planifiées autorisées uniquement le dimanche soir entre 20h00 et 04h00 le lundi, hors haute saison.
- Capacité d'exploitation et après-projet :
  - L'administrateur système de KerLogis étant seul, les solutions proposées doivent être simples, standards et accompagnées de procédures d'exploitation claires.
  - La mission de KerSecure n'inclut pas la maintenance à long terme : une matrice des responsabilités précisera la répartition des tâches après la mission entre l'administrateur interne, le prestataire informatique actuel et d'éventuels intervenants spécialisés.

---

## 6. Périmètre validé : Maquette technique vs Recommandations

Afin de garantir des résultats concrets et mesurables en fin de semestre tout en maîtrisant les risques, le périmètre est réparti en deux parties complémentaires :

### 6.1. Périmètre démontré réellement dans la maquette

| Domaine | Réalisations et validations attendues sur la maquette |
| :--- | :--- |
| **Virtualisation** | Déploiement de l'hyperviseur Proxmox, gestion de machines virtuelles et de snapshots (retour arrière < 15 min). |
| **Services migrés** | Migration du serveur de fichiers en priorité (MVP), suivie de la démonstration d'Odoo sur jeux de données fictifs. |
| **Sauvegarde & Restauration** | Sauvegarde automatisée incluant une copie isolée/immuable et tests de restauration chronométrés (RPO $\le$ 24h fichiers ; RPO < 1h / RTO < 2h Odoo). |
| **Réseau & Sécurité** | Segmentation en VLANs (administration, serveurs, scanners/Wi-Fi, Wi-Fi invités), pare-feu filtrant et chiffrement de la liaison inter-sites Brest–Lorient. |
| **Supervision & Logs** | Supervision en temps réel avec déclenchement d'alerte en moins de 5 minutes et centralisation des journaux (architecture prévue pour 12 mois). |
| **Automatisation (DevCloud)** | Automatisation d'un déploiement/configuration (scripts / Ansible / pipeline CI/CD) intégrant le respect de la fenêtre dimanche 20h–04h. |

### 6.2. Périmètre traité sous forme d'études, de plans d'action et de recommandations chiffrées

- Renouvellement matériel : Remplacement du serveur physique vieillissant et renouvellement des scanners Wi-Fi (intégration d'un mode hors-ligne).
- Gestion des identités et des accès : Déploiement d'un annuaire centralisé (AD), suppression des comptes partagés et mise en œuvre de la MFA en production.
- Protection des systèmes : Déploiement d'une solution antivirus / EDR sur les postes et serveurs, mise à niveau des systèmes hors support et politique d'application des correctifs critiques sous 30 jours.
- Hébergement externe / Cloud public : Étude comparative objective (coûts, latence pour les scanners, dépendance Internet, localisation UE) justifiant le maintien sur site ou un scénario hybride.
- Gouvernance et conformité : Désignation d'un référent sécurité / RGPD, rédaction de la politique de sécurité et des procédures d'incident, et complétude des dossiers Mutuelle Océane Assurances (échéance 1er mars 2027) et Distri Ouest SA (échéance 30 avril 2027).

