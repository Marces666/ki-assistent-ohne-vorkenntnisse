# Eigener KI-Assistent ohne Computer-Erfahrung

Eine Schritt-für-Schritt-Anleitung, wie du mit **Claude Code** einen persönlichen Assistenten einrichtest – auch wenn du
bisher kaum mit dem Computer gearbeitet hast.

Die Anleitung beruht auf meiner eigenen Erfahrung mit «JARVIS», meinem persönlichen Assistenten unter Windows. Ich habe
selbst wenig Computer-Erfahrung. Hier steht, was bei mir funktioniert hat – und welche Fehler du dir sparen kannst.

> **Ehrlich vorweg:** Claude Code braucht ein kostenpflichtiges Claude-Abo. Die aktuellen Preise stehen auf
> <https://claude.com/pricing>. Diese Anleitung selbst ist gratis.

---

## Inhalt

1. [Was ein persönlicher Assistent kann – und was nicht](#1-was-ein-persönlicher-assistent-kann--und-was-nicht)
2. [Claude Code installieren](#2-claude-code-installieren)
3. [Einen Arbeitsordner anlegen](#3-einen-arbeitsordner-anlegen)
4. [Dem Assistenten deine Regeln geben (CLAUDE.md)](#4-dem-assistenten-deine-regeln-geben-claudemd)
5. [Ein Ordner pro Projekt – mit Fortschrittsliste](#5-ein-ordner-pro-projekt--mit-fortschrittsliste)
6. [Sicherheit: Passwörter, Freigaben, Sicherungen](#6-sicherheit-passwörter-freigaben-sicherungen)
7. [So sprichst du mit deinem Assistenten](#7-so-sprichst-du-mit-deinem-assistenten)
8. [Meine wichtigsten Lehren](#8-meine-wichtigsten-lehren)

Vorlage zum Kopieren: [vorlagen/CLAUDE.md](vorlagen/CLAUDE.md)

---

## 1. Was ein persönlicher Assistent kann – und was nicht

**Was gut geht:**

- Texte schreiben und überarbeiten (Briefe, Webseiten, Anleitungen)
- Dateien auf deinem Computer ordnen, suchen und zusammenfassen
- Kleine Programme und Webseiten bauen und Fehler darin suchen
- Sich an deine Regeln halten, die du einmal aufschreibst
- Dir Schritt für Schritt erklären, wo du klicken musst

**Was du selbst machen solltest:**

- Dich bei Diensten anmelden und Passwörter eingeben
- Geld ausgeben, bezahlen, Verträge abschliessen
- Endgültig entscheiden, ob etwas verschickt oder veröffentlicht wird

Ein KI-Assistent macht Fehler. Er klingt dabei oft sehr überzeugt. Prüfe wichtige Ergebnisse immer selbst.

---

## 2. Claude Code installieren

Der einfachste Weg für Einsteiger ist die **Claude-App für den Computer**. Darin gibt es einen Bereich «Code» – das ist
Claude Code, ohne dass du eine schwarze Kommandozeile bedienen musst.

1. Öffne im Internet <https://claude.com/download>.
2. Lade die App für dein Betriebssystem herunter (Windows oder Mac).
3. Öffne die heruntergeladene Datei mit einem Doppelklick und folge den Schritten.
4. Starte die App und melde dich mit deinem Claude-Konto an. **Das Passwort gibst du selbst ein.**
5. Wähle oben den Bereich **«Code»**.

> Hinweis: Die Knöpfe und Namen in der App ändern sich manchmal. Wenn etwas anders aussieht, frag Claude direkt:
> «Wo finde ich …?»

---

## 3. Einen Arbeitsordner anlegen

Claude Code arbeitet immer in einem **Ordner** auf deinem Computer. Lege dafür einen eigenen Ordner an, nicht den
Desktop.

1. Öffne den Datei-Explorer (Windows: Taste mit dem Windows-Zeichen + E).
2. Klicke links auf «Dokumente» (oder auf ein anderes Laufwerk).
3. Rechtsklick in eine leere Stelle → **Neu** → **Ordner**.
4. Nenne ihn zum Beispiel `Mein-Assistent`.
5. In der Claude-App: Wähle beim Start einer neuen Sitzung diesen Ordner aus.

**Tipp aus meiner Erfahrung:** Lege fertige Ergebnisse nie auf den Desktop. Mit der Zeit wird er unübersichtlich und
Dateien gehen verloren. Ein fester Ordner für Ergebnisse (z. B. `Ergebnisse`) hält Ordnung.

---

## 4. Dem Assistenten deine Regeln geben (CLAUDE.md)

Das ist der wichtigste Schritt. Claude Code liest beim Start jeder Sitzung eine Datei namens **`CLAUDE.md`**. Was darin
steht, gilt für die ganze Sitzung. So musst du nicht jedes Mal alles neu erklären.

Es gibt zwei Orte:

| Ort | Gilt für |
| --- | --- |
| In deinem Benutzerordner unter `.claude\CLAUDE.md` | alle Projekte |
| Im Projektordner als `CLAUDE.md` | nur dieses Projekt |

**So legst du sie an – am einfachsten lässt du es Claude machen:**

1. Öffne in der Claude-App eine Sitzung in deinem Arbeitsordner.
2. Schreibe: «Lege mir eine CLAUDE.md mit diesen Regeln an:» und füge die Vorlage aus
   [vorlagen/CLAUDE.md](vorlagen/CLAUDE.md) ein.
3. Passe die Regeln an dich an: Sprache, wie viel Erfahrung du hast, was nie passieren darf.

**Gute Regeln sind kurz und klar.** Beispiele aus meiner eigenen Datei:

- «Immer auf Deutsch antworten, Schweizer Schreibweise (ss statt ß).»
- «Ich habe wenig Computer-Erfahrung: Schritt für Schritt erklären, genau sagen, wo ich klicken muss.»
- «Nichts verschicken, kaufen oder löschen ohne mein ausdrückliches Ja.»
- «Zuerst prüfen und mir einfach erklären, erst dann umsetzen.»
- «Ehrlich sagen, was nicht geht oder nicht getestet ist.»

Wenn du merkst, dass Claude etwas immer wieder falsch macht: Schreib eine neue Regel dazu – mit Datum. So siehst du
später, seit wann sie gilt.

---

## 5. Ein Ordner pro Projekt – mit Fortschrittsliste

Sobald du mehrere Vorhaben hast (zum Beispiel eine Webseite, ein Buch, eine Steuererklärung), gib **jedem Projekt einen
eigenen Ordner**. In jeden Ordner kommen zwei Dateien:

- **`CLAUDE.md`** – die Regeln für dieses Projekt (Ziel, Besonderheiten, was nie geändert werden darf)
- **`FORTSCHRITT.md`** – was erledigt ist, was offen ist, welche Entscheidungen gefallen sind

Schreibe in deine allgemeine `CLAUDE.md`:

> «Vor der Arbeit an einem Projekt: in seinen Ordner wechseln, dessen CLAUDE.md und FORTSCHRITT.md lesen.
> Nach der Arbeit FORTSCHRITT.md nachführen.»

**Warum das wichtig ist:** Claude vergisst zwischen zwei Sitzungen alles, was nicht in einer Datei steht. Die
Fortschrittsliste ist das Gedächtnis. Bei mir hat das am meisten Ärger erspart – vorher habe ich vieles mehrmals
erklärt.

---

## 6. Sicherheit: Passwörter, Freigaben, Sicherungen

**Passwörter und Schlüssel**

- Gib Claude nie ein Passwort in den Chat.
- Schreibe Passwörter und API-Schlüssel nie in eine Textdatei im Projektordner.
- Unter Windows gibt es die **Windows-Anmeldeinformationsverwaltung** (Systemsteuerung → Anmeldeinformationsverwaltung).
  Dort sind Schlüssel sicherer aufgehoben als in Dateien. Lass dir von Claude erklären, wie ein Programm sie dort
  ausliest.

**Freigaben**

- Claude Code fragt vor vielen Aktionen nach, ob es sie ausführen darf. Lies die Frage, bevor du «Erlauben» klickst.
- Wenn du nicht verstehst, was ein Befehl macht: Klicke nicht auf «Erlauben», sondern frag zuerst «Was macht das?».

**Sicherungen**

- Bevor Claude eine bestehende Datei ändert, soll es eine Sicherung anlegen. Schreib das als Regel in die `CLAUDE.md`.
- Für Projekte mit vielen Dateien lohnt sich **Git** (eine Art Zeitmaschine für Ordner). Bitte Claude: «Richte für
  diesen Ordner Git ein und erkläre mir, wie ich einen alten Stand zurückhole.»
- Mach regelmässig eine Kopie deiner wichtigen Ordner auf eine externe Festplatte.

**Erweiterungen aus dem Internet**

Für Claude Code gibt es Erweiterungen (Skills, Plugins). Installiere nur, was du verstehst und was aus einer
vertrauenswürdigen Quelle kommt. Lass Claude vorher erklären, was die Erweiterung darf.

---

## 7. So sprichst du mit deinem Assistenten

**Klar sagen, was du willst – und was nicht:**

> «Schreib mir einen Entwurf für einen Brief an meine Vermieterin wegen der Heizung. Nicht abschicken, nur zeigen.»

**Zuerst prüfen lassen, dann umsetzen:**

> «Schau dir meine Webseite an und mach mir eine Liste: was ist gut, was fehlt, was würdest du ändern. Noch nichts
> ändern.»

**Nachfragen, wenn du etwas nicht verstehst:**

> «Erklär mir das nochmals einfacher, ich bin kein Computerprofi.»

**Ehrlichkeit einfordern:**

> «Hast du das wirklich getestet? Was hast du nicht geprüft?»

---

## 8. Meine wichtigsten Lehren

1. **Klein anfangen.** Ein Ordner, eine `CLAUDE.md`, eine Aufgabe. Erst wenn das läuft, das Nächste.
2. **Alles Wichtige aufschreiben.** Was nicht in einer Datei steht, ist in der nächsten Sitzung vergessen.
3. **Nie blind «Ja» klicken.** Vor allem nicht bei Löschen, Senden, Bezahlen oder Veröffentlichen.
4. **Der Computer setzt Grenzen.** Mit wenig Arbeitsspeicher (bei mir 8 GB) werden aufwendige Programme langsam. Lieber
   einfache Lösungen.
5. **Nur eine Sitzung pro Projekt gleichzeitig.** Arbeiten zwei Sitzungen an denselben Dateien, überschreiben sie sich
   gegenseitig.
6. **Ergebnisse prüfen.** Claude ist sehr hilfreich, aber keine Fachperson für Recht, Steuern oder Gesundheit. Bei
   solchen Fragen eine Fachperson fragen.

---

## Lizenz

Diese Anleitung steht unter der Lizenz [CC BY 4.0](LICENSE): Du darfst sie frei teilen und anpassen, wenn du die Quelle
nennst.

«Claude» und «Claude Code» sind Produkte von Anthropic. Diese Anleitung ist ein privates Projekt und steht in keiner
Verbindung zu Anthropic.
