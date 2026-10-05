Auf dieser Seite finden Sie eine Übersicht aller Funktionen des SmartDataLyser. Der SmartDataLyser nutzt für den Datenzugriff eine SmartData-Instanz. Die URL zu dieser Instanz muss bei den meisten Funktionsaufrufen mit übergeben werden.

Die URL für den SmartDataLyser-API-Aufruf setzt sich aus den folgenden Bestandteilen zusammen:

API-Adresse des SmartDataLyser:

http://localhost:8080/SmartDataLyser/smartdatalyser/

Name der aufzurufenden Funktion

statistic/median

URL der SmartData-Instanz, welche den Zugriff auf die Daten ermöglicht:

?smartdataurl=http://localhost:8080/SmartData

und Angabe der Tabelle (collection), des Schemas (storage) und der Spalte:

&collection=artefacts&storage=public&column=arbeitszeit