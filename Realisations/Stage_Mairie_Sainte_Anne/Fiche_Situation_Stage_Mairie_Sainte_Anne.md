# FICHE DE SITUATION PROFESSIONNELLE (ÉPREUVE E4)

> Fiche établie à partir de mon journal de stage et de mon rapport de stage, tous deux publiés sur le portfolio (page du stage). Le rapport de stage sert de preuve consultable pour l'ensemble des interventions décrites ci-dessous.

## 1. IDENTIFICATION GÉNÉRALE
- **Titre de la réalisation :** Stage de 1re année - Direction des Systèmes d'Information (DSI)
- **Cadre de réalisation :** [x] Stage 1
- **Période de réalisation :** du 25 mai au 26 juin 2026 (5 semaines)
- **Modalité :** [x] Individuel
- **Localisation / Organisation cliente :** Mairie de Sainte-Anne (Guadeloupe), service informatique (DSI) - tuteur : M. Molia

## 2. CONTEXTE ET OBJECTIFS
- **Contexte :** stage au sein de la DSI d'une collectivité territoriale. Le parc repose sur des clients légers connectés à des bureaux distants, administrés via l'hyperviseur Proxmox, qui héberge un pare-feu pfSense et le contrôleur de domaine Windows. Pendant le stage, les services étaient temporairement relocalisés pour cause de travaux.
- **Besoin / missions :** assurer le fonctionnement du parc et des services pour les agents (déploiement de postes, support de proximité, maintien de l'inventaire) et participer aux interventions réseau et système, ces dernières surtout en observation aux côtés du tuteur.
- **Objectifs :** monter en autonomie sur la virtualisation et le support utilisateur, et découvrir l'administration réseau et système d'une collectivité.

## 3. DÉMARCHE ET ENVIRONNEMENT TECHNIQUE
- **Environnement technologique :** Proxmox 9, pfSense, Windows Server, Windows 11, Ubuntu 24.04 LTS, Linux Mint, HP ThinPro 8, GLPI, GParted, Rufus, NoMachine, Minicom, Apache, MariaDB, PHP.
- **Démarche / missions principales :**
  - **Mise à disposition de postes virtualisés (Proxmox)** *(pratiqué)* : installation de machines virtuelles (VM) Windows 11, contournement de l'étape de connexion obligatoire (OOBE, Out-Of-Box Experience) via la commande `OOBE\BYPASSNRO`, installation des pilotes `virtio-win-guest-tools`, création des comptes, puis configuration d'un dual-boot Windows 11 / Linux Mint. Procédure standardisée qui m'a ensuite servi à former deux autres stagiaires.
  - **Support de proximité et maintenance corrective** *(pratiqué)* : préparation et installation de clients légers, résolution d'incidents (plantage de navigateur, décalage de curseur, Narrateur, profil utilisateur mal routé entre partitions), remplacement d'écrans, réinstallations propres de Windows 11 via clé USB préparée avec Rufus.
  - **Gestion du patrimoine (GLPI)** *(pratiqué)* : mise à jour de l'inventaire du parc, relevé des numéros de série et statut des équipements hors service.
  - **Mise à disposition de services** *(pratiqué, encadré)* : installation d'une pile LAMP (Linux, Apache, MariaDB, PHP) et mise en place d'un partage réseau sécurisé (SMB, Server Message Block) sur le contrôleur de domaine, avec gestion des groupes et des permissions NTFS (le système de fichiers de Windows).
  - **Administration réseau et système** *(observé)* : configuration de VLAN (réseau local virtuel), diagnostic de commutateurs en ligne de commande (Minicom), brassage, VPN, gestion du domaine et des profils. Interventions menées par le tuteur, que j'ai suivies et assistées.
- **Imprévus :** obstacles techniques surmontés par ajustements successifs (disque non détecté puis corrigé par l'ajout d'un disque virtuel, pilote manquant lors d'un clonage, conflit d'affichage au démarrage GRUB résolu en changeant le contrôleur graphique de la VM).

## 4. RÔLE ET CONTRIBUTION PERSONNELLE
- **Responsabilité :** autonomie progressive sur le déploiement de postes, le support et l'inventaire. Rôle d'appui et d'observation sur le réseau et l'administration système.
- **Actions menées :** déploiement de VM et de postes, résolution d'incidents, mise à jour de GLPI, installation d'un serveur LAMP et d'un partage réseau, et transmission des procédures aux nouveaux stagiaires.

## 5. LIVRABLES ET PREUVES ASSOCIÉES
- **Rapport de stage (PDF)** - publié sur le portfolio (page du stage, encart Documents). Preuve principale et consultable.
- **Journal de stage (jour par jour)** - publié sur le portfolio.
- **Présentation professionnelle (4 fiches de situation)** - publiée sur le portfolio (onglet « Professionnelle » de la page du stage).
- (Détail dans `Preuves/Preuves_global.md`)

## 6. COMPÉTENCES SLAM MOBILISÉES
*(Appuyées par le rapport de stage. Validation finale à confirmer avec le professeur.)*
- [ ] **B1.1 - Gérer le patrimoine informatique :** inventaire GLPI, gestion des comptes et des droits, partage réseau et permissions NTFS.
- [ ] **B1.2 - Répondre aux incidents et aux demandes :** support de proximité, diagnostic et maintenance corrective. Fondamentaux réseaux (VLAN, DNS) et virtualisation (Proxmox, dual-boot), en partie en observation.
- [ ] **B1.5 - Mettre à disposition un service :** déploiement de postes virtualisés, serveur LAMP, partage réseau sécurisé.

## 7. BILAN RÉFLEXIF
- **Points forts :** autonomie acquise sur la virtualisation et le support, méthode de diagnostic face aux incidents, capacité à transmettre une procédure.
- **Axes d'amélioration :** approfondir l'administration réseau et système (encore surtout observée) et formaliser davantage les tests et la recette.
- **Acquis :** première expérience professionnelle en DSI, à la croisée du système, du réseau et du support.
