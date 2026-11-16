# 📋 Tableau de bord des savoirs - Bloc 1 (épreuve E4)

> Les cases restent **à cocher avec le professeur** : la ligne « Preuve » indique seulement ce qui existe aujourd'hui, pas ce qui est validé.
> La mention **Vérifié** signifie que le document a été produit et qu'il est consultable (sur le portfolio).

Ce document assure la traçabilité de ma montée en compétences sur le **Bloc 1 : Support et mise à disposition de services informatiques** (Unité U4).

> **Consignes :**
> 1. Au départ, tous les savoirs sont barrés (`~~...~~`).
> 2. Quand un savoir a été mis en œuvre, compris et validé (TP, atelier de professionnalisation ou stage) : retirer les `~~`, cocher `[x]`, et renseigner la preuve ou le lien vers la fiche de situation.
> 3. Commiter régulièrement (`git commit -m "docs: acquisition du savoir S6"`).

---

### Activité 1.1 : Gérer le patrimoine informatique

- [ ] ~~**S1 - Patrimoine et système informatique :** recensement des actifs (CMDB), composants matériels et logiciels, outils de gestion de parc.~~
  *Preuve / Contexte :* `Realisations/Gestion_Parc_GLPI/` - inventaire manuel puis automatisé du parc. **Vérifié.**
- [ ] ~~**S2 - Systèmes d'exploitation et gestion des habilitations :** comptes utilisateurs, droits d'accès, groupes, politiques d'authentification.~~
  *Preuve / Contexte :* `Realisations/Stage_Mairie_Sainte_Anne/` - création de comptes, groupes du domaine Windows et permissions NTFS, appuyé par le rapport de stage. **Vérifié.**
- [ ] ~~**S3 - Disponibilité et continuité d'activité :** enjeux, plans de continuité (PCA) et de reprise (PRA).~~
  *Preuve / Contexte :* ⚠️ Rien à ce jour.
- [ ] ~~**S4 - Sauvegardes et restaurations :** typologies, supports, stratégies et tests de restauration.~~
  *Preuve / Contexte :* ⚠️ Rien à ce jour.
- [ ] ~~**S5 - Cadre juridique du patrimoine :** licences logicielles, contrats, obligations d'archivage, charte informatique.~~
  *Preuve / Contexte :* ⚠️ Rien à ce jour (le juridique traité relève du Web → S13).

---

### Activité 1.2 : Répondre aux incidents et aux demandes d'assistance et d'évolution

- [ ] ~~**S6 - Gestion des incidents et assistance (Helpdesk) :** outils de ticketing, cycle de traitement, référentiels (ITIL), bases de connaissances.~~
  *Preuve / Contexte :* `Realisations/Gestion_Parc_GLPI/` - traitement des tickets. **Vérifié.**
- [ ] ~~**S7 - Diagnostic et résolution :** analyse causale, recherche de causes racines, tests.~~
  *Preuve / Contexte :* `Realisations/Gestion_Parc_GLPI/` et `Realisations/Stage_Mairie_Sainte_Anne/` - diagnostics d'incidents réseau et support (rapport de stage). **Vérifié.** Reformater 2-3 tickets GLPI en symptôme → diagnostic → résolution → documentation renforcerait encore.
- [ ] ~~**S8 - Fondamentaux des réseaux :** modèles OSI/TCP-IP, adressage IP, sous-réseaux, routage, DNS.~~
  *Preuve / Contexte :* `Realisations/Stage_Mairie_Sainte_Anne/` - VLAN, brassage, DNS et tests de connectivité (ping), appuyé par le rapport de stage (en partie en observation). **Vérifié.**
- [ ] ~~**S9 - Systèmes et virtualisation :** systèmes clients/serveurs (Linux, Windows Server), principes de la virtualisation.~~
  *Preuve / Contexte :* `Realisations/Stage_Mairie_Sainte_Anne/` - virtualisation Proxmox, VM Windows 11 et Linux Mint en dual-boot, contrôleur de domaine Windows Server (rapport de stage). **Vérifié.**
- [ ] ~~**S10 - Développement et automatisation système :** algorithmique, scripts d'administration (Bash, PowerShell).~~
  *Preuve / Contexte :* `Realisations/Stage_Mairie_Sainte_Anne/` - commandes système Linux (apt, su/sudo) et usage d'un script batch de déploiement (observé). Partiel.
- [ ] ~~**S11 - Niveaux de service (SLA) :** ententes de service, indicateurs GTR/GTI, obligations de moyens et de résultats.~~
  *Preuve / Contexte :* ⚠️ Rien à ce jour.

---

### Activité 1.3 : Développer la présence en ligne de l'organisation

- [ ] ~~**S12 - Technologies et programmation Web :** HTML/CSS, langages clients/serveurs, requêtage de données, déploiement d'un CMS, référencement (SEO).~~
  *Preuve / Contexte :* Nexus Digital (HTML/CSS, Bootstrap, SEO, SQL), KetaYaso (PrestaShop), portfolio en PHP. **Vérifié.**
- [ ] ~~**S13 - Cadre économique et juridique du Web :** responsabilités éditeur/hébergeur, mentions légales, RGPD, noms de domaine.~~
  *Preuve / Contexte :* Page « Mentions légales » publiée sur le portfolio (éditeur, hébergeur, RGPD). **Vérifié.**

---

### Activité 1.4 : Travailler en mode projet

- [ ] ~~**S14 - Gestion de projet :** planification prédictive (cycle en V, Gantt) et démarches agiles (Scrum, Kanban).~~
  *Preuve / Contexte :* `Realisations/KetaYaso_PrestaShop/` - cahier des charges et charte graphique (cadrage). Partiel.
- [ ] ~~**S15 - Outils de suivi de projet :** gestion de tickets, tableaux de bord, calcul des charges, indicateurs d'avancement.~~
  *Preuve / Contexte :* ni Kanban ni Gantt ni compte rendu des points d'équipe. KetaYaso étant terminé et non poursuivi, ce suivi (S15) sera produit sur un projet de 2e année.

---

### Activité 1.5 : Mettre à disposition des utilisateurs un service informatique

- [ ] ~~**S16 - Architecture et déploiement de services :** composants d'un service, protocoles associés, paquetage et déploiement.~~
  *Preuve / Contexte :* `Realisations/Stage_Mairie_Sainte_Anne/` - mise à disposition de postes virtualisés, d'un serveur LAMP et d'un partage réseau sécurisé (rapport de stage). **Vérifié.** Complété par le déploiement du portfolio en ligne sur Vercel (https://sohan-blemand.vercel.app).
- [ ] ~~**S17 - Validation et recette :** jeux d'essais, tests d'acceptation, procès-verbal de recette.~~
  *Preuve / Contexte :* `Realisations/Stage_Mairie_Sainte_Anne/` - validations par tests lors des mises à disposition (ping, accès réseau, `php -v`, page Apache par défaut). Partiel.

---

### Activité 1.6 : Organiser son développement professionnel

- [ ] ~~**S18 - Veille et développement de carrière :** méthodes de veille, outils de curation et flux, identité numérique professionnelle, valorisation de profil (CV, réseaux).~~
  *Preuve / Contexte :* `Realisations/Veille_IA_Conduite_Autonome/` - veille structurée (IA et conduite autonome) avec entrées publiées chaque semaine et archive PDF. Le portfolio, le CV et les profils LinkedIn/GitHub sont tenus à jour. **Vérifié.**

---

## Technologies mobilisées (issues du portfolio)

- **Développement Web :** HTML5, CSS3, JavaScript, PHP, Bootstrap
- **CMS / e-commerce :** PrestaShop
- **Bases de données :** MySQL, phpMyAdmin
- **Outils & systèmes :** Git, GLPI, GanttProject, Linux, Windows Server
- **En cours :** Python, Android Studio (2e année)
