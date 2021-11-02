# Deutsch
## Erste Schritte
* Es ist keine Installation erforderlich, da das Programm in Microsoft Excel erstellt wurde und als .xls File geöffnet werden kann
* Einfach die Datei vom [Repository](https://github.com/simonschaluppe/peexcel/tree/master/peexcel) downloaden und losstarten

## Wie wird es Verwendet?
![image](https://user-images.githubusercontent.com/80960290/114035594-88e66080-987f-11eb-90a5-d214004bd5c2.png)
* Die in **ROT** markieren Blätter stellen die grundsätzlich wichtigsten Blätter - hier werden Inputs benötigt oder Ergebnisse abgelesen
* In **ORANGE** markierten Blättern befinden sich bereichsspezifische Daten, welche (neben den manuellen Inputdaten in rot) die Simulation speisen. Hier können Lastprofile oder Dokumente wie z.B. PHPP-Blätter importiert werden
* Im **GRÜN** markierten Blatt läuft die eigentliche Simulation ab. Es wird von Daten aus orangenen oder roten Tabellenblättern bespeist und rechnet in stündlichen Schritten zu Ergebnissen
<br><br>
**Eine detaillierte Beschreibung der einzelnen Zellen kann in der Internen Dokumentation der Datei Entnommen werden. Diese Dokumentation dient dem Ersten Eiblick in das PEExcel** <br><br>

## Viel Spaß mit dem PEExcel wünscht das Team der [FHTW](https://www.technikum-wien.at/)

# English
## First Steps
* No installation is necessary as the program is running in Microsoft Excel and can be opened as .xls file
* Just Download the File From the [Repository](https://github.com/simonschaluppe/peexcel/tree/master/peexcel) and you are ready to go

## How to Use it?
![image](https://user-images.githubusercontent.com/80960290/114035594-88e66080-987f-11eb-90a5-d214004bd5c2.png)
* The sheets marked in **RED** represent the fundamentally most important leaves - inputs are required here or results are read off
* The sheets marked with **ORANGE** contain specific data which (in addition to the manual input data in red) feed the simulation. Load profiles or documents such as PHPP sheets can be imported here
The actual simulation runs in the **GREEN** marked sheet. It is fed with data from orange or red sheets and calculates results in hourly steps
<br><br>
**A detailed description of the individual cells can be found in the internal documentation of the file. This documentation serves as a first insight into the PEExcel.** <br><br>

## Simulation steps
### Reference
The reference concept refers to a district-heating / natural gas heating system which provides heat to radiators. This is implemented by deviating primary-energy factors compared to the optimized concept.
![](https://user-images.githubusercontent.com/80957185/139857923-8fcfdec1-1aeb-443f-b579-289badd7af68.png)

### Optimized
The optimized concept refers to a heat-pump system and also includes wind-peak-shaving as well as battery storage and wind peak shaving in order to cut the peak-production and use it as "cheaper" energy alternative.
![](https://user-images.githubusercontent.com/80957185/139858349-603023ca-2dd7-4a95-8463-5f92b23673a6.png)


## Have fun with the PEExcel wishes the team of the [UASTW](https://www.technikum-wien.at/en/)