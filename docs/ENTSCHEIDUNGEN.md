# Entscheide – Tappele_Privacy

Neueste zuerst (S-04). Kennung `PR-nnn` (Präfix von Manuel bestätigt, PR-001).

---

## PR-002 – Statistik-Löschfunktion auf Stand 1.3 nachgeführt
- **Datum:** 2026-12-12
- **Entscheider:** Manuel von Allmen (Auftrag aus der Website-Nachführung W-058); Umsetzung durch Claude.
- **Entscheid:** In Abschnitt 9 (DE/EN) heisst es neu «Die Versionen 1.1, 1.2 und 1.3 haben keine Funktion, mit der du die Statistik selbst löschen kannst …» (EN: «Versions 1.1, 1.2 and 1.3 have no function …»). Stand-Datum 12. Dezember 2026. Sonst keine Änderung.
- **Begründung:** Lesende Prüfung Garmin, Tag `1.3.0` gegen `1.2.0`: geändert nur die Touch-Bedienung (`Walking_DadDelegate.mc`, `Walking_DadModeDelegate.mc`) und ein Test; keine neue Zeichenkette oder Funktion zum Löschen; «Neu beginnen» bleibt nur bei unlesbarer Statistik (`Stat.restart`, Status `UNREADABLE`).
- **Folge:** Website (`PrivacyDe.astro`, `PrivacyEn.astro`, `datenschutzStand`) zieht nach (W-011). Nicht auf einer echten Uhr geprüft. Nach Manuels Ja am 2026-12-12 gepusht (`9f52484`).
- **Status:** beschlossen; von Manuel zum Push freigegeben und veröffentlicht (2026-12-12).

---

## PR-001 – Statistik-Löschfunktion auf Stand 1.2 nachgeführt
- **Datum:** 2026-12-06
- **Entscheider:** Manuel von Allmen (Auftrag «Datenschutzerklärung: Statistik-Löschfunktion auf Stand 1.2 nachführen»); Umsetzung durch Claude.
- **Entscheid:** In Abschnitt 9 (DE/EN) heisst es neu «Die Versionen 1.1 und 1.2 haben keine Funktion, mit der du die Statistik selbst löschen kannst …» (EN: «Versions 1.1 and 1.2 have no function …»). Stand-Datum 6. Dezember 2026. Sonst keine Änderung; «ab Version 1.1» (Zählbeginn, Speicherung) bleibt als historischer Fakt richtig.
- **Begründung:** Lesende Prüfung Slim 1.2.0 (Tag `1.2.0`, App-Code `f4b64d2`) gegen 1.1.0: Klasse `Stat`, ihre Speicherung und `statRestart` im Quellcode unverändert; keine neue Zeichenkette oder Funktion zum Löschen; «Neu beginnen» bleibt nur bei unlesbarer Statistik (Spezifikation v1.12, F-7/E-099). E-181 (Slim): Speicherablauf unverändert.
- **Folge:** Website (`PrivacyDe.astro`, `PrivacyEn.astro`, `datenschutzStand`) in eigenem Auftrag (W-011). Dieses Repo hat keine `CLAUDE.md` und keinen Präfix in T-04: Nicht auf einer echten Uhr geprüft.
- **Status:** beschlossen; Präfix `PR` von Manuel am 2026-12-06 bestätigt.
