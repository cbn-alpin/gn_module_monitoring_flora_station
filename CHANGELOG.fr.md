# Changelog

Toutes les modifications notables apportées à ce projet seront documentées dans ce fichier en français.

Le format est basé sur [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
et ce projet adhère à [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Inédit]

#### 🚀 Ajouts

### 🐛 Corrections

### 🔄 Changements

## [1.1.0] - 2026-12-03

### 🐛 Corrections

- Suppression des warnings python version
- Suppressions des warnings SQLAlchemy overlaps

### 🔄 Changements

- Mise à jour de la LICENCE dans pyproject.toml
- Mise à jour des chemins de traductions
- Ajout du champ multiSelect dans pnx-observers
- Chamgement de id_nomenclature_type_site vers cor_site_type.id_base_site dans les API de sites
- Changement des noms de modèles camel case vers les noms underscore
- Mise à jour des appels vers Tachub pour utiliser le taxhub interne
- Nettoyage du code inutilisé
- Amélioration du typage dse composants typescript

## [1.0.0] - 2026-08-25

### 🚀 Ajouté

- Version initiale basée sur le module Monitoring Habitat Station.
- Notion d'habitat remplacé par celle de taxon.
- Interface de saisie des relevés d'une placette lors d'une visité adapté au protocole Suivi Habitat Station.
