# Annahmen
ToDo: übersetzen

* we assume a patient which has 7 encounters (inpatient and/or outpatient): Fall 0 - 6
  * in Fall 0 ...
  * in Fall 1 the patient is treated and during the encounter he/she decides to sign the MII Broad Consent (BC; The BC allows to provide the medical data (MDAT) of the patient, which are collected from the datetime of the signature (incl. MDAT of the complete encounter) in between a 5 year timeframe (yellow box). This 5-year-timeframe MDAT is allowed for scientific use for 30 years since signature (orange box).)
  * Fall 2 and 3 are in "the yellow box" (5-year-timeframe) -> allowed for scientific use for 30 years
  * Fall 4: only MDAT before the end of the 5-year-timeframe are allowed
  * Fall 5 and 6 are not allowed 
* we assume there are researchers which are interested in doing research (feasibility analysis, statistical analysis, etc.) and want to access the MDAT on different datetimes (Q1-3)
  * Q1: can use MDAT from Fall 1 and 2, but not from Fall 0 (no use allowed at all)
  * Q2: can use MDAT from Fall 1-3 and partial from Fall 4, but not from Fall 0 or Fall 5
  * Q3: no MDAT for this patient is allowed for scientific use

![Example Scenario](https://user-images.githubusercontent.com/11329281/172357971-9abc4b14-0ceb-486a-adfe-cc08a84bae3a.png)

# Zusammenhang Einwilligung, Fall, Diagnose, Labor
## [Fall](https://simplifier.net/medizininformatikinitiative-modulfall)
Der Begriff "Fall" gruppiert im Sprachgebrauch verschiedene Konzepte, die in FHIR durch unterschiedliche Ressourcen repräsentiert werden:
1.	Aufenthalt/Besuch: Der stationäre Aufenthalt oder ambulante Besuch eines Patienten in einer Einrichtung wird in FHIR durch die Ressource [Encounter](http://hl7.org/fhir/encounter.html) abgebildet.
2.	Abrechnungsfall: Der Fall im Sinne einer Gruppierung von medizinischen Leistungen, die in einem gemeinsamen Kontext abgerechnet werden, sind in FHIR durch die Ressource Account repräsentiert. Ein Abrechnungsfall kann mehrere [Encounter](http://hl7.org/fhir/encounter.html) umfassen (z.B. vorstationärer Besuch, stationärer Aufenthalt und nachstationärer Besuch).
3.	Medizinischer Fall: Der medizinische Fall gruppiert Informationen, die im Kontext einer gemeinsamen (Dauer-)Diagnose stehen und wird in FHIR durch die [EpisodeOfCare](http://hl7.org/fhir/episodeofcare.html) dargestellt.

In der einfachsten Variante sind Aufnahme und Entlassung die gleichen Zeitpunkte für den Einrichtungskontakt (Klinik), den Abteilungskontakt (Abteilung/Fachrichtung) und den Versorgungsstellenkontakt (Station). 

## [Diagnose](https://simplifier.net/medizininformatikinitiative-moduldiagnosen)
ToDo: Beschreibung Diagnose und wichtigen Felder

## [Laborbefund](https://simplifier.net/medizininformatikinitiative-modullabor)
ToDo: Beschreibung Modul Laborbefund und wichtigen Felder

## Fragestellungen
ToDo: Wissenschaftlich Fragestellung und Suchanfragen formulieren