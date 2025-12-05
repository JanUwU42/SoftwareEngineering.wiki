## 1. Allgemeine Grundsätze
### Verwendung von pnpm

pnpm ist der zentrale Paketmanager für alle Projektmodule (Frontend, Backend, Tools).

Installation/Entfernen von Pakten erfolgen ausschließlich über:

`pnpm install`
`pnpm add <package>`
`pnpm remove <package>`


Die Datei pnpm-lock.yaml ist versioniert und darf nicht manuell editiert werden.
(Bei Merge Konflikten neu generieren mit: `pnpm install --force`)

## 2. Kriterien zur Aufnahme neuer Pakete
### 2.1. Lizenzprüfung
**Bevor ein neues Paket hinzugefügt wird:**

- Die Plattform wird selbst Open Source, daher sind Copyleft-Lizenzen grundsätzlich erlaubt.

- Voraussetzung: Die Lizenz muss kommerzielle Nutzung zulassen (z. B. GPL, LGPL, AGPL, MIT, Apache-2.0, BSD).

**Nicht erlaubt:**

- Pakete mit restriktiven oder proprietären Lizenzen, die kommerzielle Nutzung einschränken

- Pakete mit fehlender oder unklarer Lizenz

**Die Lizenz wird über folgende Wege geprüft:**

- `pnpm licenses list`

- GitHub Repo / NPM-Seite

### 2.2. Mindestqualität / Maintainer-Anforderungen

Um sicherzustellen, dass Pakete aktiv gepflegt werden und kein Sicherheitsrisiko darstellen:

Ein Paket darf nur aufgenommen werden, wenn:

- Es mindestens 2 Maintainer oder ein aktives Contributor-Team besitzt (Begründung: Single-Point-Of-Failure vermeiden)

- Der letzte Commit nicht älter als 12 Monate ist

- Es eine signifikante Nutzerbasis besitzt

### 2.3. Sicherheitsprüfung

Vor Aufnahme eines Pakets werden Schwachstellen geprüft:

`pnpm audit`

**Regeln:**

- Critical / High Vulnerabilities → Paket darf nicht genutzt werden

- Moderate → Nur mit Begründung & Issue-Dokumentation

- Low → akzeptabel, wenn kein alternatives Paket existiert

## 3. 4-Augen-Prinzip (Code & Dependencies)

Neue Pakete oder Änderungen an Abhängigkeiten dürfen nicht direkt in den Main Branch gelangen.

**Vorgehen:**

- Entwickler erstellt einen Branch (z.B. feature/add-xyz-package)

**Änderung im PR dokumentieren:**

- Warum wird das Paket benötigt?

- Welche Alternativen wurden verglichen?

- Lizenz + Maintainer + Audit-Ergebnis

**Mindestens ein Reviewer aus dem Team muss den PR freigeben.**

## 4. Aktualisierung von Abhängigkeiten
### 4.1. Regelmäßige Updates

Einmal pro Quartal sollte ein "Dependency Update Day" durchgeführt werden. Hier sollte auch nochmal per `pnpm audit` auf Schwachstellen geprüft werden.

### 4.2. SBOM / Transitive Abhängigkeiten
Im Rahmen dieses Tages wird zudem das SBOM überprüft, um sicherzustellen, dass sich keine unerwünschten oder nicht konformen transitiven Abhängigkeiten in das Projekt eingeschlichen haben.

## 5. Entfernung von Paketen

Ein Paket muss entfernt werden, wenn:

- Die Lizenz sich ändert und nicht mehr mit 2. vereinbar ist.

- Das Maintainer-Team das Projekt aufgibt

- Eine nicht beheb­bare kritische Schwachstelle auftritt

- Es durch ein Standardframework ersetzt werden kann

## 6. Dokumentation

Für jedes neue Paket muss ein kurzer Eintrag ins Entwickler-Wiki erfolgen:

- Zweck / Nutzen

- Lizenz

- Audit-Status

- Datum der Aufnahme

Siehe [[Packages]]
