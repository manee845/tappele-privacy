# Entscheide – Tappele_Privacy

Neueste zuerst (S-04). Kennung `PR-nnn` (Präfix von Manuel bestätigt, PR-001).

---

## PR-001 – Statistik-Löschfunktion auf Stand 1.2 nachgeführt
- **Datum:** 2026-12-06
- **Entscheider:** Manuel von Allmen (Auftrag «Datenschutzerklärung: Statistik-Löschfunktion auf Stand 1.2 nachführen»); Umsetzung durch Claude.
- **Entscheid:** In Abschnitt 9 (DE/EN) heisst es neu «Die Versionen 1.1 und 1.2 haben keine Funktion, mit der du die Statistik selbst löschen kannst …» (EN: «Versions 1.1 and 1.2 have no function …»). Stand-Datum 6. Dezember 2026. Sonst keine Änderung; «ab Version 1.1» (Zählbeginn, Speicherung) bleibt als historischer Fakt richtig.
- **Begründung:** Lesende Prüfung Slim 1.2.0 (Tag `1.2.0`, App-Code `f4b64d2`) gegen 1.1.0: Klasse `Stat`, ihre Speicherung und `statRestart` im Quellcode unverändert; keine neue Zeichenkette oder Funktion zum Löschen; «Neu beginnen» bleibt nur bei unlesbarer Statistik (Spezifikation v1.12, F-7/E-099). E-181 (Slim): Speicherablauf unverändert.
- **Folge:** Website (`PrivacyDe.astro`, `PrivacyEn.astro`, `datenschutzStand`) in eigenem Auftrag (W-011). Dieses Repo hat keine `CLAUDE.md` und keinen Präfix in T-04: Nicht auf einer echten Uhr geprüft.
- **Status:** beschlossen; Präfix `PR` von Manuel am 2026-12-06 bestätigt.
