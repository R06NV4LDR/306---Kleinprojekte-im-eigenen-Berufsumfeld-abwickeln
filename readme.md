# Vorgehensmodelle

Kurzer Überblick gängiger Vorgehensmodelle mit Kategorie, Eignung, Phasen, Meilensteinen, Artefakten, Rollen und Besonderheiten.

## Übersichtstabelle

| Modell | Kategorie | Eignung | Phasen (typisch) | Meilensteine | Artefakte | Rollen | Besonderheiten |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Wasserfall | Klassisch, linear | Klare, stabile Anforderungen | Analyse, Design, Implementierung, Test, Rollout | Pflichtenheft abgenommen, Design freigegeben, Testabnahme, Go-Live | Lasten/Pflichtenheft, Architekturdoku, Testplan, Abnahmeprotokoll | Projektleiter, Analyst, Architekt, Entwickler, Tester, QS | Strikte Phasenreihenfolge, Change-kritisch, hohe Doku-Tiefe |
| V-Modell XT | Klassisch, stark reguliert | Öffentliche Verwaltung, regulierte Branchen | Systemanforderung, Systemdesign, Architektur, Implementierung, Integration, Abnahme | Baselines je Ebene, QS-Freigaben, Abnahme | System-/SW-Architektur, Integrationsplan, Teststufenpläne, Nachweisführung | Auftraggeber, PL, QS, Architekt, Entwickler, Tester | Verfolgbarkeit Anforderungen→Tests, definierte Rollen und Produkte |
| Scrum | Agil, inkrementell | Produkte mit wechselnden Anforderungen | Product Backlog, Sprint Planning, Sprint, Review, Retrospektive | Sprint Goal erreicht, Release, Increment akzeptiert | Product/Sprint Backlog, Increment, Definition of Done | Product Owner, Scrum Master, Dev Team | Timeboxes, Events fix, selbstorganisiertes Team |
| Kanban | Lean, flow-basiert | Service-/Ops-Teams, Wartung | Backlog → Ready → In Progress → Review → Done | Service-Level-Ziele, Lead-Time-Ziele | Kanban-Board, Policies, Metriken | Team, Service Owner | WIP-Limits, kontinuierlicher Fluss, Pull-Prinzip |
| Lean Startup | Hypothesen-getrieben | Frühe Produktfindung, MVP | Build, Measure, Learn | MVP validiert, Pivot/Persevere Entscheidung | Hypothesen, Experimente, MVP, Messungen | Founder/Product, Dev, Data/Research | Validiertes Lernen, kurze Zyklen, Experiment-Driven |
| Hermes | Hybrid, phasenorientiert | CH-Behörden, grosse Vorhaben | Initialisierung, Konzept, Realisierung, Einführung, Betrieb | Phasenfreigaben, Meilensteine pro Modul (z.B. Migration bereit) | Systemspezifikation, Realisierungskonzept, Migrations-/Betriebskonzept, Tests | Auftraggeber, Projektleiter, QS, Fachvertreter, Betrieb | Vorgehensmodule und Szenarien, klare Rollen, Checklisten |
| RUP | Iterativ, use-case-getrieben | Mittlere/grosse SW-Projekte | Inception, Elaboration, Construction, Transition | Lifecycle Objectives, Architecture Baseline, Initial Operational Capability, Product Release | Vision, Use-Case Model, SW-Architektur-Doku, Iterationspläne, Testfälle | Analyst, Architekt, Entwickler, Tester, CM | 4+1 Sichten, disziplinenbasiert, starke Iterationen |
| Extreme Programming (XP) | Agil, engineering-fokussiert | Hohe Änderungsrate, kleine Teams | Exploration, Planning, Iterationen, Release, Maintenance | Iteration abgeschlossen, Release live | User Stories, Akzeptanz-/Unit-Tests, Code, CI-Pipeline | Kunde, Coach, Tracker, Entwickler | TDD, Pair Programming, Collective Code Ownership, Continuous Integration |
| Design Thinking | Nutzerzentriert, innovationsfokussiert | Problem-/Lösungsfindung, Vorphase | Understand/Empathize, Define, Ideate, Prototype, Test | Problemframe validiert, Prototyp validiert | Personas, Journey Maps, Prototypen, Testnotizen | Facilitator, Designer, Stakeholder, Nutzer | Divergent→Convergent Zyklen, Co-Creation, schnelle Prototypen |
| Crystal (z.B. Clear) | People-centric agil | Kleine bis mittlere Teams, variable Kritikalität | Chartering, Cycles for Delivery, Closure | Release, Retrospektive, Postmortem | Produkt-Backlog, Use Cases, Tests, Notizen | Sponsor, Lead Designer, Programmierer, Nutzervertreter | Tailoring nach Teamgrösse/Kritikalität, leichte Doku, Osmotic Communication |

## Kurzerklärungen neuer Modelle

- Hermes: Schweizer Standard mit klaren Phasen, Rollen und Checklisten; modular über Szenarien (z.B. Systementwicklung, Dienstleistung) anpassbar und stark auf Projektsteuerung fokussiert.
- RUP: Iterativ-inkrementell, use-case- und architekturgetrieben; gliedert Arbeit in Disziplinen (Requirements, Analysis, Design, Implementation, Test, Deployment) über vier Phasen.
- Extreme Programming (XP): Agiles Engineering-Framework mit kurzen Iterationen, starkem Fokus auf Code-Qualität und Feedback durch TDD, Pair Programming und Continuous Integration.
- Design Thinking: Nutzerzentrierter Problemlösungsprozess mit abwechselnd divergenten und konvergenten Schritten zur Ideenfindung und Validierung über schnelle Prototypen.
- Crystal: Familie leichter, menschenzentrierter Methoden; Variante wird nach Teamgrösse und Systemkritikalität gewählt (z.B. Clear für kleine Teams), betont direkte Kommunikation und minimale Artefakte.

## Flussdiagramme (Mermaid)

### Wasserfall
```mermaid
flowchart LR
	A[Analyse] --> B[Design]
	B --> C[Implementierung]
	C --> D[Test]
	D --> E[Rollout]
```

### V-Modell XT
```mermaid
flowchart LR
	A[Systemanforderung] --> B[Systemdesign]
	B --> C[Softwarearchitektur]
	C --> D[Implementierung]
	D --> E[Integration]
	E --> F[Systemtest]
	F --> G[Abnahme]
```

### Scrum
```mermaid
flowchart LR
	A[Product Backlog] --> B[Sprint Planning]
	B --> C[Sprint]
	C --> D[Sprint Review]
	D --> E[Retro]
	E --> C
	D --> F[Release]
```

### Kanban
```mermaid
flowchart LR
	A[Backlog] --> B[Ready]
	B --> C[In Progress]
	C --> D[Review]
	D --> E[Done]
	C -.->|WIP-Limit| C
```

### Lean Startup
```mermaid
flowchart LR
	A[Build MVP] --> B[Measure]
	B --> C[Learn]
	C -->|Pivot?| A
	C -->|Persevere| A
```

### Hermes
```mermaid
flowchart LR
	A[Initialisierung] --> B[Konzept]
	B --> C[Realisierung]
	C --> D[Einführung]
	D --> E[Betrieb]
```

### RUP
```mermaid
flowchart LR
	A[Inception] --> B[Elaboration]
	B --> C[Construction]
	C --> D[Transition]
	D --> C
```

### Extreme Programming (XP)
```mermaid
flowchart LR
	A[Exploration] --> B[Planning]
	B --> C[Iteration to Release]
	C --> D[Release]
	D --> E[Maintenance]
	E --> B
```

### Design Thinking
```mermaid
flowchart LR
	A[Empathize] --> B[Define]
	B --> C[Ideate]
	C --> D[Prototype]
	D --> E[Test]
	E --> B
```

### Crystal
```mermaid
flowchart LR
	A[Chartering] --> B[Cycle]
	B --> C[Delivery]
	C --> D[Closure]
	D --> B
```

---

Vorgehensmodelle definieren je nach Projekt die Vorgehensweise während des Projekts.
Klassische Modelle wie Hermes 

---

Zusammenfassung: Vorgehensmodelle der Informatik

Vorgehensmodelle beschreiben, wie Software- und IT-Projekte geplant, umgesetzt und kontrolliert werden. Sie geben Struktur, definieren Rollen, Phasen, Artefakte und Meilensteine. Je nach Projektart eignen sich unterschiedliche Modelle.

🔹 Klassische Vorgehensmodelle
IPERKA

IPERKA ist ein einfaches, lineares Vorgehensmodell, das vor allem in der Ausbildung eingesetzt wird. Es gliedert Projekte in sechs klar definierte Phasen von der Informationsbeschaffung bis zur Auswertung. Das Modell ist gut verständlich, jedoch wenig flexibel bei Änderungen.

Wasserfallmodell

Das Wasserfallmodell ist ein streng lineares Vorgehensmodell. Jede Phase muss abgeschlossen sein, bevor die nächste beginnt. Es eignet sich für Projekte mit stabilen und klaren Anforderungen, ist jedoch unflexibel bei nachträglichen Änderungen.

V-Modell

Das V-Modell erweitert das Wasserfallmodell um eine starke Test- und Qualitätssicherung. Jeder Entwicklungsphase ist eine entsprechende Testphase zugeordnet. Es wird häufig bei sicherheitskritischen oder regulierten Systemen eingesetzt.

Spiralmodell

Das Spiralmodell kombiniert klassische und iterative Ansätze. Der Fokus liegt auf der frühen Identifikation und Minimierung von Risiken. Jede Iteration endet mit einer Bewertung, bevor die nächste Runde gestartet wird.

HERMES

HERMES ist ein standardisiertes Vorgehensmodell, das vor allem in der öffentlichen Verwaltung in der Schweiz eingesetzt wird. Es ist stark strukturiert, dokumentationslastig und eignet sich für große, formelle IT-Projekte.

🔹 Iterative & agile Vorgehensmodelle
RUP (Rational Unified Process)

RUP ist ein iteratives Vorgehensmodell mit starkem Fokus auf Architektur und Objektorientierung. Die Entwicklung erfolgt in Phasen und Iterationen. Es eignet sich für große, komplexe Softwareprojekte.

Scrum

Scrum ist eines der bekanntesten agilen Modelle. Die Entwicklung erfolgt in kurzen Iterationen (Sprints). Regelmäßige Reviews und Retrospektiven sorgen für kontinuierliches Feedback. Scrum eignet sich besonders für komplexe Produkte mit sich ändernden Anforderungen.

Kanban

Kanban verfolgt keinen festen Phasenplan, sondern setzt auf einen kontinuierlichen Arbeitsfluss. Aufgaben werden visualisiert und durch das Setzen von WIP-Limits begrenzt. Es eignet sich besonders für Wartung, Support und laufende Arbeiten.

Extreme Programming (XP)

XP ist ein sehr techniknahes agiles Modell. Es legt großen Wert auf Codequalität, Tests und enge Zusammenarbeit mit dem Kunden. Typische Praktiken sind Pair Programming und Test Driven Development. XP eignet sich für kleine Teams mit häufigen Änderungen.

Crystal

Crystal ist eine Familie agiler Methoden. Der Fokus liegt auf Menschen, Kommunikation und Anpassungsfähigkeit. Je nach Teamgröße und Projektkritikalität wird eine passende Crystal-Variante gewählt.

🔹 Innovations- und Betriebsmodelle
Design Thinking

Design Thinking ist kein klassisches Software-Vorgehensmodell, sondern ein kreativer Problemlösungsansatz. Der Mensch steht im Mittelpunkt. Durch Prototypen und Tests werden Lösungen iterativ verbessert. Es eignet sich besonders für Innovations- und Ideenfindungsphasen.

DevOps

DevOps ist weniger ein Vorgehensmodell als vielmehr eine Kultur und Sammlung von Praktiken. Ziel ist die enge Zusammenarbeit von Entwicklung und Betrieb. Automatisierung, CI/CD und Monitoring stehen im Fokus. DevOps eignet sich für moderne Softwarelandschaften mit häufigen Releases.

🔑 Gesamtfazit

Klassische Modelle bieten Struktur und Planungssicherheit, sind aber unflexibel

Agile Modelle sind flexibel, kundenorientiert und iterativ

Hybridmodelle verbinden Planung mit Agilität

Design Thinking hilft beim Finden der richtigen Lösung

DevOps sorgt für schnelle, stabile Auslieferung und Betrieb

👉 Das richtige Vorgehensmodell hängt immer vom Projekt, Team, Risiko und den Anforderungen ab.

---

Auswahlverfahren für ein Vorgehensmodell

Die Auswahl eines geeigneten Vorgehensmodells ist ein systematischer Entscheidungsprozess, bei dem Projektanforderungen, Rahmenbedingungen und Risiken analysiert und mit den Eigenschaften der Vorgehensmodelle abgeglichen werden.

1️⃣ Projektanalyse durchführen

Zuerst wird das Projekt inhaltlich und organisatorisch analysiert:

Projektgröße und -dauer

Komplexität des Systems

Kritikalität (z. B. Sicherheitsanforderungen)

Stabilität der Anforderungen

Technologische Unsicherheit

Budget und Zeitrahmen

➡ Ziel: Verstehen, was für ein Projekt umgesetzt wird.

2️⃣ Stakeholder & Umfeld analysieren

Im nächsten Schritt werden menschenbezogene Faktoren betrachtet:

Erfahrung des Teams

Teamgröße

Verfügbarkeit des Auftraggebers/Kunden

Kommunikationsstruktur

Organisationskultur (formal vs. flexibel)

➡ Ziel: Klären, wie gut Zusammenarbeit und Selbstorganisation möglich sind.

3️⃣ Anforderungen an das Vorgehensmodell definieren

Auf Basis der Analyse werden Auswahlkriterien festgelegt, z. B.:

Hoher Dokumentationsbedarf?

Schnelles Feedback notwendig?

Häufige Änderungen zu erwarten?

Hohe Qualitäts- oder Sicherheitsanforderungen?

Kurze Release-Zyklen?

➡ Ziel: Anforderungen an das passende VM festlegen.

4️⃣ Vorgehensmodelle vergleichen

Nun werden verschiedene Vorgehensmodelle anhand der Kriterien verglichen:

Kriterium	Klassisch	Agil	Hybrid
Flexibilität	niedrig	hoch	mittel
Dokumentation	hoch	gering	mittel
Planungssicherheit	hoch	gering	mittel
Änderbarkeit	gering	hoch	mittel

➡ Modelle, die nicht passen, werden ausgeschlossen.

5️⃣ Risikoanalyse durchführen

Besonders wichtig ist die Betrachtung von Risiken:

Technische Risiken

Terminrisiken

Kommunikationsrisiken

Abhängigkeitsrisiken

➡ Bei hohen Risiken eignen sich z. B. Spiralmodell oder iterative/agile Ansätze.

6️⃣ Entscheidung treffen

Basierend auf allen Erkenntnissen wird ein Vorgehensmodell ausgewählt:

Ein einzelnes Modell (z. B. Scrum)

Kombination mehrerer Modelle (z. B. Scrum + DevOps)

Die Entscheidung wird begründet und dokumentiert.

7️⃣ Anpassung & Feinplanung

Das gewählte Vorgehensmodell wird an das Projekt angepasst:

Rollen definieren

Artefakte festlegen

Iterationslängen bestimmen

Tools auswählen

➡ Vorgehensmodelle sind Rahmenwerke, keine starren Regeln.

8️⃣ Überprüfung & Nachsteuerung

Während des Projekts wird regelmäßig überprüft:

Passt das Vorgehen noch?

Gibt es Engpässe oder Probleme?

➡ Falls nötig: Wechsel oder Anpassung des Model