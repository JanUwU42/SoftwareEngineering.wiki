Kurzfassung: Ja → eine Release Notes / Changelog Seite ist Best Practice.
Auch wenn Vercel automatisch deployt, kannst du SemVer + Changelog problemlos sauber dokumentieren.
Hier ist, wie Teams das üblicherweise machen:

✅ Best Practice: Wo SemVer-Versionen dokumentieren, wenn Vercel auto-deployed?

Auch bei Auto-Deploy auf main gibt es drei etablierte Möglichkeiten, Versionen sauber festzuhalten:

Option 1 (Standard): Changelog im Repo (CHANGELOG.md)

Das ist der de-facto Standard, unabhängig von Vercel.

Vorteile:

Lebt direkt im Code (Single Source of Truth)

Versionen bleiben für immer nachvollziehbar

Entwickler müssen nicht das Web-UI durchsuchen

Automatisierbar

Format (empfohlen: „Keep a Changelog“ + SemVer)
#### Changelog

##### [1.4.0] – 2025-01-11
###### Added
- Neue User Settings Page

###### Fixed
- Dark Mode Bug beim Laden

###### Changed
- API Response Zeit um 30% verbessert

##### [1.3.2] – 2025-01-08
###### Fixed
- 500er Error bei Webhook

##### Option 2: Git Tags als Versionen

SemVer wird sehr häufig einfach über Git Tags veröffentlicht:

git tag v1.4.0
git push --tags


GitHub generiert automatisch eine Release-Seite → und Vercel kann optional Tag-Deployments machen, wenn ihr wollt.

Vorteile:

Versionierung automatisch in GitHub Release UI

Passend für „echte“ Release-Kandidaten

Changelog kann automatisch aus Commits generiert werden

Best Practice: Jeder Merge in main, der eine neue Version ist → Tag setzen.

Option 3: Release Notes Page (Website oder Notion/Confluence)

Das ist sinnvoll, wenn die Versionen für User oder Stakeholder sichtbar sein sollen.

Viele Teams machen:

/release-notes Seite im Frontend

oder eine Notion/Confluence Page

automatisiert aus GitHub Releases generiert

Das eignet sich v. a. für Produkt- oder Business-Teams.

🎯 Wie kombiniert man es am besten?

Wenn ihr ein kleines bis mittleres Team seid, ist dies das beste Setup:

1️⃣ CHANGELOG.md im Repo

→ Entwickler sehen alle Änderungen direkt im Code.

2️⃣ SemVer per Git Tags (v1.4.0)

→ GitHub Releases automatisch generieren.

3️⃣ (Optional) Automatischer Deploy, aber Versionsinfo bleibt manuell

Vercel deployed weiterhin automatisch beim Merge in main.

4️⃣ (Optional) UI-Release-Notes-Seite

→ Für Product/Stakeholder.

🤖 Bonus: Automatisierung (falls gewünscht)

Ihr könnt Versionierung + Changelog komplett automatisieren mit z. B.:

Changesets (sehr beliebt, moderne Lösung)

semantic-release (klassisch, weit verbreitet)

GitHub Actions, die:

neue Versionen erzeugen (per SemVer)

Changelog generieren

GitHub Releases erstellen

Tag pushen

Dann müsst ihr nichts mehr händisch setzen.