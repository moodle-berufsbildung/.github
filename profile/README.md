# Moodle-Berufsbildung

Moodle-Plugins für die **berufliche Grundbildung** in der Schweiz, im Lehrbetrieb wie in den überbetrieblichen Kursen: Zuständigkeiten und Ausbildungsstand, Versetzungsplan, Lerndokumentation nach Art. 12 BiVo, Bildungsberichte nach SDBB, üK-Kompetenznachweise und ein Dashboard für Lernende und Berufsbildner/innen. Für Moodle 5.3 LTS.

Entwickelt mit Fokus auf die MEM-Berufe und die Berufsreform FUTUREMEM.

| | Plugin | Zweck | Setzt voraus |
|---|---|---|---|
| <img src="logos/berufsbildung.svg" width="40" alt=""> | [`local_berufsbildung`](https://github.com/moodle-berufsbildung/moodle-local_berufsbildung) | Basis: Zuordnung Berufsbildner/in ↔ Lernende, Ausbildungsstand, Versetzungsplan, Nachweis-Collector, gemeinsame PDF-Gestaltung | – |
| <img src="logos/lerndokumentation.svg" width="40" alt=""> | [`local_lerndokumentation`](https://github.com/moodle-berufsbildung/moodle-local_lerndokumentation) | Lerndokumentation als durchlaufendes Logbuch, Visum je Eintrag, Semesterabschluss | `local_berufsbildung` |
| <img src="logos/bildungsbericht.svg" width="40" alt=""> | [`local_bildungsbericht`](https://github.com/moodle-berufsbildung/moodle-local_bildungsbericht) | Semester-Bildungsberichte und Probezeitbeurteilungen bis zum unterschriftsfertigen PDF, Arbeitsplatzberichte | `local_berufsbildung` |
| <img src="logos/uekkn.svg" width="40" alt=""> | [`local_uekkn`](https://github.com/moodle-berufsbildung/moodle-local_uekkn) | Kompetenznachweise der überbetrieblichen Kurse: Erfassung, Berechnung, Freigabe, Ausgabe | `local_berufsbildung` |
| <img src="logos/block.svg" width="40" alt=""> | [`block_berufsbildung`](https://github.com/moodle-berufsbildung/moodle-block_berufsbildung) | Dashboard-Block: nächster Schritt für Lernende, offene Aufgaben für Berufsbildner/innen | `local_berufsbildung` |

**Installationsreihenfolge:** zuerst `local_berufsbildung`, danach die übrigen in beliebiger Reihenfolge. Die aufsetzenden Plugins kennen einander nicht direkt; sie tauschen Nachweise über den Collector von `local_berufsbildung` aus und greifen nie auf fremde Tabellen zu. Jedes Plugin funktioniert auch ohne die anderen aufsetzenden.

Einige Repositories sind nicht öffentlich. Installation, Konfiguration und Architektur stehen im README des jeweiligen Plugins.
