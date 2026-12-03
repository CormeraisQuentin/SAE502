# Cartographie des parties prenantes — KerSecure / KerLogis

**Projet :** Analyse de risques, architecture cible et maquette d'infrastructure  
**Client :** KerLogis (Sites de Brest, Lorient et futur site de Rennes)  
**Prestataire :** Équipe KerSecure  

---

## 1. Parties prenantes internes (KerLogis)

| Acteur | Périmètre / Profil | Rôle et attentes vis-à-vis du projet |
| --- | --- | --- |
| **Direction générale** *(Mme Le Goff)* | Sites de Brest, Lorient et futur site de Rennes (65 collaborateurs) | Piloter la stratégie, maîtriser les coûts dans l'enveloppe cible (**40 000 € CAPEX / 8 000 € OPEX par an**), garantir la continuité d'activité et répondre aux exigences réglementaires et contractuelles. |
| **Administrateur informatique** | **Administrateur système unique** (fortement sollicité) | Administrer, maintenir et sécuriser l'infrastructure au quotidien. Attend des solutions **simples, automatisées et documentées** exploitables en autonomie, ainsi qu'une répartition claire des tâches avec le prestataire actuel. |
| **Préparateurs de commandes** | Entrepôts de Brest, Lorient (et futur site de Rennes) | Disposer d'un accès fiable et rapide à **Odoo** et aux **scanners Wi-Fi**, particulièrement en haute saison (novembre–janvier), et pouvoir poursuivre l'activité en mode dégradé en cas de coupure Internet. |
| **Chauffeurs / Livreurs** | Flotte régionale | Accéder sans interruption à l'**application de tournées** et assurer la traçabilité des livraisons (données de géolocalisation à protéger). |
| **Equipe exploitation / logistique** | Coordination des flux | Garantir le respect des délais d'expédition, la continuité des échanges de fichiers avec les transporteurs (RTO <= 2h en haute saison / $\le$ 4h hors saison) et l'ouverture sereine du site de Rennes. |

---

## 2. Parties prenantes externes

| Acteur | Interlocuteur / Référence | Rôle, contraintes et échéances |
| --- | --- | --- |
| **Client grand compte : Distri Ouest SA** | *Mme Garnier* (RSSI / Sécurité fournisseurs) — Directive **NIS2** | Exige la remise du questionnaire sécurité avant le **30 avril 2027** (>= 80 % des exigences obligatoires pour maintenir le référencement), un audit sur site possible dès **mai 2027**, une reprise des services sous **4h ouvrées** et une notification d'incident sous **24h**. |
| **Assureur cyber-risques : Mutuelle Océane Assurances** | *M. Le Roux* (Chargé de clientèle entreprises — Contrat n° CR-2021-04817) | Subordonne le renouvellement du contrat (1er avril 2027) à une attestation avant le **1er mars 2027** (6 mesures exigées dont MFA, sauvegarde isolée et test de restauration) et une déclaration d'incident sous **48h**, sous peine de +35 % de prime et d'exclusion de la garantie rançongiciel. |
| **Prestataire informatique actuel** | Infogérance / support externe | Intervient en appui sur l'infrastructure existante. Ses accès distants doivent être inventoriés, nominatifs et tracés ; son périmètre d'action post-projet doit être défini dans la matrice des responsabilités. |
| **Transporteurs partenaires** | Flux d'expédition | Reçoivent les fichiers d'expédition générés par KerLogis ; toute interruption prolongée bloque les enlèvements et génère des pénalités. |
| **Opérateurs télécoms et fournisseurs matériels** | Liens WAN et parc informatique | Fournissent la connectivité Internet (notamment la liaison critique **Brest–Lorient**), les serveurs physiques et les terminaux scanners. |

---

## 3. Acteurs du projet (Gouvernance R0 – R4)

| Acteur | Rôle dans le projet | Responsabilités clés |
| --- | --- | --- |
| **KerLogis (MOA)** | Maîtrise d'ouvrage (Client) | Exprime les besoins métier, fournit les données d'entrée (schéma réseau partiel, inventaire du parc, contraintes opérationnelles) et arbitre les orientations budgétaires. |
| **Product Owner (PO)** *(M. Menguy)* | Représentant du client | Priorise le Product Backlog, valide les critères d'acceptation et réceptionne les livrables à chaque fin de release (R0 à R4). |
| **KerSecure (MOE)** | Maîtrise d'œuvre (Prestataire conseil) | Réalise l'analyse des risques (**EBIOS RM**), conçoit l'architecture cible, développe et teste la **maquette technique** (sur données fictives) et formule les recommandations chiffrées. *Périmètre exclu : exploitation et maintenance à long terme.* |
