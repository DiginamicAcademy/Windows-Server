# Syllabus — Windows Server et Active Directory

## 1. Fiche signalétique

| Rubrique | Valeur |
|---|---|
| Intitulé | Windows Server et Active Directory |
| Titres RNCP visés | RNCP42463 — TP Technicien supérieur systèmes et réseaux (TSSR)<br>RNCP37680 — TP Administrateur d'infrastructures sécurisées (AIS) |
| Blocs visés | RNCP42463BC02 — Exploiter les éléments de l'infrastructure<br>RNCP37680BC01 — Administrer et sécuriser les infrastructures<br>RNCP37680BC02 — Concevoir et mettre en œuvre une solution en réponse à un besoin d'évolution |
| Durée | 3 jours (21 h), dont 17 h de contenu guidé ; le reste correspond aux pauses et aux déjeuners |

## 2. Public visé

Ce module s'adresse aux apprenants qui préparent :

- le titre professionnel TSSR (RNCP42463), pour le bloc 2 « Exploiter les éléments de l'infrastructure » ;
- le titre professionnel AIS (RNCP37680), pour le bloc 1 « Administrer et sécuriser les infrastructures » et le bloc 2 « Concevoir et mettre en œuvre une solution en réponse à un besoin d'évolution ».

## 3. Prérequis

- Notions de réseau IP : adressage, masque, passerelle, DNS.
- Un hyperviseur (Hyper-V, VirtualBox, VMware ou Proxmox) pour les travaux pratiques, et une image d'évaluation de Windows Server.

Le cours « Active Directory, DNS et DHCP » constitue une introduction plus courte au sujet.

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

**RNCP42463 — bloc 2 « Exploiter les éléments de l'infrastructure »**

- Exploiter un réseau IP.
- Installer et assurer l'exploitation de serveurs Windows et Linux.

**RNCP37680 — bloc 1 « Administrer et sécuriser les infrastructures »**

- Appliquer les bonnes pratiques dans l'administration des infrastructures
- Administrer et sécuriser les infrastructures réseaux
- Administrer et sécuriser les infrastructures systèmes

**RNCP37680 — bloc 2 « Concevoir et mettre en œuvre une solution en réponse à un besoin d'évolution »**

- Concevoir une solution technique répondant à des besoins d'évolution de l'infrastructure
- Mettre en production des évolutions de l'infrastructure

## 5. Programme minuté

Le programme reprend les neuf chapitres du support, avec les durées indiquées dans son sommaire. Il se déroule sur trois journées, pour un total de 17 h de contenu guidé.

### Journée 1 — Fondations : serveur, installation et annuaire (6 h 30)

| # | Séquence | Durée | Contenu |
|---|---|---|---|
| 01 | Présentation de Windows Server | 1 h | rôles d'un serveur, éditions, licences |
| 02 | Installation et post-installation | 2 h | prérequis, installation, nom d'hôte, réseau en PowerShell, pare-feu, mises à jour |
| 03 | Rôles et services | 1 h 30 | rôles et fonctionnalités, gestionnaire de serveur, AD DS, DNS, DHCP, fichiers, impression, IIS |
| 04 | Active Directory, DNS et Kerberos | 2 h | intérêt de l'annuaire, enregistrements DNS du domaine, authentification Kerberos |

### Journée 2 — Annuaire et administration du domaine (6 h)

| # | Séquence | Durée | Contenu |
|---|---|---|---|
| 05 | L'annuaire LDAP et les contrôleurs de domaine | 1 h 30 | GUID, DN, attributs, rôle du DC, NTDS.dit, réplication, SYSVOL |
| 06 | Domaines, forêts et structure de l'annuaire | 1 h 30 | domaine, arbre, forêt, approbations, niveaux fonctionnels, schéma, partitions |
| 07 | Utilisateurs, groupes et ordinateurs | 3 h | consoles, UO, comptes, modèles, étendues et types de groupes, jonction au domaine |

### Journée 3 — Ressources et stratégies de groupe (4 h 30)

| # | Séquence | Durée | Contenu |
|---|---|---|---|
| 08 | Gestion des ressources : AGDLP, SMB, NTFS | 2 h | méthode AGDLP, convention de nommage, partages, permissions NTFS |
| 09 | Les stratégies de groupe | 2 h 30 | GPC et GPT, stratégies locales et de domaine, LSDOU, Appliqué, actualisation |

Les questions « Vérifier ses acquis » et les exercices de chaque chapitre sont traités en séance.

## 6. Méthodes pédagogiques

- Apports structurés à partir du support : schémas, tableaux comparatifs et exemples de commandes.
- Démonstrations en console graphique et en PowerShell.
- Travaux pratiques sur machine virtuelle : installation et configuration du serveur, création d'unités d'organisation, de comptes et de groupes, jonction au domaine, partage SMB et permissions NTFS, création et liaison de GPO.
- Correction commentée des exercices, avec les commandes PowerShell attendues.

## 7. Moyens

- Support de cours en Markdown, organisé en neuf chapitres.
- Hyperviseur et machine virtuelle Windows Server, à partir d'une image d'évaluation.
- Un poste client Windows pour la jonction au domaine.
- PowerShell et les consoles d'administration : Gestionnaire de serveur, Utilisateurs et ordinateurs Active Directory (`dsa.msc`), Centre d'administration Active Directory (`dsac.exe`), Gestion des stratégies de groupe (`gpmc.msc`), outils RSAT, pare-feu Windows (`wf.msc`).

## 8. Modalités d'évaluation

L'évaluation est formative. Chaque chapitre se termine par des questions de vérification des acquis et, pour plusieurs d'entre eux, par un exercice de mise en pratique ; les corrections sont fournies dans le support. Les exercices portent notamment sur la configuration réseau en PowerShell, la création d'utilisateurs et de groupes, la jonction d'un poste au domaine, la mise en œuvre d'AGDLP et la création de GPO.

## 9. Accessibilité

Les supports sont des fichiers Markdown, lisibles par les lecteurs d'écran et les outils d'adaptation. Les travaux pratiques s'exécutent sur des machines virtuelles, ce qui permet de reproduire l'environnement sur un poste adapté.

## 10. Ressources

- Fiche France Compétences RNCP42463 : <https://www.francecompetences.fr/recherche/rncp/42463/>
- Fiche France Compétences RNCP37680 : <https://www.francecompetences.fr/recherche/rncp/37680/>
- Support de cours : <https://github.com/DiginamicAcademy/Windows-Server>

## 11. Mise à jour

Document généré le 3 décembre 2026 à partir de la version `v1.0.1` du cours Windows Server et Active Directory.
