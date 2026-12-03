# Story Mapping – KerSecure / KerLogis

**Prestataire :** KerSecure  
**Client :** KerLogis (Sites de Brest, Lorient et futur site de Rennes)  
**Objet :** Analyse des risques (EBIOS RM), modernisation de l'infrastructure, maquette technique et plan de mise en conformité  

---

## 1. Objectif et alignement avec les priorités de KerLogis

Cette mission vise à analyser les risques informatiques de KerLogis, concevoir une architecture cible fiable et exploitable par un administrateur informatique seul, valider les briques critiques sur une maquette isolée (sur jeux de données fictifs) et livrer un plan d'action chiffré.

### 1.1. Comment nos priorités répondent aux vôtres

| Priorité exprimée par KerLogis | Réponse dans notre démarche et notre backlog | Références |
| :--- | :--- | :--- |
| **Disponibilité d'Odoo et des scanners** | Architecture cible résiliente, segmentation réseau dédiée aux scanners Wi-Fi, supervision avec alerte en moins de 5 minutes et plan de reprise d'Odoo (RTO <= 2h, RPO <= 1h). | US-02, US-05, US-07, US-08 |
| **Coupure Internet & liaison Brest–Lorient** | Étude des dépendances réseau, chiffrement et supervision de la liaison inter-sites Brest–Lorient, procédures de fonctionnement dégradé (mode local / papier) et resynchronisation. | US-03, US-05, US-08 |
| **Préparation du futur site de Rennes** | Modèle d'architecture réseau segmentée et standardisée, reproductible par automatisation pour faciliter l'intégration future de Rennes. | US-02, US-09 |
| Assureur & Client grand compte (NIS2) | Analyse EBIOS RM, preuves de sauvegarde isolée/immuable et rapports de tests chronométrés pour Mutuelle Océane Assurances (avant le 1er mars 2027) et Distri Ouest SA (avant le 30 avril 2027). | US-01, US-06, US-07, US-11 |
| **Budget (40 000 € CAPEX / 8 000 € OPEX)** | Chiffrage construit au fil de l'eau dès la R1, priorisation des investissements par le risque couvert et respect strict de l'enveloppe annuelle. | US-02, US-12 |
| **Administrateur seul & exploitation future** | Choix de solutions simples et documentées (Proxmox), automatisation des tâches répétitives dans la fenêtre autorisée (dimanche 20h–04h hors haute saison) et matrice des responsabilités (admin interne vs prestataire actuel). | US-04, US-09, US-12, US-13 |

### 1.2. Contraintes opérationnelles et réglementaires intégrées

* **Continuité d'activité (SLA) :** RTO <= 2 heures en haute saison (novembre à janvier) ; RTO <= 4 heures hors haute saison (demi-journée max en mode dégradé papier, conforme à l'engagement de 4h ouvrées envers Distri Ouest).
* **Protection des données (RPO) :** Perte maximale de 1 heure pour Odoo ; 24 heures (sauvegarde de la veille) pour le serveur de fichiers, avec au moins une copie isolée du réseau de production (hors ligne ou non modifiable).
* **Fenêtre de maintenance :** Aucune coupure planifiée en semaine ou en haute saison ; interventions uniquement le dimanche soir entre 20h00 et 04h00 (hors haute saison).
* **Conformité externe :**
  * *Mutuelle Océane Assurances :* Attestation avant le 1er mars 2027 ; déclaration d'incident sous 48 heures.
  * *Distri Ouest SA (NIS2) :* Questionnaire avant le 30 avril 2027 (objectif >= 80 % des exigences obligatoires) ; notification d'incident sous 24 heures ; conservation des journaux critiques pendant 12 mois.

### 1.3. Périmètre : Maquette vs Recommandations

* **Démontré réellement dans la maquette (données fictives) :** Virtualisation sous Proxmox, migration du serveur de fichiers (MVP) puis d'Odoo, sauvegarde automatisée avec copie isolée et test de restauration chronométré, segmentation réseau (incluant Wi-Fi invités) et pare-feu, chiffrement inter-sites, supervision avec alertes (< 5 min) et journalisation, automatisation d'un déploiement/configuration.
* **Traité sous forme d'études et recommandations chiffrées :** Renouvellement du serveur physique et des scanners, déploiement de la double authentification (MFA), annuaire centralisé (AD), solution antivirus/EDR, politique de correctifs sous 30 jours, étude Cloud public, organisation de la gouvernance (référent sécurité/RGPD) et répartition des responsabilités post-mission.

---

## 2. Parcours utilisateurs et découpage par Releases

Le Story Mapping s'organise autour des trois parcours utilisateurs de KerLogis. Chaque parcours se lit horizontalement selon l'ordre logique des activités, et verticalement selon les releases R1 à R4 (la phase R0 étant dédiée au cadrage initial).

### 2.1. Parcours 1 — Administrateur informatique : détecter, diagnostiquer et rétablir un incident

**Objectif :** Être alerté rapidement d'une panne, identifier sa cause et restaurer les services dans les délais exigés par KerLogis, en autonomie.

| Release | Surveiller et détecter une panne | Diagnostiquer l'incident | Rétablir les fichiers (MVP) | Rétablir Odoo (critique) | Vérifier, tracer et notifier |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 — Risques & Architecture** | Identifier les services critiques à surveiller (Odoo, fichiers, liaison Lorient) dans l'architecture cible (US-01, US-02). | Définir l'architecture de collecte des journaux et les segments réseau à auditer (US-02). | Définir la stratégie de sauvegarde quotidienne et de copie isolée pour les fichiers (US-02). | Définir la stratégie de sauvegarde/reprise d'Odoo (RPO <= 1h / RTO <= 2h) (US-02). | Recenser les obligations de notification d'incident (24h Distri Ouest / 48h assureur) (US-01). |
| **R2 — Socle & Fichiers (MVP)** | Vérifier la disponibilité réseau des VLANs et de l'hyperviseur Proxmox (US-04, US-05). | Activer les journaux du pare-feu pour contrôler les flux autorisés et bloqués (US-05). | P0 — Restaurer le serveur de fichiers pilote (RPO <= 24h) en moins de 2h après panne simulée (US-06). | (Préparé en R1, mis en œuvre en R3) | Rédiger la fiche de test de restauration des fichiers (durée, intégrité) (US-06). |
| **R3 — Odoo & Supervision** | P0 — Visualiser l'état des services et recevoir une alerte en < 5 min en cas de panne (US-08). | P0 — Consulter les journaux centralisés (rétention cible 12 mois) pour identifier la panne (US-08). | (Validé en R2) | P0 — Restaurer Odoo (données fictives) avec RPO <= 1h et RTO <= 2h (US-07). | Contrôler l'intégrité des données Odoo restaurées et consigner le test (US-07, US-08). |
| **R4 — Recette & Conformité** | Valider l'alerte de bout en bout lors de la recette globale (US-13). | Vérifier la traçabilité des événements de test pour le dossier d'audit (US-11). | Intégrer le rapport de restauration fichiers dans le dossier assureur (US-11). | Intégrer le rapport de restauration Odoo dans le dossier assureur/client (US-11). | P0 — Livrer la procédure écrite de gestion d'incident (rôles, contacts, délais 24h/48h) (US-11). |

---

### 2.2. Parcours 2 — Préparateur de commandes (Brest, Lorient, futur site Rennes) : préparer et expédier

**Objectif :** Poursuivre la préparation et l'expédition des commandes sans interruption évitable, y compris en cas de coupure réseau ou Internet.

| Release | Accéder à Odoo (Brest & Lorient) | Utiliser les scanners Wi-Fi | Continuer en cas de coupure Internet | Reprendre après coupure | Rétablir les flux transporteurs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 — Risques & Architecture** | Étudier la fiabilisation et le chiffrement de la liaison Brest–Lorient dans l'architecture cible (US-02). | Prévoir l'isolation du réseau scanners Wi-Fi vis-à-vis de la production et du Wi-Fi invités (US-02). | P0 — Définir le mode dégradé (< 2h haute saison / < 4h mode papier hors saison) (US-03). | P0 — Définir la procédure de resynchronisation / contrôle de ressaisie sans doublon (US-03). | Recenser les dépendances des échanges transporteurs et de l'application de tournées (US-03). |
| **R2 — Socle & Fichiers (MVP)** | Simuler la segmentation inter-sites Brest–Lorient et vérifier le filtrage des flux (US-05). | P0 — Isoler le VLAN scanners/Wi-Fi sur la maquette et bloquer les accès non autorisés (US-05). | (Procédure définie en R1) | (Procédure définie en R1) | (Priorisé en R1) |
| **R3 — Odoo & Supervision** | P0 — Accéder à Odoo (données fictives) via la maquette segmentée et superviser le lien Lorient (US-07, US-08). | Vérifier la communication entre le segment scanners et le serveur Odoo (US-07). | Simuler une coupure réseau/WAN sur la maquette et valider l'application du mode dégradé (US-07, US-08). | Vérifier la reprise des flux et l'intégrité des commandes après rétablissement réseau (US-07). | P1 — Intégrer les flux transporteurs dans l'ordre de priorité de reprise (US-07). |
| **R4 — Recette & Conformité** | Documenter les limites de la simulation inter-sites par rapport à la production (US-13). | Chiffrer le renouvellement des scanners compatibles mode hors-ligne dans le plan d'action (US-12). | Intégrer le plan de continuité documenté dans la réponse NIS2 Distri Ouest (US-11). | Formaliser la fiche réflexe de reprise pour les équipes logistiques (US-13). | Intégrer l'engagement de reprise sous 4h ouvrées dans le dossier client (US-11). |

---

### 2.3. Parcours 3 — Administrateur informatique & Direction : faire évoluer, sécuriser et piloter

**Objectif :** Faire évoluer l'infrastructure sans risque d'interruption, préparer le site de Rennes et répondre aux exigences de sécurité et de budget.

| Release | Tester et déployer une modification | Revenir en arrière (Rollback) | Préparer le site de Rennes | Répondre à l'assureur et au client | Exploiter en autonomie et piloter le budget |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1 — Risques & Architecture** | Intégrer la contrainte de fenêtre de maintenance (dimanche 20h–04h, hors haute saison) (US-02). | Prévoir les mécanismes de snapshots avant toute intervention critique (US-02). | P0 — Concevoir un modèle d'architecture reproductible pour intégrer Rennes (US-02). | P0 — Mener l'analyse EBIOS RM et identifier les écarts face aux exigences assureur/NIS2 (US-01). | Amorcer le chiffrage budgétaire (40k€ CAPEX / 8k€ OPEX) et identifier les acteurs (US-02). |
| **R2 — Socle & Fichiers (MVP)** | P0 — Déployer Proxmox et cloner une VM de test isolée pour valider les changements (US-04). | Valider la création et la restauration manuelle d'un snapshot sous Proxmox (US-04). | Appliquer des règles de nommage et de segmentation standardisées sur la maquette (US-05). | Mettre à jour le tableau de conformité avec les preuves réseau et sauvegarde fichiers (US-05, US-06). | Rédiger les premières procédures d'exploitation simple pour l'administrateur seul (US-04, US-06). |
| **R3 — Odoo & Supervision** | P1 — Automatiser le déploiement/configuration (scripts/CI-CD) sur le créneau dimanche 20h–04h (US-09). | P1 — Automatiser le snapshot pré-déploiement et valider un retour arrière en < 15 min (US-09). | Évaluer l'option Cloud public vs hébergement interne pour l'extension multi-sites (US-10). | Préparer les preuves techniques d'Odoo et de supervision pour l'audit (US-07, US-08). | Actualiser le budget avec les solutions de supervision, sauvegarde et automatisation (US-08, US-09). |
| **R4 — Recette & Conformité** | Documenter les scripts d'automatisation et leurs conditions d'exécution (US-13). | Intégrer la procédure de retour arrière dans le manuel d'exploitation (US-13). | Livrer la feuille de route d'intégration technique et budgétaire de Rennes (US-12). | P0 — Remettre le dossier complet Assureur (1er mars 2027) et Distri Ouest (30 avril 2027) (US-11). | P0 — Livrer le budget final (40k€/8k€), la matrice des responsabilités et le manuel admin *(US-12, US-13)*. |

---

## 3. Synthèse du calendrier des Releases (R0 à R4)

Le découpage respecte l'ordre logique du projet : l'analyse EBIOS RM oriente l'architecture dès R1, la maquette se construit progressivement de R2 à R3 (en commençant par le serveur de fichiers comme MVP, suivi d'Odoo), et le budget comme la conformité sont alimentés au fil de l'eau pour éviter toute surcharge en R4.

| Release | Période | Thème principal | User Stories associées | Livrables clés et critères de sortie |
| :--- | :--- | :--- | :--- | :--- |
| **R0** | S1–S2 | Cadrage et alignement | *(CAD-01 à CAD-03)* | Story Mapping, Product Backlog chiffré, récupération schéma réseau et inventaire existant. |
| **R1** | S3–S4 | Risques et architecture cible | US-01, US-02, US-03 | Analyse EBIOS RM, architecture cible justifiée (Brest–Lorient, Rennes), modes dégradés et amorçage du budget. |
| **R2** | S5–S6 | Socle technique (MVP) | US-04, US-05, US-06 | Proxmox opérationnel, segmentation VLAN/pare-feu, sauvegarde isolée et restauration testée du serveur de fichiers (RPO <= 24h, RTO <= 2h). |
| **R3** | S7–S8 | Odoo, supervision et automatisation | US-07, US-08, US-09, US-10 | Restauration Odoo sur données fictives (RPO <= 1h / RTO <= 2h), alertes (< 5 min), automatisation (fenêtre dim. 20h–04h, rollback < 15 min) et étude Cloud. |
| **R4** | S9–S10 | Recette, conformité et plan d'action | US-11, US-12, US-13 | Recette globale chronométrée, limites de la maquette, dossier Assureur (1er mars 2027) et Distri Ouest (30 avril 2027), budget final (k€/8k€), matrice des responsabilités et manuel d'exploitation. |
