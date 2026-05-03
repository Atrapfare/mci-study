# MCI Reaction Time Study

Single-Page-App für die Aufgabe B von Übungsblatt 02 (MCI SS 2026).

## Struktur

```
.
├── index.html         ← die komplette Studie (Phase 0–5)
├── images/            ← Speisebilder für A.3
│   ├── de/de_01..10
│   ├── vs/vs_01..10
│   └── es/es_01..10
└── README.md
```

## Lokal testen

Doppelklick auf `index.html` reicht. Die App lädt alles aus `./images/`
relativ. Es wird kein Server benötigt – alles läuft clientseitig.

## Online deployen (GitHub Pages)

1. Repo auf GitHub anlegen, Inhalte pushen.
2. Repo → **Settings → Pages → Source: Deploy from a branch → main / root**.
3. Nach 30–60 Sekunden ist die Studie unter
   `https://<dein-username>.github.io/<reponame>/` erreichbar.

## Phasen

1. **Welcome** – Einstieg, Hinweise.
2. **Demografie** – Matrikelnummer, Alter, Geschlecht, Händigkeit,
   Sehhilfe, Studiengang, Spielerfahrung, Eingabegerät, Einverständnis.
3. **A.1 Simple Reaction Time** – 30 Trials, Rechteck blendet ein.
4. **A.2 Decision Reaction Time** – 30 Trials, Kreis vs. Dreieck.
5. **A.3 Complex Stimuli** – 30 Trials, Speisen aus DE/VN/ES.
6. **Done** – Download der Ergebnisdatei (`mci_study_<matrikel>_<timestamp>.txt`).

Es wird nichts an einen Server gesendet. Die Teilnehmer schicken die
heruntergeladene `.txt`-Datei manuell per Ilias-Forum an die Gruppe.
