# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.4.2] - 2026-11-30

- Updated Drupal core to 11.4.14 (security update).
- Updated symfony/* to 7.4.24 and 7.4.25, and twig/twig and twig/html-extra
  to 3.31.1 (security advisories).
- Updated the itkdev-docker templates. nginx blocks the Drupal maintenance
  scripts and sends only valid CSS and JS aggregate names to PHP.

## [1.4.1] - 2026-11-18

- [PR-141](https://github.com/itk-dev/filmfolk/pull/141)
  - Security update drupal/core 11.4.11 => 11.4.13 ([PSA-2026-11-16](https://www.drupal.org/psa-2026-11-16),
    SA-CORE-2026-017, SA-CORE-2026-018)
  - Updated masterminds/html5 and symfony/* packages that drupal/core-recommended 11.4.13 requires

## [1.4.0] - 2026-10-29

- [PR-139](https://github.com/itk-dev/filmfolk/pull/139)
  - Update drupal core ^11.4
  - Update contrib modules minor versions

## [1.3.6] - 2026-10-27

- [PR-140](https://github.com/itk-dev/filmfolk/pull/140)
  - Use maintained nginx/nginx-unprivileged image

## [1.3.5] - 2026-10-14

- [PR-136](https://github.com/itk-dev/filmfolk/pull/136)
  - Security update drupal core 11.3.13 => 11.4.10

## [1.3.4] - 2026-07-01

- [PR-135](https://github.com/itk-dev/filmfolk/pull/135)
  - Security update

## [1.3.3] - 2026-05-20

- [PR-134](https://github.com/itk-dev/filmfolk/pull/134)
  - Drupal core security update

## [1.3.2] - 2026-03-16

- [PR-133](https://github.com/itk-dev/filmfolk/pull/133)
  Release 1.3.2

## [1.3.1] - 2025-11-19

- [PR-132](https://github.com/itk-dev/filmfolk/pull/132)
  - Security update
  - Uninstalled update module
  - Updated config
  - Handled baseurl in documentation

## [1.3.0] - 2025-11-18

- [PR-130](https://github.com/itk-dev/filmfolk/pull/130)
  Security update

## [1.2.2] - 2025-09-17

- [PR-128](https://github.com/itk-dev/filmfolk/pull/128)
  - Add space above profile image on desktop
  - Only show background color on profile image wrapper when no image is uploaded

## [1.2.1] - 2025-09-11

- [PR-126](https://github.com/itk-dev/filmfolk/pull/126)
  - Set header height
  - Only hide overflow on desktop
  - Add spacing above logo on small devices
  - Only enable grid view on larger screens
  - Avoid column layout for experience on mobile.

## [1.2.0] - 2025-09-04

- [PR-125](https://github.com/itk-dev/filmfolk/pull/125)
  Updated page titles to tell what is actually shown

## [1.1.0] - 2025-09-01

- [PR-123](https://github.com/itk-dev/filmfolk/pull/123)
  Miscellaneous fixes and improvements

## [1.0.0] - 2025-07-01

- [PR-122](https://github.com/itk-dev/filmfolk/pull/122)
  4879: Updated field labels
- [PR-121](https://github.com/itk-dev/filmfolk/pull/121)
  Styling - Fixes [#120](https://github.com/itk-dev/filmfolk/issues/120)
- [PR-119](https://github.com/itk-dev/filmfolk/pull/119)
  4867: Fixed check of boolean value
- [PR-118](https://github.com/itk-dev/filmfolk/pull/118)
  - 4822: Disabled auto-submit on filters
  - 4822: Updated stg deployment
- [PR-117](https://github.com/itk-dev/filmfolk/pull/117)
  Implements custormer feedback
- [PR-98](https://github.com/itk-dev/filmfolk/pull/98)
  Added build and deployment scripts
- [PR-109](https://github.com/itk-dev/filmfolk/pull/109)
  Fix broken links on documentation.
- [PR-109](https://github.com/itk-dev/filmfolk/pull/109)
  Added custom template for "Funktioner og erfaringsniveau" and proper placeholder labels
- [PR-110](https://github.com/itk-dev/filmfolk/pull/110)
  Added sorting to view
- [PR-108](https://github.com/itk-dev/filmfolk/pull/108)
  Improved search
- [PR-107](https://github.com/itk-dev/filmfolk/pull/107)
  - Updated “Alle kommuner“ placeholder text
  - Adde search description content block
  - Disabled alt text on profile image
  - Added user email to profile view
- [PR-105](https://github.com/itk-dev/filmfolk/pull/105)
  - Implement testfeedback [#101](https://github.com/itk-dev/filmfolk/issues/101)
- [PR-100](https://github.com/itk-dev/filmfolk/pull/100)
  - Fix minor styling issues [#87](https://github.com/itk-dev/filmfolk/issues/87)
- [PR-99](https://github.com/itk-dev/filmfolk/pull/99)
  - Updated itk-dev/drupal_admin_message and itk-dev/web_accessibility_statement
  - Applied secutry updates
- [PR-96](https://github.com/itk-dev/filmfolk/pull/96)
  Cleaned up tasks
- [PR-97](https://github.com/itk-dev/filmfolk/pull/97)
  Fixed edit password visibility
- [PR-92](https://github.com/itk-dev/filmfolk/pull/92)
  Documentation deployment on github pages
- [PR-88](https://github.com/itk-dev/filmfolk/pull/88)
  Site admin config
- [PR-84](https://github.com/itk-dev/filmfolk/pull/84)
  - Added documentation
  - Minor fixes
- [PR-85](https://github.com/itk-dev/filmfolk/pull/85)
  Giving person role permisions to cancel their own account and to view their own info.
- [PR-81](https://github.com/itk-dev/filmfolk/pull/81)
  Update fixtures for Function, experience and person
- [PR-75](https://github.com/itk-dev/filmfolk/pull/75)
  Let authenticated user see person profile details
- [PR-77](https://github.com/itk-dev/filmfolk/pull/77)
  - Made password not required when creating person
  - Hid role selector
- [PR-73](https://github.com/itk-dev/filmfolk/pull/73)
  Change roles update documentation
- [PR-72](https://github.com/itk-dev/filmfolk/pull/72)
  Added admin message and masquerade modules
- [PR-61](https://github.com/itk-dev/filmfolk/pull/61)
  Documentation for menus and user role for menu management.
- [PR-67](https://github.com/itk-dev/filmfolk/pull/67)
  Cleaned up user form
- [PR-70](https://github.com/itk-dev/filmfolk/pull/70)
  Clean up funktion/erfaring form element.
- [PR-60](https://github.com/itk-dev/filmfolk/pull/60)
  Change :focus color from primary to a dark color to preserve contrast.
- [PR-68](https://github.com/itk-dev/filmfolk/pull/68)
  Add documentation for block editing
- [PR-59](https://github.com/itk-dev/filmfolk/pull/59)
  Person management
- [PR-58](https://github.com/itk-dev/filmfolk/pull/58)
  - Allow anonymous user to view profiles.
- [PR-57](https://github.com/itk-dev/filmfolk/pull/57)
  - Restored content blocks
  - Allowed anonymoues users to see person profile
  - Added [Faker](https://fakerphp.org/) in fixtures
- [PR-56](https://github.com/itk-dev/filmfolk/pull/56)
  - Remove link on kommune field
  - Adjust grid
  - Cleanup styling
- [PR-54](https://github.com/itk-dev/filmfolk/pull/54)
  Person full user profile fields styling
- [PR-52](https://github.com/itk-dev/filmfolk/pull/52)
  Styling Person user profile
- [PR-50](https://github.com/itk-dev/filmfolk/pull/50)
  Added Person user profile
- [PR-47](https://github.com/itk-dev/filmfolk/pull/47)
  Sorted persons by creation time (descending)
- [PR-43](https://github.com/itk-dev/filmfolk/pull/43)
  Updated search index configuration and filters
- [PR-45](https://github.com/itk-dev/filmfolk/pull/45)
  Issue 30: Web accessibility statement
- [PR-46](https://github.com/itk-dev/filmfolk/pull/46)
  - Add additional fields to Signup form
- [PR-41](https://github.com/itk-dev/filmfolk/pull/41)
  - Profile page enhancements
- [PR-42](https://github.com/itk-dev/filmfolk/pull/42)
  - Add favicon
- [PR-29](https://github.com/itk-dev/filmfolk/pull/29)
  - Added person manager and editor roles
- [PR-28](https://github.com/itk-dev/filmfolk/pull/28)
  - Rearrange user profile page
  - Add info to footer
  - Update the use of content blocks
  - Add social media menu for footer
  - Adjust alignment of mobile menu
- [PR-24](https://github.com/itk-dev/filmfolk/pull/24)
  - Cleanup theme library
  - Change repeated background symbol
- [PR-22](https://github.com/itk-dev/filmfolk/pull/22)
  - Added "Person" role
  - Updated (user) search index to only include persons
- [PR-19](https://github.com/itk-dev/filmfolk/pull/19)
  Updated markdown workflow
- [PR-18](https://github.com/itk-dev/filmfolk/pull/18)
  Updated workflow files
- [PR-17](https://github.com/itk-dev/filmfolk/pull/17)
  Added JavaScript workflow
- [PR-14](https://github.com/itk-dev/filmfolk/pull/14)
  Add profile picture
- [PR-12](https://github.com/itk-dev/filmfolk/pull/12)
  Cleaned up styles
- [PR-4](https://github.com/itk-dev/filmfolk/pull/4)
  - Add blocks and views UI
  - Create page title block, to show info on search page
  - Styling of search results
  - styling search filters

- [PR-3](https://github.com/itk-dev/filmfolk/pull/3)
  Development setup

[Unreleased]: https://github.com/rimi-itk/filmfolk/compare/1.4.2...HEAD
[1.4.2]: https://github.com/rimi-itk/filmfolk/compare/1.4.1...1.4.2
[1.4.1]: https://github.com/rimi-itk/filmfolk/compare/1.4.0...1.4.1
[1.4.0]: https://github.com/rimi-itk/filmfolk/compare/1.3.6...1.4.0
[1.3.6]: https://github.com/rimi-itk/filmfolk/compare/1.3.5...1.3.6
[1.3.5]: https://github.com/rimi-itk/filmfolk/compare/1.3.4...1.3.5
[1.3.4]: https://github.com/rimi-itk/filmfolk/compare/1.3.3...1.3.4
[1.3.3]: https://github.com/rimi-itk/filmfolk/compare/1.3.2...1.3.3
[1.3.2]: https://github.com/rimi-itk/filmfolk/compare/1.3.1...1.3.2
[1.3.1]: https://github.com/rimi-itk/filmfolk/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/rimi-itk/filmfolk/compare/1.2.2...1.3.0
[1.2.2]: https://github.com/rimi-itk/filmfolk/compare/1.2.1...1.2.2
[1.2.1]: https://github.com/rimi-itk/filmfolk/compare/1.2.0...1.2.1
[1.2.0]: https://github.com/rimi-itk/filmfolk/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/rimi-itk/filmfolk/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/rimi-itk/filmfolk/releases/tag/1.0.0
