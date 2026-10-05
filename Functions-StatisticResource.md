Mit der Statistic Resource können Sie Statisten für Daten generieren.

## Count datasets over more than one table



Note: Use the simple count from SmartData, if you only want to count sets within one single tale.
e.g. https://scl.fh-bielefeld.de/SmartDataAirquality/smartdata/records/sensor_74da38543e8d?storage=smartmonitoring&countonly=true


## Funktion X: Berechnung des Medians eines Attributs

1. Die Schnittstelle wird unter Angabe des SmartData, der Collection und des Attributes aufgerufen
   * Es wird der Median der Werte in dem Attribut zurückgegeben

Ausnahmen:
1. Es wurde keine SmartData-URL angegeben
   * Die Schnittstelle antwortet mit Status 401

**Beispiel:**

Methode: GET

URL:     http://localhost:8080/SmartDataLyser/smartdatalyser/statistic/median?smartdataurl=http://localhost:8080/SmartData/&collection=artefacts&storage=public&column=arbeitszeit
