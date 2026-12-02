# Story Mapping - KerSecure / KerLogis

## 1. Objectif du projet

Analyser les risques de l'infrastructure informatique de KerLogis et concevoir une solution d'infrastructure modernisée, fiable, exploitable et sécurisée. Cette solution sera validée via une maquette fonctionnelle afin de garantir la continuité d'activité en haute saison, sécuriser les échanges inter-sites et préparer l'ouverture du site de Rennes.

Notre équipe intervient en tant que prestataire pour étudier l'existant, mener l'analyse de risques (EBIOS RM), concevoir l'architecture cible, démontrer sa faisabilité technique sur un environnement de test (données fictives) et fournir un plan d'action chiffré. Le périmètre exclut la maintenance et l'exploitation à long terme : les livrables sont conçus pour être maintenus en autonomie par l'administrateur unique de KerLogis et son prestataire actuel.

### 1.1. Priorités métier et contraintes communiquées par le Product Owner

* **Continuité d'activité (SLA critiques) :**
   Haute saison (novembre à janvier) : RTO <= 2 heures sur les services critiques (Odoo, scanners/Wi-Fi, échanges transporteurs, application de tournées).
   Hors haute saison : RTO <= 4 heures (une demi-journée maximum en mode dégradé papier).
   Perte de données maximale (RPO) : < 1 heure pour Odoo , <= 24 heures (sauvegarde de la veille) pour le serveur de fichiers bureautiques.
* **Résilience opérationnelle :** Poursuite de l'activité des préparateurs (scanners/Odoo) en cas de coupure Internet et fiabilisation de la liaison inter-sites Brest–Lorient.
* **Fenêtre de maintenance :** Aucune interruption planifiée en semaine ou en haute saison, interventions uniquement le dimanche soir entre 20h00 et 04h00 (hors haute saison).
* **Conformité et réassurance :** Production d'éléments de preuve de sécurité et de maîtrise des risques pour le client grand compte et l'assureur.
* **Evolutivité :** Préparation de l'intégration du futur site de Rennes.
* **Contraintes budgétaires et humaines :** Enveloppe cible de 40 000 € en investissement (CAPEX) et 8 000 €/an en fonctionnement (OPEX), avec une architecture simple et documentée pour un administrateur système seul.

### 1.2. Périmètre de la maquette vs Recommandations

* **Démontré réellement dans la maquette :** Virtualisation (Proxmox) avec migration du serveur de fichiers puis d'Odoo, sauvegarde automatisée et test de restauration, segmentation réseau et pare-feu, supervision avec alertes, automatisation des déploiements (CI/CD / scripts).
* **Traité sous forme d'étude et de recommandations chiffrées :** Renouvellement du serveur physique et des scanners, migration vers le cloud public, mise en place d'un annuaire centralisé (AD) et de la double authentification (MFA), matrice de responsabilités post-projet.

---

## 2. Parcours utilisateurs et activités principales

Le Story Mapping est structuré autour des trois parcours utilisateurs de KerLogis, complétés par les exigences de gouvernance et de conformité de la direction. Les activités sont ordonnées chronologiquement de gauche à droite.

### 2.1. Parcours 1 - Administrateur informatique : détecter, diagnostiquer et rétablir un incident

**Objectif :** Être alerté rapidement d'une panne, identifier sa cause et restaurer les services dans le respect des RTO/RPO exigés, en autonomie.

| Activité | User Stories |
| :--- | :--- |
| **Surveiller l'infrastructure** | **P0** – En tant qu'administrateur, je veux visualiser en temps réel l'état des services critiques (Odoo, fichiers, liaison Lorient, réseau) afin d'anticiper ou repérer immédiatement une indisponibilité. |
| **Détecter un incident** | **P0** – En tant qu'administrateur, je veux recevoir une alerte automatique en moins de 5 minutes lorsqu'un service critique ou la liaison Brest–Lorient tombe afin de respecter le RTO de 2h. |
| **Diagnostiquer la panne** | **P0** – En tant qu'administrateur, je veux accéder à des journaux centralisés et filtrés par segment réseau afin d'identifier rapidement l'origine d'un dysfonctionnement ou d'un blocage pare-feu. |
| **Restaurer les fichiers** | **P0** – En tant qu'administrateur, je veux restaurer le serveur de fichiers à partir de la sauvegarde automatisée de la veille (RPO < 24h) en moins de 2 heures afin de rétablir l'accès aux documents bureautiques. |
| **Restaurer Odoo** | **P0** – En tant qu'administrateur, je veux restaurer la base de données et le service Odoo avec moins d'une heure de perte de données (RPO < 1h) en moins de 2 heures (RTO < 2h) afin de reprendre l'activité logistique. |
| **Vérifier et tracer** | **P1** – En tant qu'administrateur, je veux exécuter une procédure de contrôle post-restauration et consigner l'incident dans un registre afin de garantir l'intégrité des données et capitaliser sur la panne. |

### 2.2. Parcours 2 – Préparateur de commandes (Brest, Lorient, futur site Rennes) : préparer et expédier

**Objectif :** Assurer la préparation des commandes sans interruption grâce à la disponibilité d'Odoo et des scanners, y compris en mode dégradé.

| Activité | User Stories |
| :--- | :--- |
| **Accéder à Odoo (local & Lorient)** | **P0** – En tant que préparateur (à Brest ou Lorient), je veux accéder de manière fluide et sécurisée à Odoo via une liaison inter-sites fiable afin de consulter mes bons de préparation sans latence. |
| **Scanner les produits** | **P0** – En tant que préparateur, je veux utiliser mon scanner Wi-Fi sur un réseau dédié et isolé afin d'enregistrer les articles en temps réel sans interférence ni coupure. |
| **Continuer hors ligne (coupure WAN)** | **P0** – En tant que préparateur, je veux pouvoir continuer à scanner et préparer les commandes en local en cas de coupure Internet afin de ne pas bloquer l'entrepôt pendant la haute saison. |
| **Synchroniser après coupure** | **P0** – En tant que préparateur, je veux que les opérations enregistrées pendant une coupure soient resynchronisées (ou basculées via procédure papier/secours) sans perte ni doublon dès le retour du réseau. |
| **Transmettre aux transporteurs** | **P1** – En tant que préparateur, je veux que les flux vers les transporteurs et l'application de tournées soient rétablis prioritairement après un incident afin d'éviter tout retard d'expédition. |

### 2.3. Parcours 3 – Administrateur informatique : faire évoluer et maintenir l'infrastructure

**Objectif :** Déployer des mises à jour, préparer l'arrivée du site de Rennes et piloter la sécurité sans risquer d'interrompre la production.

| Activité | User Stories |
| :--- | :--- |
| **Tester avant mise en prod** | **P0** – En tant qu'administrateur, je veux cloner une machine virtuelle sur Proxmox afin de valider une mise à jour ou une règle de pare-feu en environnement isolé avant de toucher à la production. |
| **Déployer sans interruption** | **P0** – En tant qu'administrateur, je veux déployer automatiquement les configurations via des scripts/pipelines simples exclusivement sur la fenêtre autorisée (dimanche 20h–04h, hors haute saison) afin d'éviter toute erreur humaine et tout arrêt en journée. |
| **Revenir en arrière (Rollback)** | **P0** – En tant qu'administrateur, je veux pouvoir restaurer un snapshot Proxmox en moins de 15 minutes en cas d'échec d'une mise à jour afin de garantir la reprise avant l'ouverture de l'entrepôt à 4h. |
| **Intégrer le site de Rennes** | **P0** – En tant qu'administrateur, je veux disposer d'une architecture réseau segmentée et d'un modèle de déploiement standardisé afin d'intégrer facilement le futur site de Rennes dans le budget cible (40k€ CAPEX / 8k€ OPEX). |
| **Exploiter en autonomie** | **P0** – En tant qu'administrateur seul, je veux disposer de procédures d'exploitation pas-à-pas et d'une répartition claire des rôles (admin interne vs prestataire actuel) afin de maintenir l'infrastructure sans dépendance critique. |
| **Rassurer clients et assureur** | **P0** – En tant que direction de KerLogis, je veux disposer d'une analyse de risques EBIOS RM formalisée et d'un plan d'amélioration chiffré afin de prouver notre niveau de sécurité au client grand compte et à l'assureur. |

---

## 3. Découpage incrémental par Releases (Lissage R0 à R4)

Pour éviter tout effet tunnel en fin de projet, l'analyse de risques (EBIOS RM) précède et oriente la conception de l'architecture cible. Le chiffrage budgétaire (CAPEX/OPEX) et la documentation d'exploitation sont construits au fil de l'eau dès la R1.

### R0 – Cadrage et alignement métier
* **Objectif :** Valider les parcours utilisateurs, les SLA (RTO/RPO), le périmètre maquette/recommandations et récupérer l'inventaire/schéma réseau existant.
* **Livrables :** Story Mapping v2, Product Backlog priorisé avec critères d'acceptation chiffrés, planning lissé R1–R4.

### R1 – Analyse de risques (EBIOS RM) & Socle d'infrastructure (MVP)
* **Objectif :** Identifier les scénarios de risques majeurs pour dimensionner l'architecture cible, monter le socle Proxmox segmenté et démontrer la sauvegarde/restauration sur un premier service.
* **Contenu technique & méthodologique :**
  * Réalisation des ateliers EBIOS RM (socle, sources de risques, scénarios stratégiques et opérationnels) $\rightarrow$ **définition de l'architecture cible validée par les risques**.
  * Déploiement de l'hyperviseur Proxmox et segmentation réseau (VLANs serveurs, scanners/Wi-Fi, administration, inter-sites Brest–Lorient) avec pare-feu.
  * **Migration du serveur de fichiers** (données fictives) + automatisation de la sauvegarde quotidienne et test de restauration validant le **RPO < 24h**.
  * *Fil de l'eau :* Amorçage du tableau budgétaire (coûts socle virtualisation et réseau) et rédaction des premières fiches d'exploitation admin.

### R2 – Haute disponibilité des services critiques (Odoo) & Supervision
* **Objectif :** Sécuriser le service le plus critique (Odoo), garantir la continuité des scanners/liaison Lorient et mettre en place la détection d'incidents.
* **Contenu technique & méthodologique :**
  * Ateliers EBIOS RM (traitement du risque et mesures de sécurité) $\rightarrow$ **dossier de preuves pour l'assureur et le client grand compte**.
  * **Migration d'Odoo** sur la maquette (données fictives) avec sauvegarde incrémentale/horaire et test de restauration validant le **RPO < 1h et RTO < 2h**.
  * Simulation de coupure réseau (liaison Lorient / accès Internet scanners) et validation des mécanismes de résilience / mode dégradé.
  * Déploiement de la supervision et des alertes (détection < 5 min sur Odoo, fichiers, réseau).
  * *Fil de l'eau :* Mise à jour du chiffrage CAPEX/OPEX (sauvegarde, supervision, liens WAN) et documentation des procédures de reprise après incident.

### R3 – Automatisation des déploiements, Études d'extension & Pré-bilan budgétaire
* **Objectif :** Automatiser l'administration pour soulager l'administrateur unique, intégrer l'architecture du futur site de Rennes et finaliser les études hors-maquette.
* **Contenu technique & méthodologique :**
  * Mise en place des scripts/pipelines d'automatisation (déploiement reproductible, snapshots pré-maintenance, respect de la fenêtre dimanche 20h–04h).
  * Intégration logique du **site de Rennes** dans l'architecture cible et les règles de pare-feu.
  * Réalisation des études et recommandations : renouvellement matériel/scanners, étude comparative Cloud public, opportunité AD/MFA.
  * *Fil de l'eau :* Finalisation du budget complet (respect des **40 000 € CAPEX / 8 000 € OPEX**) et rédaction de la matrice RACI (Admin KerLogis vs Prestataire actuel).

### R4 – Recette globale, Mesure des limites et Soutenance finale
* **Objectif :** Valider l'ensemble des scénarios de bout en bout (pannes, restaurations, déploiements), documenter les risques résiduels et livrer le dossier complet à KerLogis.
* **Contenu technique & méthodologique :**
  * Campagne de tests de bout en bout avec mesures chronométrées des RTO/RPO réels de la maquette.
  * Formalisation des risques résiduels et des limites de la maquette (ce qui diffère de la production).
  * Livraison du dossier d'architecture, du manuel d'exploitation pour l'administrateur seul et du plan d'action priorisé sur 12–24 mois.
