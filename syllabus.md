# Syllabus : Windows Server et Active Directory

## 1. Fiche signalétique

| Rubrique | Valeur |
|---|---|
| Intitulé | Windows Server et Active Directory |
| Titres RNCP visés | Technicien supérieur systèmes et réseaux (titre professionnel, RNCP42463, niveau 5, Ministère du Travail et des Solidarités)<br>Administrateur d'infrastructures sécurisées (titre professionnel, RNCP37680, niveau 6, Ministère du Travail et des Solidarités) |
| Blocs visés | RNCP42463BC02 : Exploiter les éléments de l'infrastructure<br>RNCP37680BC01 : Administrer et sécuriser les infrastructures<br>RNCP37680BC02 : Concevoir et mettre en œuvre une solution en réponse à un besoin d'évolution |
| Durée | 3 jours, soit 21 heures (7 heures par jour) |
| Mode de déroulement | Mixte : présentiel, distanciel ou combinaison des deux |
| Encadrement | Formateur ou formatrice |

## 2. Public visé

Ce module s'adresse aux apprenants qui préparent :

- le titre professionnel Technicien supérieur systèmes et réseaux (RNCP42463, niveau 5), pour le bloc 2, Exploiter les éléments de l'infrastructure ;
- le titre professionnel Administrateur d'infrastructures sécurisées (RNCP37680, niveau 6), pour le bloc 1, Administrer et sécuriser les infrastructures, et le bloc 2, Concevoir et mettre en œuvre une solution en réponse à un besoin d'évolution.

## 3. Prérequis

- Notions de réseau IP : adressage, masque, passerelle et DNS.
- Un hyperviseur (Hyper-V, VirtualBox, VMware ou Proxmox) pour les travaux pratiques, ainsi qu'une image d'évaluation de Windows Server.

Le cours intitulé Active Directory, DNS et DHCP propose une introduction plus courte au même sujet.

## 4. Objectifs pédagogiques et contribution aux blocs

### Objectifs pédagogiques

À la fin de ce module, l'apprenant sait :

1. Présenter Windows Server, ses rôles et ses éditions, et choisir l'édition adaptée à un besoin.
2. Installer Windows Server et réaliser sa configuration post-installation, en graphique et en PowerShell.
3. Installer et situer les rôles AD DS, DNS, DHCP, serveur de fichiers, d'impression et IIS.
4. Expliquer le fonctionnement d'Active Directory : DNS, Kerberos, LDAP, contrôleurs de domaine, réplication.
5. Décrire l'architecture logique : domaines, arbres, forêts, approbations, niveaux fonctionnels, schéma, partitions.
6. Administrer utilisateurs, groupes et ordinateurs, en console et en PowerShell.
7. Appliquer la méthode AGDLP pour gérer les droits d'accès aux partages SMB et NTFS.
8. Créer, lier et dépanner des stratégies de groupe (GPO).

### Contribution aux blocs visés

**RNCP42463BC02 : Exploiter les éléments de l'infrastructure**

- Exploiter un réseau IP.
- Installer et assurer l'exploitation de serveurs Windows et Linux.

**RNCP37680BC01 : Administrer et sécuriser les infrastructures**

- Appliquer les bonnes pratiques dans l'administration des infrastructures
- Administrer et sécuriser les infrastructures réseaux
- Administrer et sécuriser les infrastructures systèmes

**RNCP37680BC02 : Concevoir et mettre en œuvre une solution en réponse à un besoin d'évolution**

- Concevoir une solution technique répondant à des besoins d'évolution de l'infrastructure
- Mettre en production des évolutions de l'infrastructure

## 5. Programme minuté

Le programme suit les neuf chapitres du support et reprend leurs durées. Les chapitres totalisent 17 heures ; les 4 heures restantes des trois journées sont consacrées aux pauses et aux exercices associés.

### Journée 1 : Fondations, serveur et annuaire (9h00-12h30 et 13h30-17h00)

| Horaire | Séquence | Durée | Contenu |
|---|---|---|---|
| 9h00-10h00 | Chapitre 01 : Présentation de Windows Server | 1 h | rôles d'un serveur, éditions, licences |
| 10h00-10h30 | Pause | 30 min | suspension de séance |
| 10h30-12h30 | Chapitre 02 : Installation et post-installation | 2 h | prérequis, installation, nom d'hôte, réseau en PowerShell, pare-feu, mises à jour |
| 12h30-13h30 | Déjeuner | 1 h | repas |
| 13h30-15h00 | Chapitre 03 : Rôles et services | 1 h 30 | rôles et fonctionnalités, Gestionnaire de serveur, AD DS, DNS, DHCP, fichiers, impression, IIS |
| 15h00-17h00 | Chapitre 04 : Active Directory, DNS et Kerberos | 2 h | intérêt de l'annuaire, enregistrements DNS du domaine, authentification Kerberos |

### Journée 2 : Annuaire et administration du domaine (9h00-12h30 et 13h30-17h00)

| Horaire | Séquence | Durée | Contenu |
|---|---|---|---|
| 9h00-10h30 | Chapitre 05 : L'annuaire LDAP et les contrôleurs de domaine | 1 h 30 | GUID, DN, attributs, rôle du contrôleur de domaine, NTDS.dit, réplication, SYSVOL |
| 10h30-11h00 | Pause | 30 min | suspension de séance |
| 11h00-12h30 | Chapitre 06 : Domaines, forêts et structure de l'annuaire | 1 h 30 | domaine, arbre, forêt, approbations, niveaux fonctionnels, schéma, partitions |
| 12h30-13h30 | Déjeuner | 1 h | repas |
| 13h30-16h30 | Chapitre 07 : Utilisateurs, groupes et ordinateurs | 3 h | consoles, unités d'organisation, comptes, modèles, étendues et types de groupes, jonction au domaine |
| 16h30-17h00 | Exercices et questions du chapitre 07 | 30 min | arborescence d'UO, création de comptes et de groupes, désactivation d'un compte, jonction au domaine |

### Journée 3 : Ressources et stratégies de groupe (9h00-12h30 et 13h30-17h00)

| Horaire | Séquence | Durée | Contenu |
|---|---|---|---|
| 9h00-11h00 | Chapitre 08, Gestion des ressources : AGDLP, SMB et NTFS | 2 h | méthode AGDLP, convention de nommage, partages SMB, permissions NTFS |
| 11h00-11h15 | Pause | 15 min | suspension de séance |
| 11h15-12h30 | Exercice du chapitre 08 : AGDLP et partage SMB | 1 h 15 | groupes globaux et de domaine local, partage du dossier, permissions NTFS, test avec un compte de chaque service |
| 12h30-13h30 | Déjeuner | 1 h | repas |
| 13h30-16h00 | Chapitre 09 : Les stratégies de groupe | 2 h 30 | GPC et GPT, stratégies locales et de domaine, LSDOU, option Appliqué, actualisation, gpresult |
| 16h00-16h15 | Pause | 15 min | suspension de séance |
| 16h15-17h00 | Exercices et questions du chapitre 09 | 45 min | création et liaison de GPO, ordre d'application, option Appliqué, vérification avec gpresult |

Les questions de vérification des acquis et les exercices de chaque chapitre sont traités en séance, avec leur correction commentée.

## 6. Méthodes pédagogiques

- Apports structurés à partir du support : schémas, tableaux comparatifs et exemples de commandes.
- Démonstrations en console graphique et en PowerShell.
- Travaux pratiques sur machine virtuelle : installation et configuration du serveur, création d'unités d'organisation, de comptes et de groupes, jonction au domaine, partage SMB et permissions NTFS, création et liaison de GPO.
- Correction commentée des exercices, avec les commandes PowerShell attendues.
- La formation est animée par un formateur ou une formatrice, qui intervient sur place ou à distance selon le mode retenu.

## 7. Moyens

- Support de cours en Markdown, organisé en neuf chapitres.
- Hyperviseur et machine virtuelle Windows Server, à partir d'une image d'évaluation.
- Un poste client Windows pour la jonction au domaine.
- PowerShell et les consoles d'administration : Gestionnaire de serveur, Utilisateurs et ordinateurs Active Directory (dsa.msc), Centre d'administration Active Directory (dsac.exe), Gestion des stratégies de groupe (gpmc.msc), outils RSAT et pare-feu Windows (wf.msc).
- Selon le mode retenu, une salle équipée en présentiel ou une connexion à distance avec un outil de visioconférence.
- La formation peut se dérouler en présentiel, à distance ou en mode mixte. Un formateur ou une formatrice en assure l'animation, sur place ou à distance.

## 8. Modalités d'évaluation

L'évaluation est formative. Chaque chapitre se termine par des questions de vérification des acquis ou par un exercice de mise en pratique ; les corrections sont fournies dans le support. Les exercices portent notamment sur la configuration réseau en PowerShell, la création d'utilisateurs et de groupes, la jonction d'un poste au domaine, la mise en œuvre d'AGDLP et la création de GPO. Ils sont corrigés et commentés en séance.

## 9. Accessibilité

Les supports sont des fichiers Markdown, lisibles par les lecteurs d'écran et les outils d'adaptation. Les travaux pratiques s'exécutent sur des machines virtuelles, ce qui permet de reproduire l'environnement sur un poste adapté. La formation peut se dérouler en présentiel, à distance ou en mode mixte ; à distance, un poste capable de faire tourner un hyperviseur et une connexion adaptée sont nécessaires. Les besoins d'adaptation peuvent être signalés à l'organisme de formation.

## 10. Ressources

Le support de cours est organisé en neuf chapitres. Chaque entrée résume le chapitre, signale le travail pratique éventuel et indique les objectifs pédagogiques auxquels il contribue.

**Chapitre 01 : Présentation de Windows Server.** Le chapitre définit Windows Server, distingue le serveur du poste client, décrit les principaux rôles et compare les éditions avec leur modèle de licence. Il contribue à l'objectif 1, Présenter Windows Server, ses rôles et ses éditions, et choisir l'édition adaptée à un besoin, et introduit l'objectif 3, Installer et situer les rôles AD DS, DNS, DHCP, serveur de fichiers, d'impression et IIS.

**Chapitre 02 : Installation et post-installation.** Le chapitre couvre les prérequis matériels, l'installation avec ou sans interface graphique, le nom d'hôte, la configuration réseau en graphique et en PowerShell, le pare-feu et les mises à jour. Le travail pratique fait renommer un serveur, l'adresser, autoriser le ping entrant et vérifier sa configuration uniquement en PowerShell. Il contribue à l'objectif 2, Installer Windows Server et réaliser sa configuration post-installation, en graphique et en PowerShell.

**Chapitre 03 : Rôles et services.** Le chapitre distingue rôles et fonctionnalités, montre l'impact de l'ajout d'un rôle, présente le Gestionnaire de serveur et situe AD DS, DNS, DHCP, le serveur de fichiers, le serveur d'impression et IIS. Il contribue à l'objectif 3, Installer et situer les rôles AD DS, DNS, DHCP, serveur de fichiers, d'impression et IIS, et prépare l'objectif 4.

**Chapitre 04 : Active Directory, DNS et Kerberos.** Le chapitre présente l'annuaire Active Directory, sa dépendance à DNS et l'authentification Kerberos, du TGT au ticket de service. Il contribue à l'objectif 4, Expliquer le fonctionnement d'Active Directory : DNS, Kerberos, LDAP, contrôleurs de domaine, réplication.

**Chapitre 05 : L'annuaire LDAP et les contrôleurs de domaine.** Le chapitre décrit LDAP, le GUID, le DN et les principaux attributs d'un utilisateur, puis le rôle du contrôleur de domaine, la base NTDS.dit et la réplication de SYSVOL. Il approfondit l'objectif 4 et pose les bases de l'objectif 5, Décrire l'architecture logique.

**Chapitre 06 : Domaines, forêts et structure de l'annuaire.** Le chapitre distingue domaine, sous-domaine, arbre et forêt, et explique les relations d'approbation, les niveaux fonctionnels, le schéma et les partitions. Il contribue à l'objectif 5, Décrire l'architecture logique : domaines, arbres, forêts, approbations, niveaux fonctionnels, schéma, partitions.

**Chapitre 07 : Utilisateurs, groupes et ordinateurs.** Le chapitre présente les outils d'administration, les unités d'organisation, la création et la gestion des comptes utilisateurs, les étendues et types de groupes, puis la jonction d'un ordinateur au domaine. Le travail pratique fait créer une arborescence d'UO, trois utilisateurs et un groupe global, désactiver un compte et joindre un poste. Il contribue à l'objectif 6, Administrer utilisateurs, groupes et ordinateurs, en console et en PowerShell, et introduit les groupes sur lesquels repose l'objectif 7.

**Chapitre 08, Gestion des ressources : AGDLP, SMB et NTFS.** Le chapitre applique la méthode AGDLP, fixe une convention de nommage des groupes, partage un dossier en SMB et attribue les permissions NTFS. Le travail pratique fait concevoir les groupes d'un partage, le partager, poser les permissions et tester avec un compte de chaque service. Il contribue à l'objectif 7, Appliquer la méthode AGDLP pour gérer les droits d'accès aux partages SMB et NTFS.

**Chapitre 09 : Les stratégies de groupe.** Le chapitre explique le stockage d'une GPO dans le GPC et le GPT, distingue stratégies locales et de domaine, détaille l'ordre LSDOU, l'option Appliqué, l'actualisation et la vérification avec gpresult. Le travail pratique fait créer des GPO liées au domaine et à une UO, comparer leur application et tester l'option Appliqué. Il contribue à l'objectif 8, Créer, lier et dépanner des stratégies de groupe (GPO).

Le support de cours est publié à l'adresse <https://github.com/DiginamicAcademy/Windows-Server>.

## 11. Mise à jour

1. Dernière mise à jour du syllabus : 7 décembre 2026.
2. Version du cours : v1.0.3.
3. Référentiel RNCP consulté le 7 décembre 2026 : fiche RNCP42463, <https://www.francecompetences.fr/recherche/rncp/42463/> ; fiche RNCP37680, <https://www.francecompetences.fr/recherche/rncp/37680/>.
