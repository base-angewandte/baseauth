# Changelog

## 0.5

### Security

- fix a vulnerability that allowed attackers to craft URLs that matched the configured URL, but referred to their domain, by making use of the userdata component
  - many thanks to [kta1kri](https://github.com/kta1kri) for the report!

## 0.4

### Added

- add django-upgrade to pre-commit hooks

### Changed

- upgrade django to 5.2
- upgrade external dependencies
- bump base pre-commit-hooks to 2.5

### Removed

- delete deprecated symlinks from old setup

### Security

- upgraded Django for recent security releases
- upgraded other external dependencies

## 0.3

### Security

- upgraded brotli to 1.2.1 due to [CVE-2026-111497](https://euvd.enisa.europa.eu/vulnerability/CVE-2026-111497)

## 0.2

This version introduces **several breaking changes**, by upgrading the
whole project setup to a more current approach.
