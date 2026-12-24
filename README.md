# KudiFlow

**Flow smarter. Grow wealthier.**

KudiFlow is a Flutter personal finance app designed to help people track income and expenses, manage budgets, and build savings habits in Ghana cedis (GHS). It is a budgeting and record-keeping tool, not a bank, payment service, lender, or investment platform.

## Product focus

- Income and expense tracking
- Budgets and savings goals
- Financial summaries and spending insights
- Account authentication and user-specific records

User-initiated receipt and CSV imports are part of the ongoing release work; direct access to financial accounts and money movement are outside the initial release scope.

## Development status

KudiFlow is under development for Android and iOS. This repository is not a verified production release. Store submission requires signed release builds, physical-device quality assurance, privacy and support documentation, account-deletion workflows, and completed platform disclosures.

## Getting started

1. Install Flutter and the SDK for your target platform.
2. Configure an authorized Firebase test project or local emulators for development. Never use real financial data in QA.
3. Run `flutter pub get`, `flutter analyze`, and `flutter test`.

Do not commit credentials, signing keys, service account files, or real financial records.

## Project documentation

- [Product requirements](docs/02_Product_Requirements.md)
- [Feature roadmap](docs/03_Feature_Roadmap.md)
- [System architecture](docs/04_System_Architecture.md)
- [Database design](docs/05_Database_Design.md)
- [UI/UX guidelines](docs/06_UI_UX_Guidelines.md)

## License

See [LICENSE](LICENSE).
