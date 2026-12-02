# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 02 December 2026
### Changed
- The house number and addition fields are now narrower on Finnish shipping and billing address forms in the default checkout skin.

## [1.0.0] - 27 November 2026
### Added
- First release: Loki Checkout add-on for Finland
- Finnish address field labels for shipping and billing (Street Name, Housenumber, Addition, Postal code, Municipality)
- Postal code placeholder (00100) and 5-digit input mask for Finnish addresses
- Finland-specific checkout grid layout with a full-width country field

### Fixed
- Country-specific settings now use the new address-specific and country-specific layout handles
