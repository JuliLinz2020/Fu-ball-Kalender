# Wintersportkalender – geprüfter Stand 31.12.2026

Aktuell **424 Einträge**. Alle 422 bisherigen UIDs erhalten; vier bestehende VEVENT-Blöcke gezielt aktualisiert, 418 unverändert, zwei neue bestätigte Nachholrennen ergänzt. Abo-Adresse unverändert.

## Prüfung 31.12.2026

- Veröffentlichte ICS, Generator und Prüfdokumentation zuerst frisch aus main gelesen. Generator wegen der dokumentierten sekundären Dubletten-/UID-Probleme nicht blind ausgeführt. Änderungen ausschließlich gegen die veröffentlichte Datei vorgenommen.
- Alle vier offiziellen FIS-Dateien frisch abgerufen: AL/WC 87, AL/WSC 15, JP/WC 115, JP/WSC 11. Datum, Geschlecht, Disziplin, Startzeit, ausdrückliche zweite Lauf-/Durchgangszeiten und Absagehinweise geprüft. Zwei neue eindeutige alpine Wettbewerbe AL135967/AL135968, keine neue eindeutige Skisprung-Qualifikation. JP7914 bezeichnet die Tourneegesamtwertung.
- **Wengen Herren-Super-G am 14.01.2027, 12:30 MEZ** ergänzt, UID fis-AL135967@julian-wintersport. Nachholrennen für Copper Mountain 28.11.2026 laut aktuellem FIS-Eintrag. FIS-UTC 11:30 und aktuelles Lauberhorn-Veranstalterprogramm 12:30 stimmen überein. Swiss-Ski bestätigt die Ersatzveranstaltung; seine beiläufige Nennung des ursprünglichen 29.11. ist gegenüber FIS/ursprünglichem Renntermin 28.11. nicht übernommen worden.
- **Saalbach Herren-Abfahrt am 26.02.2027, 11:30 MEZ** ergänzt, UID fis-AL135968@julian-wintersport. Nachholrennen für Gröden 19.12.2026. FIS bestätigt Datum/Disziplin/Ersatzzuordnung, ÖSV bestätigt das Datum. Der FIS-Eintrag ist noch ohne Uhrzeit; die 11:30 stammen ausdrücklich aus dem aktuellen offiziellen Veranstalterprogramm auf saalbach.com/skiweltcup. Keine geschätzte Uhrzeit. Detail-Unterseite enthält einen Jahreszahl-Tippfehler „26.02.2026“; für das Datum sind FIS/ÖSV und die korrekt datierte Hauptseite maßgeblich.
- Beide abgesagten Originaltermine Copper Mountain und Gröden als CANCELLED mit bisherigen UIDs erhalten; Beschreibung um das jeweils separat eingetragene Nachholrennen ergänzt. Bestehende Absagemeldungen nicht gelöscht und nicht als zusätzliche stattgefundene Rennen dargestellt.
- Zwei nachträglich bestätigte zweite Oberstdorfer Durchgänge mit vorhandenen Kind-UIDs konkretisiert: **Damen 28.12.2026, 16:10 MEZ** (FIS JP7829), **Herren 29.12.2026, 17:50 MEZ** (FIS JP7830). Aus expliziten Round-2-Ortszeiten der FIS, keine pauschalen Intervalle und keine zweite Qualifikationsrunde. Unbestätigte Endzeiten entfernt.
- Aktuelle Tourneedaten einschließlich der bereits eingetragenen Qualifikations-/Hauptzeiten Garmisch, Innsbruck und Bischofshofen geprüft; keine belegte weitere Änderung in den gelesenen Daten. Noch nicht veröffentlichte zweite Durchgangszeiten bleiben transparente Datumsmarker. Frühere Absagen erhalten; keine neue belegte Absage festgestellt.
- Åre Herren-GS 13.03.2027 bleibt Quellenkonflikt: aktuelle FIS-Datenbank 09:30, aktuelle Veranstalterseite 10:00. Vorläufige 10:00/SOURCE-CONFLICT erhalten; zweiter Lauf 13:00.
- **IBU-Detail-API erneut gesperrt: HTTP 401 Unauthorized** bei Events und allen elf Competitions-Abfragen. Keine vollständige neue Prüfung aller 70 Biathlon-Rennstartzeiten/-status behauptet. Vollständiger erfolgreicher Abgleich vom 24.12. bleibt dokumentiert.
- Öffentliche IBU-Kalenderseite erfolgreich frisch gelesen: alle elf Veranstaltungsblöcke nach Start-/Enddatum, erstem Rennen, EventStatus und Notes unverändert gegenüber 24.12. Die vier öffentlichen Pokljuka-Rennen sind einschließlich ihrer UTC-Startzeiten und Status identisch: 02.01. Herren-Sprint 11:25 / Damen-Sprint 14:10 MEZ, 03.01. Herren-Staffel 11:35 / Damen-Staffel 14:15 MEZ. Alle Biathlon-UIDs unverändert. Die übrigen 66 Rennstartzeiten/-status heute nicht vollständig erneut aktuell prüfbar.
- Vor Veröffentlichung geprüft: 424 eindeutige UIDs, alle 422 bisherigen erhalten; ausschließlich vier alte Blöcke geändert, 418 unverändert, zwei neue. Datumsformate, Beginn/Ende, Verknüpfungen und UTF-8-Faltung der Änderungen gültig. SEQUENCE bei allen Änderungen erhöht. Keine geschätzten Endzeiten ergänzt.

Primärquellen:
- https://www.fis-ski.com/DB/services/public/icalendar-feed-fis-events.html?seasoncode=2027&sectorcode=AL&categorycode=WC (zusätzlich AL/WSC, JP/WC, JP/WSC)
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=135967
- https://www.lauberhorn.ch/rennen/
- https://www.swiss-ski.ch/ski-alpin/news/news/wengen-uebernimmt-den-abgesagten-super-g-von-copper-mountain
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=135968
- https://www.skiaustria.at/de/news/saalbach-uebernimmt-abgesagte-abfahrt-von-groeden
- https://www.saalbach.com/skiweltcup
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=7829
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=7830
- https://www.vierschanzentournee.com/en/garmisch-partenkirchen/
- https://worldcupare.com/en/info-programme/
- https://biathlonresults.com/modules/sportapi/api/Events?SeasonId=2627&Level=1
- https://biathlonresults.com/modules/sportapi/api/Competitions?EventId=BT2627SWRLCP04 (alle CP01–CP10 sowie CH__ versucht)
- https://www.biathlonworld.com/calendar

---

# Wintersportkalender – geprüfter Stand 24.12.2026

Aktuell **422 Einträge**. Alle 420 bisherigen UIDs erhalten; elf bestehende VEVENT-Blöcke gezielt aktualisiert, 409 unverändert, zwei neue Einträge (Nachholrennen samt zweitem Lauf) ergänzt. Abo-Adresse unverändert.

## Prüfung 24.12.2026

- Veröffentlichte ICS, Generator und Prüfdokumentation zuerst frisch aus main gelesen. Generator wegen der dokumentierten sekundären Dubletten-/UID-Probleme nicht blind ausgeführt. Änderungen ausschließlich gegen die veröffentlichte Datei vorgenommen.
- Alle vier offiziellen FIS-Dateien frisch abgerufen: AL/WC 85, AL/WSC 15, JP/WC 115, JP/WSC 11. Datum, Geschlecht, Disziplin, Startzeit, ausdrückliche zweite Lauf-/Durchgangszeiten und Absagehinweise in Beschreibung/Titel geprüft. Ein neuer eindeutiger Hauptbewerb: AL135937. Keine neue eindeutige Skisprung-Qualifikation. JP7914 ist eine Tourneegesamtwertung.
- Vier zusätzliche Hauptbewerbe abgesagt: **Gröden Herren-Super-G 18.12.2026 (AL131711), Gröden Herren-Abfahrt 19.12.2026 (AL131712), St. Moritz Damen-Super-G 19.12.2026 (AL131605), St. Moritz Damen-GS 20.12.2026 (AL131606)**. FIS nennt ausdrücklich Cancelled; Saslong-Veranstaltermeldungen und St.-Moritz-Veranstalter bestätigen die Absagen. Vier Haupt-UIDs und bestehende GS-Kind-UID als CANCELLED erhalten, Titel ABGESAGT. Bei Gröden letzte FIS-Planzeit nach Verzögerung 13:30 MEZ eingetragen und ausdrücklich als nicht tatsächlich erfolgter Start erläutert; unbestätigte Endzeiten entfernt.
- St. Moritz GS zweiter Lauf ebenfalls abgesagt, bestehende UID 3dbc28ec8ed67345d304c8fea4a1@julian-wintersport erhalten. Damit fünf Absageblöcke aktualisiert.
- Bestätigtes **Tremblant-Nachholrennen Kronplatz am 20.01.2027, Damen-GS: erster Lauf 10:30, zweiter Lauf 13:30 MEZ** ergänzt. Aktuelle FIS AL135937 und FISI-Meldung vom 18.12.2026 stimmen überein. Haupt-UID fis-AL135937@julian-wintersport, stabile Kind-UID aus second_run_uid. Keine geschätzten Endzeiten. Die abgesagten Originaltermine Tremblant 05.12. (Haupt- und Kind-UID) erhalten und deren Beschreibung um den bestätigten Ersatz ergänzt. Tremblant 06.12. bleibt ohne konkret bestätigten Ersatz.
- Für Gröden-Ersatzrennen nennt die aktuelle Saslong-Meldung eine geplante zusätzliche Kvitfjell-Veranstaltung, jedoch keinen eindeutig zuordenbaren konkreten Ersatztermin mit Datum/Disziplin/Startzeit. Keine neue Veranstaltung aus bloßen Kvitfjell-/Saalbach-Optionen konstruiert. Offene Ersatzzuordnung weiter beobachten.
- Nachträgliche FIS-Zeitkorrektur **Alta Badia Herren-GS am 20.12., zweiter Lauf 14:00 statt 13:30 MEZ**. Bestehende UID ef4aa93f8b5023fd69440c2cc6f7@julian-wintersport erhalten.
- Drei nachträgliche Engelberg-Zeitkorrekturen laut explizitem Round 2 loc: **Herren 19.12. 17:06 statt 17:10; Herren 20.12. 17:07 statt 17:10; Damen 20.12. 14:28 statt 14:30 MEZ**. Bestehende Kind-UIDs erhalten und alte Programm-Endzeiten entfernt, da deren Aktualität nach tatsächlicher Startverschiebung nicht bestätigt ist. Damen 19.12. weiterhin 14:15. Keine zweite Qualifikationsrunde erzeugt.
- Aktuelle offizielle Tourneevorschau und Oberstdorfer Veranstalterzeitplan erneut gelesen; vorhandene Qualifikations-/Hauptzeiten stimmen überein. Zweite Tournee-Durchgänge weiterhin nur „anschließend“, daher keine Uhrzeiten erfunden. Bereits dokumentierte frühere Absagen erhalten.
- Åre Herren-GS 13.03.2027 bleibt Quellenkonflikt: aktuelle FIS-Datenbank 09:30, aktuelle Veranstalterseite 10:00. Vorläufige 10:00/SOURCE-CONFLICT erhalten; zweiter Lauf 13:00.
- **IBU-Detail-API wieder erreichbar**: Events und sämtliche elf Competitions-Blöcke erfolgreich frisch abgerufen, keine HTTP-401-Sperre mehr in diesem Durchlauf. Alle **70 Weltcup-/WM-Rennstartzeiten** gegen die ICS nach Datum, Geschlecht und Disziplin geprüft, UTC nach Europe/Vienna umgerechnet: alle unverändert korrekt. ScheduleStatus für alle geprüft: 18 FINISHED, 52 SCHEDULED, keine neue Absage oder Verschiebung. Keine Rennresultate als Kalenderstatus missverstanden; vorhandene Biathlon-UIDs unverändert.
- Zusätzlich öffentliche IBU-Seite frisch gelesen: elf Veranstaltungsblöcke ohne Termin-/Statusänderung gegenüber 17.12.; vier Pokljuka-Rennen 02./03.01.2027 mit identischen Startzeiten. Frühere Einschränkung eines nur teilweisen IBU-Abgleichs gilt für diese Prüfung nicht mehr.
- Vor Veröffentlichung geprüft: 422 eindeutige UIDs, alle 420 bisherigen erhalten; ausschließlich elf alte Blöcke geändert, 409 unverändert, zwei neue. Datumsformate, Beginn/Ende, Verknüpfungen und UTF-8-Faltung der Änderungen gültig. SEQUENCE bei allen Änderungen erhöht. Unbekannte Zeiten bleiben unbekannt.

Primärquellen:
- https://www.fis-ski.com/DB/services/public/icalendar-feed-fis-events.html?seasoncode=2027&sectorcode=AL&categorycode=WC (zusätzlich AL/WSC, JP/WC, JP/WSC)
- https://www.saslong.org/en/news/detail/super-g-start-pushed-back-to-1-pm/
- https://www.saslong.org/en/news/detail/downhill-in-val-gardenagroeden-canceled-fog-stops-the-race/
- https://www.saslong.org/en/news/detail/plancker-on-the-cancellations-it-hurts-a-lot/
- https://www.fis-ski.com/DB/general/event-details.html?eventid=62812&sectorcode=AL
- https://www.skiweltcup-stmoritz.ch/en
- https://www.fis-ski.com/DB/general/event-details.html?eventid=62810&sectorcode=AL
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=135937
- https://www.fisi.org/kronplatz-raddoppia-sulla-erta-si-recupera-uno-dei-due-giganti-non-disputati-a-tremblant/
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=131713
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=7815 (außerdem JP7816 und JP7817)
- https://www.vierschanzentournee.com/news/grunes-licht-fur-die-jubilaumstournee/
- https://www.arena-ticket-allgaeu.de/veranstaltungen/vierschanzentournee/zeitplan.html
- https://worldcupare.com/en/info-programme/
- https://biathlonresults.com/modules/sportapi/api/Events?SeasonId=2627&Level=1
- https://biathlonresults.com/modules/sportapi/api/Competitions?EventId=BT2627SWRLCP04 (alle CP01–CP10 sowie CH__ geprüft)
- https://www.biathlonworld.com/calendar

---

# Wintersportkalender – geprüfter Stand 17.12.2026

Weiterhin **420 Einträge**. Alle 420 bestehenden UIDs erhalten; 17 vorhandene VEVENT-Blöcke gezielt aktualisiert, 403 unverändert. Keine neue eindeutige Veranstaltung gegenüber dem zuletzt veröffentlichten Stand gefunden. Abo-Adresse unverändert.

## Prüfung 17.12.2026

- Veröffentlichte ICS, Generator und vollständige Prüfdokumentation zuerst frisch aus main gelesen. Generator wegen der dokumentierten sekundären Dubletten-/UID-Probleme nicht blind ausgeführt. Änderungen ausschließlich gegen die Live-Datei vorgenommen.
- Alle vier offiziellen FIS-Dateien frisch abgerufen: AL/WC 84, AL/WSC 15, JP/WC 115, JP/WSC 11. Wettbewerbe nach Datum, Geschlecht, Disziplin und Kategorie mit dem Kalender abgeglichen; explizite Run-2-/Round-2-Zeiten separat geprüft. Keine neue eindeutige FIS-Veranstaltung oder zusätzliche Qualifikation festgestellt. JP7914 bezeichnet die Gesamtwertung der Tournee, kein zusätzliches Springen.
- Beaver Creek Damen-Abfahrt vom **12.12.2026** nachträglich auf **19:30 MEZ statt 19:00** korrigiert (FIS AL131602: 11:30 lokale Zeit = 18:30 UTC). Bestehende UID 30788b74711381acbd148d253c9b@julian-wintersport erhalten. FIS-Ergebnisseite bestätigt die lokale Startzeit.
- Val d’Isère Herren-Riesenslalom vom **12.12.2026, zweiter Lauf** nachträglich auf **13:15 MEZ statt 13:00** korrigiert (FIS AL131706). UID 61539e60dd3a01d69d193d8a9d92@julian-wintersport erhalten. Erster Lauf unverändert 10:00. Aktuelle FIS-Ergebnisseite nennt Run 2 ausdrücklich um 13:15.
- Fünf bestehende zweite Durchgänge Titisee-Neustadt mit nachträglich publizierten FIS-Zeiten konkretisiert: Herren-Team 11.12. **17:15**, Herren-Einzel 12.12. **16:45** und 13.12. **16:54**, Damen-Einzel 12.12. **13:52** und 13.12. **14:10**, jeweils MEZ. Explizite Round-2-Ortszeiten der FIS, keine pauschalen Intervalle und keine zweite Qualifikationsrunde. Bestehende Kind-UIDs erhalten.
- Acht vorhandene Qualifikationen der Vierschanzentournee anhand der aktuellen offiziellen ortsspezifischen Veranstalterseiten mit veröffentlichten Planzeiten versehen (Damen / Herren, jeweils MEZ): **Oberstdorf 28.12.2026 13:30 / 17:45; Garmisch-Partenkirchen 31.12.2026 12:15 / 16:30; Innsbruck 02.01.2027 13:30 / 17:45; Bischofshofen 05.01.2027 12:15 / 16:40.** Alle acht bestehenden fis-JP-UIDs erhalten; Datum/Geschlecht/Bewerb durch FIS bestätigt. Ältere englische Ticketmeldung mit Bischofshofen-Damen 12:30 ist durch die aktuelle ortsspezifische Seite und neuere deutsche Vorschau mit 12:15 überholt.
- Bischofshofen-Hauptbewerbe erstmals mit veröffentlichter Planzeit konkretisiert: **Damen 05.01.2027 14:15**, **Herren 06.01.2027 16:30 MEZ**. Die beiden bisherigen UIDs erhalten. Veranstalter nennt zweite Durchgänge nur „anschließend“: vorhandene zweite Durchgänge bleiben transparente Datumsmarker ohne erfundene Uhrzeit.
- Offizielle Engelberg-Programme für 18.–20.12. sowie Saslong/Gröden 17.–19.12. erneut gelesen, stimmen mit dem zuletzt korrigierten Kalender überein. Nachholabfahrt Gröden am 17.12. weiterhin 12:00 MEZ. Bereits eingetragene Absagen Beaver Creek 03.12., Tremblant 05./06.12. und Copper Mountain 28.11. durch aktuelle FIS-Absagehinweise bestätigt und erhalten. Kein weiterer bestätigter Tremblant-Ersatz in den gelesenen Daten.
- Åre Herren-GS 13.03.2027 weiterhin Quellenkonflikt: aktuelle FIS-Datenbank 09:30, aktuelle Veranstalterseite 10:00. Vorläufige 10:00/SOURCE-CONFLICT unverändert erhalten; zweiter Lauf 13:00.
- IBU-Detail-API erneut für Events und Competitions aller elf WC-/WM-Blöcke geprüft: weiterhin **HTTP 401 Unauthorized**. Öffentliche IBU-Kalenderseite erfolgreich frisch gelesen: elf Veranstaltungsblöcke verfügbar, keine neue erkennbare Blockverschiebung/-absage. Sie enthält jetzt die vier Pokljuka-Rennen vom 02./03.01.2027; alle vier Startzeiten stimmen nach UTC-Umrechnung exakt mit dem Kalender überein: 02.01. Herren-Sprint 11:25, Damen-Sprint 14:10; 03.01. Herren-Staffel 11:35, Damen-Staffel 14:15 MEZ. Biathlon-Einträge unverändert.
- Die übrigen 66 Biathlon-Rennstartzeiten/-status heute wegen der gesperrten Detail-API nicht vollständig erneut aktuell prüfbar. Der vollständige Abgleich des offiziellen IBU-Saisonführers vom 10.12. bleibt dokumentiert, wird heute nicht als neue Live-Prüfung aller 70 Rennen ausgegeben.
- Vor Veröffentlichung geprüft: unverändert 420 eindeutige UIDs, ausschließlich die 17 beabsichtigten alten Blöcke geändert; alle übrigen 403 Blöcke unverändert. Datumsformate, Beginn/Ende, Verknüpfungen sowie UTF-8-Faltung der Änderungen gültig. SEQUENCE bei allen Änderungen erhöht; unbestätigte Endzeiten entfernt. Verbleibende 103 Datumsmarker einschließlich Gesamtwertungen und unbekannter Durchgänge erhalten.

Primärquellen:
- https://www.fis-ski.com/DB/services/public/icalendar-feed-fis-events.html?seasoncode=2027&sectorcode=AL&categorycode=WC (zusätzlich AL/WSC, JP/WC, JP/WSC)
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=131602
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=131706
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=7808 (weitere geprüfte zweite Durchgänge JP7810, JP7811, JP7825, JP7826)
- https://www.vierschanzentournee.com/oberstdorf/
- https://www.vierschanzentournee.com/garmisch-partenkirchen/
- https://www.vierschanzentournee.com/innsbruck/
- https://www.vierschanzentournee.com/bischofshofen/
- https://www.vierschanzentournee.com/news/grunes-licht-fur-die-jubilaumstournee/
- https://www.weltcup-engelberg.ch/de/tickets-events/programm
- https://www.saslong.org/en/races/raceguide/
- https://worldcupare.com/en/info-programme/
- https://www.biathlonworld.com/calendar

---

# Wintersportkalender – geprüfter Stand 10.12.2026

Aktuell **420 Einträge**. Alle 418 bisherigen UIDs erhalten; 400 bestehende VEVENT-Blöcke unverändert, 18 gezielt aktualisiert und zwei bestätigte neue Termine ergänzt. Abo-Adresse unverändert.

## Prüfung 10.12.2026

- Veröffentlichte ICS, Generator und bisherige Prüfdokumentation zuerst frisch aus main gelesen. Generator nicht blind ausgeführt; die unten dokumentierten sekundären Dubletten-/UID-Probleme bestehen weiterhin.
- Alle vier offiziellen FIS-Dateien frisch gelesen: AL/WC 84, AL/WSC 15, JP/WC 115, JP/WSC 11. Datum, Bewerb, Geschlecht, Ort, Startzeiten, explizite Run-2-/Round-2-Zeiten und Absagehinweise geprüft. FIS STATUS:FREE nicht als Absageindikator verwenden; maßgeblich sind explizite Cancelled-Hinweise und Veranstalterbestätigung.
- Beaver Creek Herren-Abfahrt 03.12.2026: bestehende UID ae86d8cbda2b8b30df5b0b5bdae9@julian-wintersport als CANCELLED erhalten, Titel als abgesagt markiert. Letzte FIS-Planzeit nach Verzögerungen 21:00 MEZ; Beschreibung stellt ausdrücklich klar, dass dies keine tatsächlich erfolgte Startzeit ist. Bisherige geschätzte Endzeit entfernt.
- Offiziell bestätigtes Nachholrennen Val Gardena / Gröden am **17.12.2026, 12:00 MEZ** ergänzt: UID fis-AL135921@julian-wintersport. Neuer FIS-Eintrag und aktuelles Saslong-Programm stimmen überein. Ältere FISI-Meldung mit 11:45 ist durch die aktuellen übereinstimmenden Angaben überholt. Abgesagten Originaltermin nicht löschen; Ersatz ist separat bezeichnet. Die Rennen am 18./19.12. bleiben bereits korrekt um 12:00 eingetragen.
- Titisee-Neustadt: Damen-Qualifikation JP7824 von bisherigem Datumsmarker 12.12. auf **11.12.2026, 11:45 MEZ** verlegt, gleiche UID. Herren-Qualifikation JP7809 am **12.12., 10:00 MEZ** konkretisiert. Datum jeweils FIS, Uhrzeit aktuelles direkt abrufbares Veranstalterprogramm. Für zweite Durchgänge nennt der Veranstalter nur „anschließend“; keine Uhrzeit daraus erfunden.
- Engelberg: bestehende Qualifikationen am **18.12. Damen 12:15 / Herren 17:00 MEZ** konkretisiert. Neue zusätzliche Damen-Qualifikation am **20.12., 12:00 MEZ** ergänzt, UID fis-JP8047@julian-wintersport (neuer FIS-Eintrag plus Veranstalterprogramm). Keine zweite Qualifikationsrunde erzeugt.
- Engelberg Herren-Einzel am **20.12., 16:00 MEZ** statt unbekannter Uhrzeit. Vier vorhandene zweite Durchgänge nun durch direktes aktuelles Veranstalterprogramm bestätigt: 19.12. Damen 14:15–14:45, Herren 17:10–17:45; 20.12. Damen 14:30–15:05, Herren 17:10–17:45. Alte vorläufige Kennzeichen entfernt; Endzeiten nur übernommen, wo ausdrücklich im Programm genannt. Erste Runde Herren 20.12. laut Programm bis 16:50.
- Acht nachträglich in FIS ausdrücklich publizierte zweite Durchgangszeiten mit bestehenden Kind-UIDs nachgetragen: Ruka Herren 28.11. 17:36 und 29.11. 15:26; Hinzenbach Damen 28.11. 14:25 und 29.11. 11:11; Wisła Damen 04.12. 16:43 und 05.12. 13:38; Wisła Herren 05.12. 17:07 und 06.12. 16:47, jeweils MEZ. Aus expliziten Round-1-/Round-2-Ortszeiten und FIS-UTC abgeleitet, keine pauschale Dauer. Keine geschätzten Endzeiten.
- Bereits eingetragene Absagen Tremblant 05./06.12. sowie Copper Mountain 28.11. erhalten. Kein weiterer offiziell bestätigter Tremblant-Ersatz in den gelesenen Daten.
- Åre Herren-GS 13.03.2027 weiterhin Quellenkonflikt: aktuelle FIS-Datenbank 09:30, aktuelles Veranstalterprogramm 10:00. Vorläufige 10:00 mit SOURCE-CONFLICT unverändert; zweiter Lauf 13:00.
- IBU-Detail-API erneut für Events und alle elf Competitions-Blöcke geprüft: weiterhin **HTTP 401 Unauthorized**. Öffentliche IBU-Seite erfolgreich gelesen: alle elf Veranstaltungsblöcke ohne Termin-/Statusänderung; sechs aktuelle Rennen Le Grand-Bornand 10.–13.12. mit bestehenden Startzeiten identisch (UTC nach Europe/Vienna umgerechnet).
- Zusätzlich offizieller IBU Guide 2026/27 frisch geladen. Alle 70 WC-/WM-Plantermine abgeglichen: 68 stimmen nach Datum, Geschlecht, Disziplin und CET-Zeit exakt überein. Guide vertauscht in Hochfilzen die Herren-Verfolgung und -Staffel am 05./06.12.; aktuelle Veranstalterseite sowie IBU-Rennbericht/Startliste bestätigen die bereits korrekte Kalenderfassung (05.12. 14:30 Verfolgung, 06.12. 14:15 Staffel). Diese beiden Kalendertermine deshalb unverändert. Guide ist Planungsquelle, kein Ersatz für die gesperrte laufende Detail-API; kein vollständiger aktueller Statusabgleich aller 70 Rennen behauptet.
- Vor Veröffentlichung geprüft: 420 eindeutige UIDs, alle bisherigen erhalten, ausschließlich 18 beabsichtigte alte Blöcke geändert, zwei neue; Datumsformate, Reihenfolge von Beginn/Ende, Verknüpfungen und Faltung der geänderten Blöcke gültig. SEQUENCE der geänderten Termine erhöht. Unbekannte Zeiten bleiben transparente Datumsmarker.

Primärquellen:
- https://www.fis-ski.com/DB/services/public/icalendar-feed-fis-events.html?seasoncode=2027&sectorcode=AL&categorycode=WC (zusätzlich AL/WSC, JP/WC und JP/WSC)
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=131702
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=135921
- https://www.saslong.org/en/news/detail/a-third-world-cup-race-added-to-the-val-gardena-programme/
- https://www.weltcupskispringen.com/kaufland-fis-skisprung-weltcup-2026/zeitplan
- https://www.weltcup-engelberg.ch/de/tickets-events/programm
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=8047
- https://worldcupare.com/en/info-programme/
- https://www.biathlonworld.com/calendar
- https://downloads.ctfassets.net/cz0vl36hcq0x/1JJs1W4nZJco447YLkK9BD/8175a070533e9c9210241a24d9d499ee/IBU_Guide_2026_2027_-_BW.pdf (WSC S.83; WC S.87–105; Zeiten ausdrücklich CET)
- https://www.biathlon-hochfilzen.at/wettkampfprogramm.html
- https://www.biathlonworld.com/de/news/eric-perrot-wins-hochfilzen-26-mens-pursuit/7vyLRw1cAVXYrhOlwnOY2h
- https://www.biathlonworld.com/startlist/BT2627SWRLCP02SMPU

---

# Wintersportkalender – geprüfter Stand 03.12.2026

Aktuell **418 Einträge**, alle 417 bisherigen UIDs erhalten. Zwölf bestehende VEVENT-Blöcke aktualisiert, 405 unverändert, eine bestätigte neue Lahti-Qualifikation ergänzt. Bestehende Abo-URL unverändert.

## Prüfung 03.12.2026

- FIS AL/WC, AL/WSC, JP/WC und JP/WSC erneut vollständig abgerufen. Match nach Datum, Geschlecht, Disziplin; vorherige IDs erhalten. Zweite alpine Durchgänge anhand expliziter Run-2-Angaben kontrolliert.
- WICHTIG: FIS-ICS verwendet STATUS:FREE selbst bei abgesagten Rennen. Die Absage steht in DESCRIPTION:Cancelled und auf der FIS-Ereignisseite. Daher auch DESCRIPTION und offizielle Ereignisseite prüfen, nicht nur STATUS.
- Tremblant 05./06.12.2026: beide Damen-Riesenslaloms durch FIS explizit abgesagt. Beide Haupttermine UND ihre bestehenden zweiten Durchgänge mit STATUS:CANCELLED und Titel ABGESAGT markiert; sämtliche vier UIDs erhalten, SEQUENCE erhöht. Kein Ersatzrennen erfunden.
- Copper Mountain Herren-Super-G 28.11.2026: FIS AL131697 explizit Cancelled. Bestehenden Termin ebenfalls abgesagt markiert und letzte FIS-Planzeit 20:30 MEZ notiert; keine tatsächlich erfolgte Startzeit behauptet.
- Vier vorhandene Wisła-Qualifikationen konkretisiert: Damen 04.12. 14:15, Herren 04.12. 18:00, Damen 05.12. 11:15, Herren 06.12. 14:00, jeweils MEZ. Quelle offizieller PZN-Veranstaltungszeitplan, Datum/Bewerbsart durch FIS bestätigt. IDs fis-JP7821, fis-JP7804, fis-JP8014, fis-JP8015 jeweils @julian-wintersport erhalten. Keine unbestätigten Endzeiten.
- Zusätzliche Damen-Qualifikation Lahti am 12.02.2027 laut neuem FIS-Eintrag JP8046 ergänzt, UID fis-JP8046@julian-wintersport. Startzeit noch offen; transparenter ganztägiger Marker.
- Nachträgliche FIS-Zeitkorrekturen: Killington Damen-Slalom 29.11. erster Lauf 17:00 statt 16:30 MEZ, zweiter Lauf 20:00 statt 19:30 MEZ. Ruka Herren-Qualifikation 29.11. 13:15 statt 12:45 MEZ. Aktuelle FIS-UTC- und explizite Run-/Round-loc-Angaben verwendet; keine Intervalle geschätzt.
- Åre 13.03.2027 weiterhin Konflikt: FIS 09:30, bisheriges Veranstalterprogramm 10:00. Vorläufige 10:00 unverändert.
- IBU-Detail-API weiterhin HTTP 401 Unauthorized bei Events/Competitions. Öffentliche Seite enthält jetzt Hochfilzen: sechs Rennen 04.–06.12. mit Startzeiten erfolgreich gegen bestehenden Kalender geprüft, keine Abweichung. Keine erneute vollständige Prüfung aller 70 Biathlon-Rennstartzeiten behaupten; übrige Einträge unverändert erhalten. Elf Veranstaltungsblöcke aus öffentlicher Seitendarstellung verfügbar.
- Generator nicht ungeprüft über Live-Kalender schreiben: würde handgeprüfte Absagen und Zeitkorrekturen teilweise zurücksetzen. Alle Absagemeldungen bei zukünftigen Änderungen erhalten, solange kein offiziell bestätigter Ersatztermin für denselben Bewerb vorliegt.

Primärquellen:
- https://www.fis-ski.com/DB/general/event-details.html?eventid=62810&sectorcode=AL (beide Tremblant-Rennen ausdrücklich Cancelled)
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=131697
- https://ing.pzn.pl/skoki-narciarskie/aktualnosci/wisla-szykuje-sie-na-puchar-swiata-za-miesiac-wielkie-swieto-skokow-narciarskich
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=8046
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=131584
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=8044
- https://www.biathlonworld.com/calendar (öffentliche Wettbewerbsdaten Hochfilzen)

---

# Wintersportkalender – geprüfter Stand 26.11.2026

Aktuell **417 Einträge**. Alle 415 bisherigen UIDs erhalten; 408 bestehende VEVENT-Blöcke unverändert, sieben gezielt aktualisiert und zwei bestätigt neue Qualifikationen ergänzt. Abo-Adresse unverändert.

## Prüfung 26.11.2026

- FIS-Dateien AL/WC, AL/WSC, JP/WC und JP/WSC frisch abgerufen und nach Datum, Geschlecht, Bewerb, Uhrzeit und Status gegen aktuelle Live-Datei abgeglichen; zweite alpine Läufe anhand expliziter Run-2-Zeiten separat geprüft. Keine belegte neue Absage in diesen Daten.
- Ruka Herren-Qualifikation JP7801: von bisherigem Datumsmarker 28.11. auf **27.11.2026, 17:15 MEZ** geändert. FIS-Datum und Veranstalterprogramm stimmen überein (18:15 Ortszeit Finnland = 17:15 Europe/Vienna). UID fis-JP7801@julian-wintersport erhalten.
- Neue zusätzliche Ruka-Qualifikation JP8044 am **29.11.2026, 12:45 MEZ** (13:45 Ortszeit), bestätigt durch neue FIS-UID und Veranstalterprogramm. UID fis-JP8044@julian-wintersport.
- Hinzenbach Damen-Qualifikation JP7818 am 28.11.2026 nun mit **12:00 MEZ** statt unbekannter Uhrzeit; bestehende UID erhalten. Die Suchsnippet-Angabe 08:45 betrifft den SONNTAG, nicht den Samstag. Vollständiger offizieller Gemeindetext mit Veranstalterprogramm bestätigt Samstag 12:00 / Bewerb 13:30, Sonntag 08:45 / Bewerb 10:15.
- Neue zusätzliche Hinzenbach-Qualifikation JP8045 am **29.11.2026, 08:45 MEZ**, neue FIS-UID und offizielles veröffentlichtes Veranstalterprogramm bestätigen Datum/Start. UID fis-JP8045@julian-wintersport.
- Fünf zuvor zeitlich offene zweite Durchgänge Lillehammer nachgetragen, ausdrücklich aus Round 2 loc der aktuellen FIS-Datenbank (keine Schätzung): Mixed 20.11. 17:10; Herren 21.11. 18:17; Damen 21.11. 15:39; Herren 22.11. 17:15; Damen 22.11. 12:56, jeweils MEZ. Vorhandene Kind-UIDs erhalten und SEQUENCE erhöht; Titelzusatz Uhrzeit offen entfernt. Keine zweite Qualifikationsrunde erzeugt.
- Keine geschätzten Endzeiten ergänzt. Bei konkretisierten Uhrzeiten alte Datums-/Schätz-Endzeiten entfernt.
- IBU-Detail-API weiterhin HTTP 401 Unauthorized. Öffentliche Kalenderseite frisch gelesen; elf Veranstaltungsblöcke und sechs Kontiolahti-Startzeiten ohne Änderung. Startlistenstatus wurde inzwischen veröffentlicht (keine Rennterminänderung). Die übrigen 64 Biathlon-Rennstartzeiten heute nicht vollständig erneut überprüfbar und unverändert belassen.
- Åre 13.03.2027 bleibt wie dokumentiert vorläufig (FIS-Datenbank 09:30, Veranstalter 10:00). Keine blind erzeugte Gesamtdatei veröffentlichen; handgeprüfte Zeiten/UIDs und nachgetragene zweite Durchgänge bewahren.

Primärquellen:
- https://rukanordic.com/en/schedule/
- https://rukanordic.com/wp-content/uploads/2026/10/Schedule-Ruka-Nordic-2026.pdf
- https://www.fraham.at/Skisprung-Weltcup_der_Damen_in_Hinzenbach_erstmals_bei_freiem_Eintritt_ (vollständiger Veranstalterzeitplan, Abschnitt Programm im Überblick)
- https://www.fis-ski.com/DB/services/public/icalendar-feed-fis-events.html?seasoncode=2027&sectorcode=JP&categorycode=WC
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=7801
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=8044
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=7818
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=8045
- https://www.biathlonworld.com/calendar

---

# Wintersportkalender – geprüfter Stand 19.11.2026

Aktuell **415 Einträge**, alle 415 bisherigen UIDs erhalten. Nur ein Termin inhaltlich geändert, keine Löschung, keine zusätzliche Veranstaltung.

## Prüfung 19.11.2026

- FIS AL/WC (83 Einträge), AL/WSC (15), JP/WC (111), JP/WSC (11) frisch abgerufen. Datum, Beginn, Ort, Bewerb und Status gegen aktuelle Live-Datei und den Abruf vom 12.11. abgeglichen. Keine neuen Renntermine, Datumsverlegungen oder belegten Absagen in diesen Daten. Kontaktdatenänderungen haben keinen Einfluss auf Wettkampftermine.
- Zweite alpine Läufe ausdrücklich gegen Run 1 loc / Run 2 loc und UTC-Startzeit der FIS abgeglichen, nicht pauschal geschätzt.
- Korrektur: Damen-Slalom Killington am 29.11.2026, zweiter Lauf jetzt **19:30 MEZ statt 19:00**. FIS AL131584 nennt 13:30 lokale Zeit; Veranstalterprogramm bestätigt 1:30 p.m. in Vermont (America/New_York), entsprechend 19:30 Europe/Vienna. Bestehende UID 3ccc2e739e319f7670edb2e88480@julian-wintersport erhalten, SEQUENCE erhöht. Unbestätigte geschätzte Endzeit entfernt. Zugehörige ALPINE_SCHEDULES-second_time auf 1930 und Quellenprüfung aktualisiert.
- Lillehammer-Programm 20.–22.11. durch aktuelles norwegisches Veranstalterprogramm und FIS-Saisonvorschau bestätigt; vorhandene Startzeiten unverändert.
- Gurgl 21./22.11. jeweils Lauf 1 10:30, Lauf 2 13:30 laut offiziellem FIS-Veranstaltungsprogramm bestätigt; bereits so eingetragen.
- Åre 13.03.2027 weiterhin Quellenkonflikt: FIS-Datenbank 09:30, Veranstalterprogramm 10:00. Vorhandene 10:00 als vorläufig beibehalten.
- IBU-Detail-API liefert weiterhin HTTP 401 Unauthorized. Öffentliche IBU-Kalenderseite frisch gelesen: alle elf Veranstaltungsblöcke und die sechs Kontiolahti-Rennen ohne Zeit-/Statusänderung gegenüber 12.11. Die übrigen 64 Rennstartzeiten konnten heute nicht vollständig erneut überprüft werden und wurden unverändert belassen. Kein vollständiger 70-Rennen-Abgleich behauptet.
- Keine Startzeit oder Qualifikation erfunden. Generator weiter nicht blind über sekundäre Exportdaten veröffentlichen (siehe ältere Warnung unten).

Primärquellen:
- https://killington.com/the-killington-cup
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=131584
- https://www.wclhmr.no/program
- https://fis100.fis-ski.com/ski-jumping/news/2026-27/female-ski-jumpers-set-for-history-making-season
- https://www.fis-ski.com/DB/v2/download/competition-attachment/de501ac1-6641-4731-84cc-c4d76c56e532.pdf
- https://worldcupare.com/en/info-programme/
- https://www.biathlonworld.com/calendar

---

# Wintersportkalender – geprüfter Stand 12.11.2026

Aktuell **415 Einträge**. Alle 414 bisherigen UIDs erhalten. 410 bestehende VEVENT-Blöcke unverändert, vier aktualisiert, eine neue bestätigte Qualifikation ergänzt.

## Prüfung 12.11.2026

- FIS AL/WC, AL/WSC, JP/WC und JP/WSC frisch abgerufen und mit der aktuellen Live-Datei abgeglichen. Neue/entfernte FIS-JP-UIDs und Änderungen von Datum, Ort, Bewerb, Status mit dem Abruf 05.11. verglichen. Keine neue belegte Rennabsage in den abgerufenen FIS-Daten.
- Val d’Isère Herren-Riesenslalom 12.12.2026 und Herren-Slalom 13.12.2026: erster Lauf jetzt 10:00 MEZ statt 09:30. Aktuelles Veranstalterprogramm stimmt mit FIS-Datenbank überein; altes Infosheet überholt. Zweiter Lauf unverändert separat 13:00. Zwei bestehende UIDs erhalten; Konfliktkennzeichen entfernt. Zugehörige first_time/source_url/source_checked-Einträge in ALPINE_SCHEDULES aktualisiert.
- Lillehammer Damen-Einzelbewerb 21.11.2026 um 14:35: norwegisches Veranstalterprogramm bezeichnet den Eintrag eindeutig als „Konkurranse“, übereinstimmend mit FIS. Die englische Übersetzung „Qualification“ ist fehlerhaft. Quellenkonflikt entfernt, vorhandener Hauptbewerb bestätigt, keine zusätzliche Qualifikation erfunden.
- Sapporo Herren-Qualifikation JP7861 von 23.01. auf 22.01.2027 verschoben; UID fis-JP7861@julian-wintersport erhalten. Neue zusätzliche Qualifikation am 24.01.2027 laut FIS JP8043 ergänzt, UID fis-JP8043@julian-wintersport. Beide ohne bestätigte Uhrzeit als transparente Datumsmarker.
- Åre Herren-Riesenslalom 13.03.2027 bleibt vorläufig: Veranstalter und bisheriges Infosheet 10:00, aktuelle FIS-Datenbank 09:30. Vorhandene 10:00-Planzeit beibehalten.
- Biathlon-Detail-API meldet HTTP 401 Unauthorized bei Events und Competitions. Kein erfolgreicher vollständiger Abgleich aller 70 Rennstartzeiten behaupten. Öffentliche IBU-Kalenderseite erfolgreich als alternative Quelle gelesen: eingebettete öffentliche Seitendaten enthalten alle elf aktuellen Veranstaltungsblöcke und die sechs Kontiolahti-Wettkämpfe. Blockdaten und Kontiolahti-Startzeiten/Status stimmen mit dem zuletzt verifizierten Stand überein. Die übrigen 64 Rennstartzeiten waren heute nicht erneut vollständig verifizierbar und wurden unverändert gelassen.
- Keine Kalender-UID entfernt. Unbekannte Startzeiten bleiben unbekannt. Bestehende zweite Durchgänge unverändert.

Aktuelle Primärquellen:
- https://www.worldcup-valdisere.com/agenda/
- https://www.worldcup-valdisere.com/en/event-calendar/
- https://www.wclhmr.no/program (norwegisches Original maßgeblich)
- https://worldcupare.com/en/info-programme/
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=7861
- https://www.fis-ski.com/DB/general/results.html?sectorcode=JP&raceid=8043
- https://www.biathlonworld.com/calendar (öffentliche eventInitialState/competitionsInitialState)

---

# Wintersportkalender – geprüfter Stand 05.11.2026

Aktuell: **414 Einträge**. Alle 412 zuvor veröffentlichten UIDs erhalten; 402 bestehende VEVENT-Blöcke unverändert, 10 gezielt aktualisiert, 2 ergänzt. Abo-URL unverändert.

## Prüfung 05.11.2026

- Aktuelle offizielle FIS-ICS-Dateien für AL/WC, AL/WSC, JP/WC und JP/WSC vollständig abgerufen und gegen die vorhandenen Termine nach Datum, Geschlecht und Disziplin abgeglichen. IBU-Events und Competitions für alle 11 Blöcke erneut abgerufen: alle 70 Renntermine/Startzeiten stimmen mit dem Kalender überein. Keine neue belegte Absage festgestellt.
- Zwei zuvor fehlende Damenrennen ergänzt: Kvitfjell 12.03.2027 Abfahrt und 13.03.2027 Super-G, beide 11:00 MEZ laut FIS-Datenbank. Ersatz für Narvik, bestätigt durch FIS-Datenbank und FISI-Mitteilung vom 29.10.2026. IDs fis-AL131683@julian-wintersport und fis-AL131684@julian-wintersport; keine geschätzten Endzeiten.
- Vier alpine WM-Qualifikationen behalten ihre IDs und haben jetzt die in der aktuellen FIS-Datenbank publizierte Startzeit 09:00 MEZ: Damen-GS 10.02., Herren-GS 11.02., Damen-SL 12.02., Herren-SL 13.02.2027. IDs fis-AL131852/55/56/59@julian-wintersport.
- Vier Lillehammer-Qualifikationen mit Veranstalterstartzeiten versehen: 20.11. Damen 10:30, Herren 14:00; 22.11. Damen 10:30, Herren 14:30. FIS bestätigt Datum/Geschlecht. UIDs fis-JP7798/7796/8011/8010@julian-wintersport erhalten.
- Beaver Creek Damen-Abfahrt 12.12.2026: 19:00 MEZ jetzt konsistent zwischen FIS-Datenbank (LAST-MODIFIED 02.11.2026) und Infosheet. Konfliktmarkierung entfernt, Status CONFIRMED.
- Die drei Konflikte Val d’Isère 12./13.12.2026 und Åre 13.03.2027 bleiben vorläufig, da bisheriger Infosheet-Stand und aktuelle FIS-Datenbank abweichen.
- Lillehammer Damen 21.11.2026 14:35 als vorläufigen Quellenkonflikt markiert: FIS nennt diesen Tag Damen-Einzelweltcup, Veranstalter nennt den Programmpunkt um 14:35 Qualifikation. Vorhandene Planzeit/UID erhalten; keine zusätzliche unbestätigte Qualifikation erzeugt.
- Unbekannte zweite Durchgangszeiten weiterhin transparent ganztägig. Keine geschätzten Start-/Endzeiten ergänzt.
- Generator wegen der unten beschriebenen sekundären Quellenprobleme nicht blind ausgeführt/veröffentlicht. Neue Einträge werden unabhängig von Quell-UID-Dubletten gegen die aktuelle Live-Datei geprüft.

Zusätzliche Quellen:
- https://www.wclhmr.no/en/program
- https://www.fisi.org/coppa-del-mondo-femminile-kvitfjell-prende-il-posto-di-narvik-per-le-gare-veloci-di-marzo/
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=131683
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=131684
- https://www.fis-ski.com/DB/general/results.html?sectorcode=AL&raceid=131602

---

# Wintersportkalender – geprüfter Stand 29.10.2026

Die maßgebliche veröffentlichte Datei ist `wintersport.ics`. Abo-Adresse beibehalten. Alle bisherigen 408 UIDs wurden erhalten; vier bestätigte alpine WM-Qualifikationen wurden hinzugefügt (insgesamt 412 Einträge einschließlich separater zweiter Durchgänge).

## Bestätigte Korrekturen (Europe/Vienna)

- 04.12.2026 Beaver Creek Abfahrt Herren: 19:00 statt 19:15.
- 05.12.2026 Beaver Creek Super-G Herren: 18:30 statt 19:15.

Beide Änderungen stimmen zwischen FIS-Datenbank-ICS und FIS-Infosheet überein. Keine bestätigten Endzeiten aus vermuteter Dauer ableiten.

## Widersprüchliche offizielle Startzeiten

Die bisherigen Planzeiten wurden beibehalten, aber mit STATUS:TENTATIVE und X-JULIAN-TIME-STATUS:SOURCE-CONFLICT versehen:

- 12.12.2026 Beaver Creek Abfahrt Damen: FIS-Datenbank 18:00, FIS-Infosheet 19:00.
- 12.12.2026 Val d’Isère Riesenslalom Herren: FIS-Datenbank 10:00, FIS-Infosheet 09:30.
- 13.12.2026 Val d’Isère Slalom Herren: FIS-Datenbank 10:00, FIS-Infosheet 09:30.
- 13.03.2027 Åre Riesenslalom Herren: FIS-Datenbank 09:30, FIS-Infosheet 10:00.

Vor endgültiger Zeitänderung Veranstalter oder aktualisierten FIS-Rennzeitplan prüfen.

## Neue bestätigte WM-Qualifikationstage

Crans-Montana: Damen-Riesenslalom 10.02.; Herren-Riesenslalom 11.02.; Damen-Slalom 12.02.; Herren-Slalom 13.02.2027. Startzeiten offen; transparente ganztägige Marker, keine erfundenen Uhrzeiten. Neue IDs fis-AL131852, fis-AL131855, fis-AL131856, fis-AL131859 jeweils mit @julian-wintersport.

## Quellen und Prüfumfang

- FIS Alpine WC: https://www.fis-ski.com/DB/services/public/icalendar-feed-fis-events.html?seasoncode=2027&sectorcode=AL&categorycode=WC (81 Wettbewerbe).
- FIS Alpine WM: gleicher Dienst mit categorycode=WSC (11 Medaillenbewerbe und 4 Qualifikationen).
- FIS Skispringen: gleicher Dienst mit sectorcode=JP&categorycode=WC (110 Datenbankeinträge einschließlich 41 Qualifikationen; Tourneegesamtwertungen sind keine zusätzlichen Springen).
- FIS-Infosheet: https://assets.fis-ski.com/f/252177/x/8399f37ec9/complett_finaldoc_26_27_v1_21-10-2026.pdf (Beaver Creek S.12, Val d’Isère S.16, Åre S.64; Seitenindex nullbasiert).
- WM Veranstalter: https://www.cransmontana2027.ch/de/wettkaempfe/rennprogramm/
- Falun: https://falun2027.com/en/here-is-the-competition-schedule-for-falun-2027-2/
- IBU: https://biathlonresults.com/modules/sportapi/api/Events?SeasonId=2627&Level=1 und Competitions?EventId=... für alle elf Veranstaltungsblöcke. Alle 70 Wettkampftermine und Startzeiten stimmten mit dem bestehenden Kalender überein. API-UTC-Zeiten nach Europe/Vienna umrechnen.

## Wichtig für weitere Aktualisierungen

Die sekundären calovo-Exporte enthielten am 29.10.2026 semantische Dubletten mit verschiedenen Quell-UIDs sowie wiederverwendete UIDs für andere Rennen. Ein blinder Lauf von update_wintersport.py erzeugte deshalb fälschlich 519 statt der 408 live vorhandenen Einträge. Dieses temporäre Ergebnis wurde NICHT veröffentlicht. Das Skript nicht ungeprüft veröffentlichen; Änderungen zuerst gegen die aktuelle GitHub-Datei nach Datum, Bewerb, Geschlecht und Ort abgleichen. Quellen-UID allein ist keine zuverlässige Identität. Vorhandene eigene UIDs und bestätigte zweite Durchgänge erhalten. Weder Dubletten hinzufügen noch Quellenwidersprüche stillschweigend als bestätigt behandeln. Eine fehlende Quellzeile ist kein Beleg für eine Absage.
