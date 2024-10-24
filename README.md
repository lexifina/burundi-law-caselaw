# Burundi: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Burundi's case law, which global-law reads at `burundi/national/caselaw/`.

Decisions of Burundi's courts and of the international courts that judge its cases, one file and one commit per decision, in decision-date order, each commit dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `cour-constitutionnelle/<année>/` | Cour constitutionnelle (RCCB arrêts) | the Court's own site courconstitutionnelle.gov.bi (PDF text layer); Bulletin Officiel du Burundi (amategeko.gov.bi) |
| `cour-supreme/<année>/` | Cour suprême du Burundi | Juricaf (AHJUCAF) |
| `eacj/<année>/` | East African Court of Justice judgments and rulings in cases brought against (or by) Burundi | eacj.org (PDF text layer) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published: Juricaf's text is the version it publishes (pseudonymised by its rules); PDFs are reproduced from their text layer, uncorrected; 46 decisions published only as scans without a text layer are read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`). OCR text is checked (vocabulary of the court's typed decisions, the decision's own number where it has one, a date that fits the decision) and held when it fails; scans not yet read are held too.

Currently: 466 decisions from 1977-10-03 to 2024-10-24, 66.2% of the 704 published by these sources (Juricaf Burundi collection 25; Cour constitutionnelle arrêts (site + Bulletin Officiel); EACJ documents in Burundi cases 8; less copies of the same decision); 238 held back (protected, no text layer, or no readable date). By court folder: cour-constitutionnelle 440, cour-supreme 24, eacj 2.

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.
