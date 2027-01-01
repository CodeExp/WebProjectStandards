---
titre: "Annexe - Analyse-conception de plugin-fonctionnalité"
etape: "2. Conception - Cahier des charges"
type: modèle
tags:
  - web-project-standards
  - modele
  - etape-2-conception-cahier-des-charges
projet: 
client: 
date: "{{date}}"
statut: à remplir
source: "Annexe - Analyse-conception de plugin-fonctionnalité.odt"
---
# Annexe - Analyse-conception de plugin-fonctionnalité

## Développement des fonctionnalités

On utilisera une présentation basée sur l'architecture MVC car elle reste la plus utilisée et reste totalement adaptée au web.

### Organisation de la base de données

Cette partie s'apparente à la description du modèle.

#### Organisation des tables

On utilisera un diagramme de classe pour schématiser le modèle.

#### Gestion de la base

On décrira ici les droits de utilisateurs sur les tables (tableau ci-dessous), ainsi que les mesures de sécurité et d'optimisation à mettre en oeuvre.

- **Tableau des droits d'accès aux tables pour chaque rôle-utilisateur** :

|   |   |   |   |   |
| --- | --- | --- | --- | --- |
| Tables \ Rôles | Public | Administrateur |   |   |

(Base CRUD : Create, Read, Update et Delete)

### Pour chaque Fonctionnalité

Cette partie regroupe la partie vue et contrôleur du découpage MVC.

On doit retrouver ici la spécification pour chaque fonctionnalité. Il faut au minimum spécifier la bibliothèque de code ou l'extension de CMS.

Pour une fonctionnalité non-existente et spécifique, il faut spécifier les sous-parties suivantes.

#### Description détaillée

Description du scénario nominal et des cas particuliers.

Dans le cas d'une fonctionnalité de Gestion, avec plusieurs cas d'utilisations simples (création, modification, suppression), il suffit de les décrire sur la base du "BREAD" : Browse, Read, Edit, Add et Delete. Cela permet de déterminer plus facilement les wireframes (il est donc possible de faire des wireframes types pour chaque action du "BREAD") et permet d'éviter de faire les processus et de protocoles.

On y donne aussi le diagramme de cas d'utilisation nominal.

#### Formulaires d'enregistrements

Wireframes des formulaires.

#### Affichage d'informations

Wireframes des pages de présentations.

#### Processus et Protocoles

Diagrammes d'activités et de séquence. Partie facultative pour une programmation avancée.
