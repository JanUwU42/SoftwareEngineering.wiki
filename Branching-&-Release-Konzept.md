# Branching & Release Konzept

## Branching-Modell
Wir verwenden **GitHub Flow**:

- `main` ist der einzige langlebige, stabile und deploybare Branch.
- Jeder Change entsteht über kurzlebige Feature Branches:
  - `feature/<beschreibung>`
  - `bug/<beschreibung>`
- Jeder feature branch ist mit einem Issue verknüpft
- Änderungen werden ausschließlich über Pull Requests gemergt.
- Pull Requests benötigen mindestens **1 Review** und alle CI-Checks müssen bestehen.
- main ist immer deploybar

## Branch Protection Rules
`main` ist geschützt:

- Kein Direkt-Push erlaubt
- Pull Request required
- 1+ Reviewer required
- CI Checks müssen erfolgreich sein
- Optional: Require linear history (Squash & Merge), signed commits

## Deployment & Releases (Vercel)
Wir deployen mit **Vercel**:

### Preview Deployments
- Jede Pull Request erzeugt automatisch ein **Preview Deployment**.

### Production Deployment
- Jeder Merge in `main` triggert automatisch ein **Production Deployment** zu Vercel.
- Keine manuellen Schritte notwendig.

## Versionierung
Wir verwenden **Semantic Versioning (SemVer)**:
- Major
- Minor
- Patch

