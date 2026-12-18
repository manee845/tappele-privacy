
# Datenschutzerklärung – Tappele

18. Dezember 2026

[English](PRIVACY.md)

Diese Erklärung gilt für die App Tappele für Garmin-Uhren (Connect IQ), die Spaziergänge mit Kinderwagen, Babytrage und «Kind läuft selbst» aufzeichnet.

## 1. Verantwortlicher und Kontakt

Manuel von Allmen, Schweiz, ist für die hier beschriebene App und die Bearbeitung eigener Supportanfragen verantwortlich. Kontakt: [support@tappele.app](mailto:support@tappele.app).

Daten, die du dieser App oder ihrem Entwicklersupport bereitstellst, stellst du Manuel von Allmen und nicht Garmin bereit. Garmin übernimmt für diese appbezogene Verarbeitung keine Verantwortung oder Haftung; Garmins eigene Dienste und Verarbeitung sind davon getrennt.

## 2. Geltungsbereich und Zweck

Diese Erklärung betrifft Tappele auf den Garmin-Uhren, die im Store-Eintrag genannt sind. Die App zeichnet Spaziergänge auf und unterscheidet die manuell gewählten Modi Kinderwagen, Babytrage und Kind läuft selbst. Sie erfasst keine Namen, Babygewichte oder eigenen Kinderprofile.

## 3. Verarbeitung auf der Garmin-Uhr

Die App verarbeitet Zeitstempel, aktive Dauer und Distanz sowie Begleitungsmodus, Segmentreihenfolge und Segmentgrenzen. Sie zeigt verfügbare native Garmin-Aktivitätswerte an, darunter Puls, Durchschnitts-/Maximalpuls, Geschwindigkeit beziehungsweise Pace, Aufstieg und Kalorien. Die App führt keine eigene Schrittzählung durch. Nicht jeder Wert ist auf jedem Gerät oder bei jeder Aktivität verfügbar.

## 4. Standort-, Aktivitäts- und Sensordaten

Ausserhalb der Recovery-Ansicht aktiviert die App beim Öffnen kontinuierliche Standortereignisse, also bereits vor dem manuellen Aktivitätsstart. Die native Walking-Aufzeichnung beginnt nach manuellem Start; ein GPS-Fix ist empfohlen, aber keine Startvoraussetzung. Bei fehlendem oder schlechtem Empfang können Strecken- und Distanzdaten unvollständig sein. Standortereignisse können in Pause und Abschlussübersicht weiterlaufen und werden beim erfolgreichen Abschluss beziehungsweise Appende deaktiviert. Garmin übernimmt die native Strecken-/Sensoraufzeichnung; diese kann zusätzliche Geräte-, Profil- und Fitnessmetadaten enthalten, die unsere App nicht selbst abfragt.

## 5. Eigene FIT-Developer-Felder

Die App ergänzt die native FIT-Aktivität um technische Felder zur Segmenthistorie, Modusfolge, UTC-Zeitbasis, aktiven Dauer, Distanz und Datenqualität sowie Modussummen. Hinzu kommen sechs für die Zusammenfassung konfigurierte Kennzahlen: aktive Dauer und Distanz für Kinderwagen, Babytrage und Kind läuft selbst. Insgesamt sind zwölf SESSION-Felder und vier RECORD-Felder definiert, davon zehn technische Beiträge mit dem Label «Tappele intern». Diese technischen Daten bleiben Bestandteil der FIT-Datei. Die sechs Kennzahlen erscheinen in Garmin Connect. In Garmin Connect Mobile (iOS) können die technischen Zeilen zusätzlich sichtbar sein, obwohl sie nicht zur Anzeige vorgesehen sind; sie enthalten Zahlenwerte wie Segmentzahl, Zeit- und Distanzsummen und eine Zeitbasis, keine Namen. Ab Version 1.5 schreibt die App die sechs Summenwerte in einem Anzeigeformat: aktive Zeit als Text (mm:ss oder hh:mm:ss) und Distanz in Kilometern. Der Inhalt ist unverändert; Aktivitäten früherer Versionen behalten ihre Werte in Sekunden und Metern.

## 6. Lokale Speicherung und Recovery

Im App-Speicher liegen zwei abwechselnd geschriebene, zurückgelesene und integritätsgeprüfte Checkpoints. Sie enthalten unter anderem eine lokale Aktivitätskennung, Revision, Zeitstempel, Zustands-/Speicherstatus, Segmenthistorie, Zähler und Modussummen. Sie enthalten keine vollständige GPS-Rohroute und keine Pulshistorie. Zusätzlich werden der zuletzt gewählte Modus und technische Aktivitätszähler gespeichert. Die SHA-256-Integritätsprüfung ist keine Verschlüsselung. Recovery zeigt einen lokalen Teilstand; sie setzt die ursprüngliche native Aufzeichnung nicht fort und exportiert daraus keine FIT-Datei.

Ab Version 1.1 speichert die App zusätzlich eine Statistik im App-Speicher. Sie enthält den Beginn der Zählung und, insgesamt seit Beginn und je Tag, die Anzahl deiner Spaziergänge, ausserdem aktive Zeit und Distanz je Begleitart. Vom zuletzt gezählten Spaziergang speichert sie ausserdem die lokale Aktivitätskennung, Datum und Startzeit, aktive Zeit und Distanz (auch je Begleitart) und, soweit bekannt, die Gesamtzeit mit Pausen. Hinzu kommen technische Zähler, auch für nicht gezählte Spaziergänge. Die Statistik enthält keinen Standort, keine GPS-Strecke, keine Namen und keine Puls- oder Kalorienwerte. Sie bleibt auf der Uhr; die App überträgt sie weder an den Entwickler noch an andere Dienste. Gezählt werden nur Spaziergänge, deren Speichern bestätigt ist, frühestens ab dem ersten Start von Version 1.1; frühere Spaziergänge werden nicht nachgetragen. Auch die Statistik wird abwechselnd in zwei Speicherplätze geschrieben, zurückgelesen und auf Integrität geprüft.

## 7. Garmin Connect und Weitergabe

Bei Verwendung der Garmin-Synchronisierung können gespeicherte FIT-Aktivitäten einschliesslich GPS-Strecke, nativer Sensor-/Metadaten und unserer Developer-Felder an Garmin Connect gelangen. Garmin-Konto-, Synchronisations-, Freigabe- und weitere Garmin-Funktionen unterliegen Garmins eigenständiger Verarbeitung und Einstellungen. Ein lokaler Speichervorgang bestätigt keine Synchronisierung. Hinweise dazu: [Garmin Connect Datenschutz](https://www.garmin.com/privacy/connect/). Unsere lokale Checkpoint-Löschung löscht keine Garmin-Connect-Aktivität.

Zusammen mit einer GPS-Strecke können Zeitpunkt und Modus der Begleitungssegmente familiäre Routinen erkennen lassen.

## 8. Eigene Server, Konten und Diagnose

Die geprüfte App enthält keine eigene HTTP-Übertragung, keinen eigenen Cloudserver, keine Werbe-/Tracking- oder externen Analysedienste und verlangt kein separates Tappele-Konto. Sie versendet Aktivitäten nicht selbst an den Entwickler. Die Berechtigungen sind Fit (native Aufzeichnung), FitContributor (zusätzliche FIT-Felder) und Positioning (Standortereignisse). Appseitige Diagnose verwendet feste, datenarme Status-/Fehlermeldungen ohne Segment- oder Standortdumps. Historische Logs und von Garmin erzeugte Systemprotokolle werden dadurch nicht rückwirkend gelöscht.

## 9. Speicherdauer und Löschmöglichkeiten

Es gibt keine feste zeitliche Ablaufregel für lokale Checkpoints. Nach eindeutig bestätigtem nativem Speichern und einem verifizierten Abschlussnachweis versucht die App, beide Checkpoints mit Rücklesekontrolle zu löschen. Bei Unsicherheit, Unterbrechungen oder Löschfehlern können Daten ganz oder teilweise verbleiben. Ein ausdrücklich bestätigtes Verwerfen veranlasst die Löschung der zugehörigen lokalen Checkpoints und prüft deren Abwesenheit durch Rücklesen. Eine vorhandene native Aufzeichnung muss zuvor erfolgreich verworfen werden. Verwerfen in Recovery betrifft nur die lokalen Checkpoints. Bei Fehlern können Daten ganz oder teilweise verbleiben; vollständige Löschung wird erst nach Verifikation gemeldet. «Später/Schliessen» in Recovery erhält vorhandene Daten. Modusvorwahl und Zähler bleiben bei Checkpoint-Löschung bestehen. Gespeicherte FIT-Aktivitäten und synchronisierte Daten verwaltest du über Garmin. Für Deinstallation, Backups, Systemlogs oder physische Flashreste wird keine vollständige Löschung zugesichert.

Für die Statistik ab Version 1.1 gilt: Das Löschen von Checkpoints und das Verwerfen einer Aufzeichnung löschen sie nicht. Die Summen seit Beginn und die Angaben zum letzten Spaziergang haben keine feste Ablauffrist; die Angaben zum letzten Spaziergang werden durch jene des nächsten gezählten ersetzt. Tageswerte, die älter sind als die laufende und die beiden vorangehenden Wochen, werden erst entfernt, wenn ein weiterer Spaziergang gezählt wird. Ersetzte oder entfernte Angaben können im zweiten Speicherplatz noch bis zu einem späteren Schreibvorgang vorhanden sein. Die Versionen 1.1, 1.2, 1.3, 1.4 und 1.5 haben keine Funktion, mit der du die Statistik selbst löschen kannst; nur wenn sie nicht mehr lesbar ist, bietet die App an, sie nach deiner Bestätigung zu löschen und neu zu beginnen. Das Löschen einer Aktivität in Garmin Connect ändert die Statistik auf der Uhr nicht.

## 10. Support per E-Mail

Bei Kontaktaufnahme bearbeitet Manuel von Allmen Absenderangaben, Nachricht und freiwillige Anhänge im Postfach support@tappele.app zur Beantwortung der Anfrage. Das Postfach wird von Infomaniak Network SA (Genf, Schweiz) betrieben. Nur Manuel hat Zugang zum Supportpostfach. Bitte sende keine unnötigen Standort-, Gesundheits-, Kinder- oder FIT-Daten. Nachrichten bleiben so lange wie erforderlich gespeichert; das Postfach wird mindestens alle sechs Monate geprüft und nicht mehr benötigte Nachrichten werden gelöscht, sofern kein berechtigter Aufbewahrungsgrund besteht. Siehe [Infomaniak-Datenschutzerklärung](https://www.infomaniak.com/en/legal/confidentiality-policy) (englisch).

## 11. Hosting dieser Erklärung

Diese Erklärung wird als Dateien im öffentlichen GitHub-Repository manee845/tappele-privacy bereitgestellt. Beim Abruf seiner Webseite verarbeitet GitHub Verbindungs- und Nutzungsdaten, darunter IP-Adressen. Anbieter sind GitHub B.V. (Niederlande) beziehungsweise GitHub, Inc. (USA); eine Verarbeitung in den USA und weiteren Ländern ist möglich. Wir ergänzen die Erklärungsdateien nicht um Analyse-Skripte, externe Schriftarten oder Medien. GitHubs Webseitenfunktionen, Cookies, Aufbewahrung und eigenständige Verarbeitung beschreibt die [GitHub-Datenschutzerklärung](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). GitHub beschreibt für internationale Übermittlungen Standardvertragsklauseln und seine Teilnahme am Swiss–US Data Privacy Framework; der anwendbare Mechanismus richtet sich nach der jeweiligen Übermittlung.

## 12. Rechte und Kontaktweg

Für Auskunft über durch uns bearbeitete Personendaten sowie gesetzlich vorgesehene Berichtigung, Löschung, Herausgabe/Übertragung oder Einwendungen kannst du dich an [support@tappele.app](mailto:support@tappele.app) wenden. Soweit eine Verarbeitung auf Einwilligung beruht, kannst du sie für die Zukunft widerrufen. Wir prüfen Anfragen nach anwendbarem Recht und können zur Vermeidung unbefugter Auskunft eine geeignete Identifikation verlangen. Der Entwickler hat durch die App keinen Zugriff auf dein gesamtes Garmin-Konto. Anfragen zu Garmins eigenständiger Verarbeitung richtest du an Garmin. Du kannst dich auch an die zuständige Datenschutzaufsicht wenden, in der Schweiz den [EDÖB](https://www.edoeb.admin.ch/de); befindest du dich in der EU oder im EWR, kannst du dich an die Datenschutzaufsicht deines Wohn- oder Aufenthaltsorts wenden. Die Erklärung orientiert sich am schweizerischen Datenschutzgesetz und berücksichtigt für Nutzerinnen und Nutzer in der EU und im EWR die Datenschutz-Grundverordnung; sie ist keine Rechtsberatung und keine Zusicherung der Rechtskonformität.

## 13. Änderungen und Stand

Diese Erklärung wird bei wesentlichen Änderungen der beschriebenen Verarbeitung angepasst. Stand: 18. Dezember 2026. Die jeweils aktuelle deutsche und englische Fassung findest du in diesem Verzeichnis.
