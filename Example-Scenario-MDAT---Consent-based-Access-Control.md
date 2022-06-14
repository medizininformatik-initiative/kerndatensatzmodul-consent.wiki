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
_Der Begriff "Fall" gruppiert im Sprachgebrauch verschiedene Konzepte, die in FHIR durch unterschiedliche Ressourcen repräsentiert werden:_
_1.	Aufenthalt/Besuch: Der stationäre Aufenthalt oder ambulante Besuch eines Patienten in einer Einrichtung wird in FHIR durch die Ressource [Encounter](http://hl7.org/fhir/encounter.html) abgebildet._
_2.	Abrechnungsfall: Der Fall im Sinne einer Gruppierung von medizinischen Leistungen, die in einem gemeinsamen Kontext abgerechnet werden, sind in FHIR durch die Ressource Account repräsentiert. Ein Abrechnungsfall kann mehrere [Encounter](http://hl7.org/fhir/encounter.html) umfassen (z.B. vorstationärer Besuch, stationärer Aufenthalt und nachstationärer Besuch)._
_3.	Medizinischer Fall: Der medizinische Fall gruppiert Informationen, die im Kontext einer gemeinsamen (Dauer-)Diagnose stehen und wird in FHIR durch die [EpisodeOfCare](http://hl7.org/fhir/episodeofcare.html) dargestellt._

In der einfachsten Variante sind Aufnahme und Entlassung die gleichen Zeitpunkte für den Einrichtungskontakt (Klinik), den Abteilungskontakt (Abteilung/Fachrichtung) und den Versorgungsstellenkontakt (Station). 

### Zeitliche Abgrenzung Fall

FHIR Element | logischer Datensatz
-------- | --------
Encounter.period.start|Fall.Einrichtungskontakt.Beginndatum
Encounter.period.end|Fall.Einrichtungskontakt.Enddatum
-------- | --------
Encounter.period.start|Fall.Abteilungskontakt.Beginndatum
Encounter.period.end|Fall.Abteilungskontakt.Enddatum
-------- | --------
Encounter.period.start|Fall.Versorgungsstellenkontakt.Beginndatum
Encounter.period.end|Fall.Versorgungsstellenkontakt.Enddatum

[UML Darstellung Modul Fall und Diagnose.](https://simplifier.net/guide/MedizininformatikInitiative-ModulFall-ImplementationGuide/UML?version=current)

## [Diagnose](https://simplifier.net/medizininformatikinitiative-moduldiagnosen)
_Diagnosen spielen eine sehr wichtige Rolle in vielen unterschiedlichen Fragestellungen, Therapieentscheidungen und Geschäftsprozessen des deutschen Gesundheitswesens - und somit auch in den Anwendungsszenarien (Use Cases) der Medizininformatik-Initiative ([MII](https://www.medizininformatik-initiative.de/))._

### Zeitliche Zuordnung Fall - Diagnose
Der zeitliche Zusammenhang zwischen Fall und Diagnose wird unter ["Beschreibung des Modul Diagnose"](https://simplifier.net/guide/MedizininformatikInitiative-ModulDiagnosen-ImplementationGuide/IGMIIKDSModulDiagnose/BeschreibungModul.guide.md?version=current)  im [IG des Moduls Diagnose](https://simplifier.net/guide/MedizininformatikInitiative-ModulDiagnosen-ImplementationGuide/IGMIIKDSModulDiagnose?version=current) ausführlich beschrieben. 

In unserem Beispiel greifen wir allerdings auf die direkte Verknüpfung zwischen Fall und Diagnose über das Datenelement **Encounter.diagnosis** zurück. Dies macht das Beispiel einfacher und weniger umfangreich. 

## [Laborbefund](https://simplifier.net/medizininformatikinitiative-modullabor)
_Laboruntersuchungen spielen bei einem Großteil aller medizinischen Diagnosen eine entscheidende Rolle. Laborbefunde sind als Dokumente zusammengefasste in einem medizinischen Labor durchgeführte Untersuchungen. Zum einzelnen Laborbefund werden jeweils verschiedene Daten erfasst, insbesondere ob es sich um einen vorläufigen oder abschließenden Befund handelt (Status) und verschiedene im Kontext wichtige Zeitpunkte._

## Zeitlicher Zusammenhang zwischen Fall und Laborbefund
Der [IG des Moduls Laborbefund](https://simplifier.net/guide/LaborbefundinderMedizininformatik-Initiative/BeschreibungModul?version=current) beschreibt die verschiedenen zeitlichen Angaben innerhalb eines Laborbefundes.

Wir fokusieren in unserem Beispiel auf die Implementierung des FHIR Profiles [DiagnosticReport](https://simplifier.net/guide/LaborbefundinderMedizininformatik-Initiative/DiagnosticReport?version=current), wie es im Modul Laborbefund verwendet wird.

_Für jede Analyse gibt es einen Zeitpunkt, zu dem die gemessene Eigenschaft im Probenmaterial (e.g. Analytkonzentration) mutmaßlich der Eigenschaft im Patienten entsprach (Klinisches/r Bezugsdatum/-zeitpunkt). In unserem Beispiel beziehen wir uns auf diesen Zeitpunkt._

FHIR Element | logischer Datensatz
-------- | --------
DiagnosticReport.effective[x]|Laborbefund.Laboruntersuchung.Untersuchungszeitpunkt

# Fragestellungen

Beispiel: UC-CORD - Seltene-Erkrankung – Mukoviszidose [„Cystische Fibrose (CF)“]
Klassifikation nach ICD-10 und ORPHA

ICD10:
* E84.8	Zystische Fibrose mit sonstigen Manifestationen
* E84.9	Zystische Fibrose, nicht näher bezeichnet

--> E84.0, E84.1, E84.8, E84.9 -> Suche nach E.84.x

ORPHA:
* 586

## Fragestellung:
Zur Fallzahlenermittlung soll eine Auswertung anhand der ICD 10 Codes E84.x in Kombination mit E70.0 und E37.0 durchgeführt werden.
Selektionskriterien:
* Geburten + E84.x Kombination? (Fall: E70.0 + Z37.0/O09.3)
> * E84.x	Zystische Fibrose (CF, Mukoviszidose)
> * E70.0	Klassische Phenylketonurie
> * Z37.0	Lebendgeborener Einling

## Abfragen
Gib mir alle Diagnosen und Labore zu allen Patienten/Patientinnen, die aus dem Zeitraum 2020 – 2022, die einen bestimmten ICD10-Code aufweisen im entsprechenden Zeitraum.
1.	Abfrage nach BC im Zeitraum (alle Patienten mit BC im Zeitraum)
2.	Abfrage nach Diagnose im Zeitraum (alle Patienten mit BC und spezifischer Diagnose im Zeitraum. Achtung: relevante Fälle haben Encounter.period.end  >=  Consent.provision.provision.period.start )
3.	Fälle im Zeitraum + Spezielle Diagnose (alle Fälle zu den Patienten aus dem Zeitraum. Achtung: relevante Fälle haben Encounter.period.end  >=  Consent.provision.provision.period.start [Anfang] & [Ende]  Diagnose und Labor müssen vor dem Ende der Einwilligung liegen)
4.	Alle weiteren Diagnosen / Laborbefunde aus dem Zeitraum
