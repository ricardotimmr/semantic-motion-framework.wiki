<html><head></head><body><h1>Semantic Motion Framework — Wiki</h1>
<blockquote>
<p>Bachelorarbeit · Ricardo Timm · TH Köln · Betreuer: Prof. Christian Noss · 2026</p>
</blockquote>
<p>Dieses Wiki dokumentiert den gesamten Arbeitsprozess: Theorie, Framework-Entwicklung, Prototyp und alle Entscheidungen dazwischen.</p>
<hr>
<h2>Inhalt</h2>
<ul>
<li><a href="https://claude.ai/chat/e4797397-a135-45fc-9b8b-c2078a1d2249#projekt%C3%BCbersicht">Projektübersicht</a></li>
<li><a href="https://claude.ai/chat/e4797397-a135-45fc-9b8b-c2078a1d2249#repo-struktur">Repo-Struktur</a></li>
<li><a href="https://claude.ai/chat/e4797397-a135-45fc-9b8b-c2078a1d2249#theorie--grundlagen">Theorie &amp; Grundlagen</a></li>
<li><a href="https://claude.ai/chat/e4797397-a135-45fc-9b8b-c2078a1d2249#framework">Framework</a></li>
<li><a href="https://claude.ai/chat/e4797397-a135-45fc-9b8b-c2078a1d2249#prototyp-semantic-motion-editor">Prototyp: Semantic Motion Editor</a></li>
</ul>
<hr>
<h2>Projektübersicht</h2>
<p><strong>Thema:</strong> Semantic Motion in User Interfaces — Bedeutungstransport durch animierte UI-Zustände</p>
<p>Animationen in modernen User Interfaces werden überwiegend intuitiv oder rein ästhetisch eingesetzt. Große Design-Systeme (Material Design 3, Apple HIG, IBM Carbon, Fluent) beschreiben <em>welche</em> Animationen verwendet werden sollen, liefern aber keine theoretisch begründete Antwort darauf, <em>warum</em> eine bestimmte Bewegung eine bestimmte Bedeutung transportiert.</p>
<p><strong>Ziel</strong> ist die Entwicklung eines theorie-gestützten Frameworks, das UI-Animationen nach ihrer semantischen Bedeutung klassifiziert — und ein interaktiver Prototyp (der <em>Semantic Motion Editor</em>), der dieses Framework erfahrbar macht.</p>

  |  
-- | --
Typ | Framework + Tool
Stack | React, TypeScript, Framer Motion
Theoriebasis | Semiotik, Wahrnehmungspsychologie, Motion Design
Abschluss (geplant) | 2026


<p>Kern ist die <strong>Mapping-Datenbank</strong>: eine strukturierte Tabelle, die Animationsparameter (Easing, Dauer, Richtung, Intensität) den Bedeutungsdimensionen zuordnet.</p>
<p>→ Detailseite: <em>Framework: Mapping-Datenbank</em> (folgt)</p>
<hr>
<h2>Prototyp: Semantic Motion Editor</h2>
<p>Ein browserbasiertes Tool, das das Framework direkt implementiert und interaktiv erfahrbar macht.</p>
<p><strong>Funktionen:</strong></p>
<ol>
<li>UI-Komponente wählen (Button, Toggle, Toast, Modal)</li>
<li>Motion-Pattern aus der Mapping-Datenbank auswählen</li>
<li>Animation in Echtzeit mit semantischer Begründung erleben</li>
<li>Code exportieren — als Framer Motion oder CSS</li>
</ol>
<p><strong>Technischer Aufbau:</strong></p>
<ul>
<li>React + Vite + TypeScript</li>
<li>Framer Motion für Animationen</li>
<li>Mapping-Datenbank als strukturiertes TS-Objekt</li>
</ul>
<p>→ Detailseite: <em>Prototyp: Aufbau &amp; Entscheidungen</em> (folgt)</p>
<hr>
<hr>
<p><em>Zuletzt aktualisiert: März 2026</em></p></body></html># Semantic Motion Framework — Wiki

> Bachelorarbeit · Ricardo Timm · TH Köln · Betreuer: Prof. Christian Noss · 2026

Dieses Wiki dokumentiert den gesamten Arbeitsprozess: Theorie, Framework-Entwicklung, Prototyp und alle Entscheidungen dazwischen.

---

## Inhalt

- [[Projektübersicht](https://claude.ai/chat/e4797397-a135-45fc-9b8b-c2078a1d2249#projekt%C3%BCbersicht)](#projektübersicht)
- [[Repo-Struktur](https://claude.ai/chat/e4797397-a135-45fc-9b8b-c2078a1d2249#repo-struktur)](#repo-struktur)
- [[Theorie & Grundlagen](https://claude.ai/chat/e4797397-a135-45fc-9b8b-c2078a1d2249#theorie--grundlagen)](#theorie--grundlagen)
- [[Framework](https://claude.ai/chat/e4797397-a135-45fc-9b8b-c2078a1d2249#framework)](#framework)
- [[Prototyp: Semantic Motion Editor](https://claude.ai/chat/e4797397-a135-45fc-9b8b-c2078a1d2249#prototyp-semantic-motion-editor)](#prototyp-semantic-motion-editor)

---

## Projektübersicht

**Thema:** Semantic Motion in User Interfaces — Bedeutungstransport durch animierte UI-Zustände

Animationen in modernen User Interfaces werden überwiegend intuitiv oder rein ästhetisch eingesetzt. Große Design-Systeme (Material Design 3, Apple HIG, IBM Carbon, Fluent) beschreiben *welche* Animationen verwendet werden sollen, liefern aber keine theoretisch begründete Antwort darauf, *warum* eine bestimmte Bewegung eine bestimmte Bedeutung transportiert.

**Ziel** ist die Entwicklung eines theorie-gestützten Frameworks, das UI-Animationen nach ihrer semantischen Bedeutung klassifiziert — und ein interaktiver Prototyp (der *Semantic Motion Editor*), der dieses Framework erfahrbar macht.

| | |
|---|---|
| **Typ** | Framework + Tool |
| **Stack** | React, TypeScript, Framer Motion |
| **Theoriebasis** | Semiotik, Wahrnehmungspsychologie, Motion Design |
| **Abschluss (geplant)** | 2026 |


---

## Repo-Struktur

```
semantic-motion-framework/
├── assets/       Bilder, Grafiken, Exports
├── docs/         Schriftliche Dokumentation, Recherche-Notizen
├── pocs/         Proof-of-Concepts & Experimente
├── prototyp/     Semantic Motion Editor (Hauptprototyp, React/Vite/TS)
├── thesis/       Textentwürfe, Gliederung, finale Arbeit
└── README.md
```

Jeder Ordner hat eine eigene Wiki-Seite, sobald dort relevante Inhalte entstehen.

---

## Theorie & Grundlagen

Das Framework stützt sich auf drei Theoriebereiche. Jeder wird auf einer eigenen Seite ausgearbeitet.

| Bereich | Kernkonzepte | Wiki-Seite |
|---|---|---|
| **Semiotik** | Ikon, Index, Symbol (Peirce); Signifikant / Signifikat (Saussure) | _Theorie: Semiotik_ (folgt) |
| **Wahrnehmungspsychologie** | Präattentive Verarbeitung, Direction Bias, Object Continuity | _Theorie: Wahrnehmung_ (folgt) |
| **Motion Design** | Disney-Prinzipien, Easing als semantischer Träger, Timing | _Theorie: Motion Design_ (folgt) |

**Schlüsselquellen:**
- Peirce, C. S. (1931). *Collected Papers.* Harvard University Press.
- Johnston & Thomas (1981). *The Illusion of Life.* Abbeville Press.
- Treisman & Gelade (1980). A feature-integration theory of attention. *Cognitive Psychology, 12*(1).

---

## Framework

Das Framework klassifiziert UI-Animationen entlang von **Bedeutungsdimensionen**:

| Dimension | Beschreibung |
|---|---|
| **Feedback** | Success, Error, Warning — Animationen als Systemantwort |
| **State Change** | Übergang zwischen UI-Zuständen |
| **Direction** | Vorwärts / Rückwärts — räumliche Orientierung |
| **Hierarchie / Priorität** | Welches Element hat gerade Gewicht? |
| **Aufmerksamkeit** | Lenkung des Fokus durch Bewegung |

Kern ist die **Mapping-Datenbank**: eine strukturierte Tabelle, die Animationsparameter (Easing, Dauer, Richtung, Intensität) den Bedeutungsdimensionen zuordnet.

→ Detailseite: _Framework: Mapping-Datenbank_ (folgt)

---

## Prototyp: Semantic Motion Editor

Ein browserbasiertes Tool, das das Framework direkt implementiert und interaktiv erfahrbar macht.

**Funktionen:**
1. UI-Komponente wählen (Button, Toggle, Toast, Modal)
2. Motion-Pattern aus der Mapping-Datenbank auswählen
3. Animation in Echtzeit mit semantischer Begründung erleben
4. Code exportieren — als Framer Motion oder CSS

**Technischer Aufbau:**
- React + Vite + TypeScript
- Framer Motion für Animationen
- Mapping-Datenbank als strukturiertes TS-Objekt

→ Detailseite: _Prototyp: Aufbau & Entscheidungen_ (folgt)

---

---

_Zuletzt aktualisiert: März 2026_