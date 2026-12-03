# Changelog

All notable changes to this project will be documented in this file in English.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

#### 🚀 Added

### 🐛 Fixed

### 🔄 Changed

## [1.1.0] - 2026-12-03

### 🐛 Fixed

- Fix python version warnings
- Fix SQLAlchemy overlaps warnings

### 🔄 Changed

- Update LICENCE declaration in pyproject.toml
- Updating to new i18n paths
- Adding the new multiSelect parameters to pnx-observers and setting it to true to keep the multi observers input behaviour
- Update from id_nomenclature_type_site to cor_site_type.id_base_site in sites API calls
- Update camel cased model names to underscored names
- Update Taxhub api calls to use internal taxhub
- Remove unused code
- Improve types in TS components

## [1.0.0] - 2026-08-25

### Added

- Initial version based on the "Monitoring Habitat Station " module.
- The concept of "habitat" has been replaced by "taxon."
- Plot survey data entry interface (for transects visits) adapted to the "Habitat-Station Monitoring" protocol.
