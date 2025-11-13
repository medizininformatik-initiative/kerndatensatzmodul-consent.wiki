# Annahmen

* wir gehen von einem Patienten aus, der 7 Besuche/Aufenthalte (stationär und/oder ambulant) hat: Fall 0 - 6
  * in Fall 0: ...
  * in Fall 1: Der Patient wird behandelt und entscheidet sich während der Untersuchung, die umfassende Einwilligung (BC) der MII zu unterzeichnen. Die BC erlaubt die Bereitstellung der medizinischen Daten (MDAT) des Patienten, die ab dem Zeitpunkt der Unterschrift (einschließlich der MDAT der gesamten Untersuchung) innerhalb eines Zeitraums von 5 Jahren gesammelt werden (gelber Kasten). Dieser 5-Jahres-Zeitrahmen MDAT ist für die wissenschaftliche Nutzung für 30 Jahre seit der Unterschrift zugelassen (orangefarbener Kasten)).
  * Fall 2 and 3 befinden sich in der "gelben Box" (5-Jahres-Zeitrahmen) -> 30 Jahre lang für die wissenschaftliche Nutzung zugelassen
  * Fall 4: nur MDAT vor Ablauf des 5-Jahres-Zeitraums sind erlaubt
  * Fall 5 and 6 sind nicht mehr erlaubt 
* Wir gehen davon aus, dass es Forscher gibt, die an den Daten zur Durchführung von Forschungsarbeiten interessiert sind (Durchführbarkeitsanalyse, statistische Analyse usw.) und zu verschiedenen Zeitpunkten auf die MDAT zugreifen möchten (Q1-3).
  * Q1: kann MDAT aus Fall 1 und 2 verwenden, aber nicht aus Fall 0 (überhaupt keine Verwendung erlaubt)
  * Q2: können MDAT von Fall 1-3 und teilweise von Fall 4 verwenden, aber nicht von Fall 0 oder Fall 5
  * Q3: kein MDAT von diesem Patienten zur wissenschaftlichen Verwendung zugelassen

![Example Scenario](https://user-images.githubusercontent.com/11329281/172357971-9abc4b14-0ceb-486a-adfe-cc08a84bae3a.png)

Es gibt eine [ähnliche Darstellung von J. Mang](https://confluence.imi.med.fau.de/spaces/MIIC/pages/197798769/Skizze+zur+G%C3%BCltigkeit+des+Broad+Consents) (FAU Confluence).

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
