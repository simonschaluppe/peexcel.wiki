# Deutsch
## Erste Schritte
* Es ist keine Installation erforderlich da das Programm in Microsoft Excel erstellt wurde und als .xls File geöffnet werden kann
* Einfach die Datei vom [Repository](https://github.com/simonschaluppe/peexcel/tree/master/peexcel) Downloaden und Sie sind Fertig zur bearbeitung

## Wie wird es Verwendet?
![](https://user-images.githubusercontent.com/80957185/112306849-8d682200-8ca0-11eb-871a-4c50b1dd96b9.png)
* In -**ROT**- markieren Blättern ist ein Benutzer-Input erforderlich
* In -**ORANGE**- markierten Blättern können Lastprofile oder Dokumente wie z.B. PHPP-Blätter importiert werden
* In -**GRÜN**- markierten Blättern sind keine Inputs erforderlich. Diese Blätter dienen zum Ablesen von Ergebnissen
* In -**GRAU**- markierten Blättern sind keine Inputs erforderlich. Diese Blätter dienen zur Berechnung oder Speicherung von Zwischenergebnissen
<br><br>
**Eine detaillierte Beschreibung der einzelnen Zellen kann in der Internen Dokumentation der Datei Entnommen werden. Diese Dokumentation dient dem Ersten Eiblick in das PEExcel** <br><br>
### INPUT
In diesem Blatt werden die wesentlichen Inputs für die Simulation eines Plusenergiequartiers vorgenommen. In der Nachfolgenden Tabelle kann die Farbcodierung der Zellen entnommen werden: <br>
![](https://user-images.githubusercontent.com/80957185/112313056-bdff8a00-8ca7-11eb-9373-617424568051.png)
<br>
Es besteht die Möglichkeit Datein aus PHPP zu importieren und zu übernehmen. Hierzu wird automatisch der zugehörige Wert aus dem Blatt **"PHPP Input"** übernommen. Sollen die Wert des PHPP übernommen werden, muss im Bereich **"PHPP Import"** ab Zeile 74 der Schieber auf "immer zuerst Direkteingabe, dann erst PHPP Import, sonst Defaultwerte" gesetzt werden.
![](https://user-images.githubusercontent.com/80957185/112313580-4ed66580-8ca8-11eb-9560-7c4a9ed61ca7.png)
<br>
Unter **"Projekt"** kann eine Allgemeine Beschreibung des Projektes eingefügt werden
![](https://user-images.githubusercontent.com/80957185/112313731-76c5c900-8ca8-11eb-8695-ad77a444744e.png)
<br>
Unter **"Bezugsgrößen"** werden die Quartierdaten eingegeben. Diese dienen zum Vergleich und Errechnen von spezifischen Kennwerden. Zu beachten ist Hierbei, dass die Außenwand OHNE Fensterflächen eingegeben werden muss, da diese einen anderen U-Wert aufweist.
![](https://user-images.githubusercontent.com/80957185/112313998-cb694400-8ca8-11eb-8663-a5f117cd0897.png)
<br>
In der **"Ökobilanz und thermische Qualität"** werden die jeweiligen U-Werte der bauteile definiert. Durch klicken auf "Gehe zur Eingabe" wird auf das Blatt **"SIM"** verwiesen in welchem die jeweiligen U-Werte der Varianten Beispielsweise gemäß OIB RL 6 eingegeben werden können. Durch Klicken auf den Button "Gehe zum Auswahlfeld thermische Hülle" wird auf das Blatt **"Dashboard"** verwiesen in welchem die einzelnen Varianten anschließend umgeschalten werden.
![](https://user-images.githubusercontent.com/80957185/112314265-1daa6500-8ca9-11eb-875b-4f2f66c30f3d.png)
<br>
In den Abschnitten **"Bauphysik", "Haustechnik" und "Demand Side Management"** können die Quartiersdaten zur Energieeffizient sowie der Energieversorgung eingetragen werden. Hierzu kann der PHPP Import, eine Direkteingabe oder der Defaultwert verwendet werden.
![](https://user-images.githubusercontent.com/80957185/112314720-a1fce800-8ca9-11eb-99fd-264a2b24a344.png)
<br>
Unter **"Mobilität"** kann die Nutzung von Fahrzeugen sowie der Anteil von E-Cars variiert werden. Durch klicken auf den Button "Gehe zur Eingabebereich der Mobilität" wird auf das Blatt **"SIM"** verwiesen in welchem die einzlenen Mobilitätsdaten eingegeben werden können.
Unter **"Gehe zum Auswahlfeld Regionstyp im Dashboard"** können die einzelnen Varianten Simuliert werden.
![](https://user-images.githubusercontent.com/80957185/112315020-f7d19000-8ca9-11eb-8285-4e3d59e744a9.png)
<br>
Unter **"Solare Gewinne" und "Skalierungsfaktoren"** können Fensterdaten sowie Skalierungen zu den Wärmelasten vorgenommen werden.
<br><br>
Zuletzt kann über **"Input Save/Load"** durch klicken auf *"Inputs Speichern"* alle Projektspezifischen Inputs in Form einer .csv Datei abgelegt werden. Diese Daten können anschließend durch klicken auf *"Inputs laden"* in ein neues File Implementiert werden.
![](https://user-images.githubusercontent.com/80957185/112315432-6e6e8d80-8caa-11eb-9673-948e959ae8fa.png)
<br><br>
### SIM
Das Blatt SIM verwertet die Dateneingabe aus dem Blatt **"Input"** hierbei sind lediglich die Dateneingaben welche aus dem Blatt **"Input"** verwiesen werden einzugeben-<br><br>
Die U-Werte der Bauteile können in den Zellen M7 bis AD16 eingetragen werden. Hierbei stellen die Spalten die diversen Bauteile dar und die Zeilen die einzelnen Varianten. Die Varianten können anschließend im **"Dashboard"** umgeschalten werden.
![](https://user-images.githubusercontent.com/80957185/112317019-f1dcae80-8cab-11eb-9daf-1f37c3e21cde.png)
<br>
Die Mobilität kann in den Zellen DF7 bis DS10 eingetragen werden wobei hier wieder die Spalten die einzelnen Werte und die Zeilen die Varianten darstellen welche im **"Dashboard"** umgeschalten werden können.
![](https://user-images.githubusercontent.com/80957185/112317130-091b9c00-8cac-11eb-9ccf-d9a71e1b0a85.png)
<br>
Zuletzt muss in Zelle FW6 das CO2-Profil gewählt werden über welches gerechnet wird. Dieses wird im Blatt **"CO2,PE"** definiert.
<br>
In den Zellen KH56 ff. können Außentemperaturen der Klimadaten eingefügt und berücksichtigt werden. Hierbei folgt eine Erweiterung um auch Kaltwassertemperaturen und weitere Standortgebundene Werte einzubauen.
<br><br>
### Varianten
Das Blatt Varianten dient dem schnellen Umschalten zwischen verschiedenen Varianten. Durch Klicken auf den Button "Konfiguration aus Sim!6 hierher übernehmen" kann eine Variante abgespeichert werden. Anschließend kann über den Button "Berechnen von Zeile bis Zeile" die Varianten gewählt werden, welche durchgerechnet und Simuliert werden sollen. Dies dient dem schnellen Überblick über die Ergebnisse diverser Varianten.
![](https://user-images.githubusercontent.com/80957185/112317823-b5f61900-8cac-11eb-8573-16bc9809447e.png)
<br><br>
### Ergebnisse
Im Blatt **"Ergebnisse"** werden alle Ergebnisse als zahlenwerte dargestellt. Für eine bessere und Grafische Übersicht wurden diese ebenfalls ins **"Dashboard"** übernommen.
<br><br>
### Dashboard
Im **"Dashboard"** werden alle Ergebnisse als Diagramme dargestellt.
![](https://user-images.githubusercontent.com/80957185/112318202-12f1cf00-8cad-11eb-84ec-1f78708d0c8e.png)
<br>
Zusätzlich können einzelne Varianten via Schaltfläche an der Seite umgeschalten werden. Hierbei ann Beispielsweise über die Schaltflächen der PV-Strom zu- oder abgeschalten werden oder die thermische Gebäudehülle abgeändert werden.
![](https://user-images.githubusercontent.com/80957185/112318482-5e0be200-8cad-11eb-9061-5469b5ece87d.png)
<br>
Zuletzt kann über die Eingabe des Monates in Zelle W57 die lastkurve im gewählten Monat dargestellt werden.
![](https://user-images.githubusercontent.com/80957185/112318738-a75c3180-8cad-11eb-9a65-40522f827a5e.png)
<br><br>
### PHPP Import
Um die Daten aus einem bereits befüllten PHPP-File zu exportieren und in das PEExcel zu importieren, sind einige vorbereitungen erforderlich:

1) Das Beispiel PHPP "[PHPPBeispiel_Vorlage20200424.xlsm](https://github.com/simonschaluppe/peexcel/tree/master/data)" muss aus dem Repository heruntergeladen werden.  
2) Schritte im eigenen PHPP-File 
* Das Blatt "Heizlast" muss kopiert und erneut eingefügt werden und als "Heizlastohne" bezeichnet werden.
* Der Blattschutz muss aufgehoben werden
* Die Normaußentemperaturen sowie die Normerdreichtemperaturen müssen eingetragen werden
* Die Solare Einstrahlung muss auf "0" gesetzt werden
* Die Inneren Wärmequellen müssen auf "0" gesetzt werden
![](https://user-images.githubusercontent.com/80957185/112494242-27a09680-8d83-11eb-801b-545942de09c2.png)
3) Schritte im Beispiel PHPP
* Das Blatt "PHPPout" muss aus dem PHPP Beispeil in das eigene PHPP Kopiert werden
* Die Namensgleichheit (öfter) bestätigen
![](https://user-images.githubusercontent.com/80957185/112494522-69c9d800-8d83-11eb-9e53-a6e0a3861928.png)
4) Schritte im eigenen PHPP
* Auf Zelle "B2" gehen und den Bezugsmappenteil "PHPPBeispiel_Vorlage20200424.xlsm" kopieren
* Alle Zellen im Blatt "PHPPout" markieren
* Auf "Suchen und Ersetzten" (strg+f) gehen und den kopieren Pfad in "suchen" einsetzen.
* Das Feld "Ersetzen" leer lassen -> Dadurch werden alle referenzen auf die aktuelle Arbeitsmappe verwiesen
* Zeile 1 bis 72 markieren und kopieren
![](https://user-images.githubusercontent.com/80957185/112495705-6d119380-8d84-11eb-8def-69075da8397a.png)
5) Die kopierten Zeilen im PEExcel im Blatt "PHPP Import" ab Zelle A1 mit "Inhalte einfügen" einfügen.
**WICHTIG** unbedingt über "Inhalte Einfügen" einfügen, da ansonsten nur die Formeln kopiert werden und die Werte verloren gehen <br>
6) Das PHPP wurde erfolgreich ins PEExcel übernommen! Bitte noch die Werte kontrolieren, ob diese auch korrekt übernommen wurden!
<br><br>
### CO2, PE
Im Blatt "CO2, PE" werden ab Zelle I37 ff. die Konversionsfaktoren zur Primärenergie und dem CO2-Ausstoß also Monatswerte angegeben. Hierbei ist es möglich diese Monatswerte wie beispielsweise auch die Bauteile des PEQ zu variieren. Hierzu muss lediglich in Zelle FW3 im Blatt "SIM" die Tabelle gewählt werden, in welcher die gewünschten Konversionsfaktoren stehen. der Wert "3" steht beispielsweise für die 3. Tabelle von links.
![](https://user-images.githubusercontent.com/80957185/112984932-d0723b80-915f-11eb-9790-8c3355537cd1.png)
Typische Konversationsfaktoren können über die [IEA](https://www.iea.org/data-and-statistics/charts/average-co2-emissions-intensity-of-hourly-electricity-supply-in-the-european-union-2018-and-2040-by-scenario-and-average-electricity-demand-in-2018) oder die [electricitymap](https://www.electricitymap.org/map) abgerufen werden.
<br>
### Input Blätter
Wie erwähnt sind die -**ORANGE**- markierten Reiter, Blätter in welche von anderen Files übertragen werden kann. diese sind Intuitiv gestaltet und über einfachen Knopfdruck zu bedienen. Bei Unklarheiten bitten wir Sie ein Issue zu eröffnen.

## Viel Spaß mit dem PEExcel wünscht das Team der [FHTW](https://www.technikum-wien.at/)

# English
## First Steps
* No installation is necessary as the program is running in Microsoft Excel and can be opened as .xls file
* Just Download the File From the [Repository](https://github.com/simonschaluppe/peexcel/tree/master/peexcel) and you are ready to go

## How to Use it?
![](https://user-images.githubusercontent.com/80957185/112306849-8d682200-8ca0-11eb-871a-4c50b1dd96b9.png)
* Within -RED- sheets a User-Input is Required
* Within -ORANGE- sheets Inputs of other Documents or load-profiles such as the PHPP-Document can be loaded
* Within -GREEN- sheets no Inputs are necessary. Only Results can be read from there.
* Within -GREY- sheets no Inputs are necessary. Only calculations and interim Results are found there
<br><br>
**A detailed description of the individual cells can be found in the internal documentation of the file. This documentation serves as a first insight into the PEExcel.** <br><br>
### INPUT
In this sheet, the main inputs for the simulation of a plus energy quarter are made. In the following table the color coding of the cells can be seen: <br>
![](https://user-images.githubusercontent.com/80957185/112313056-bdff8a00-8ca7-11eb-9373-617424568051.png)
<br>
It is possible to import and transfer files from PHPP. For this purpose, the corresponding value from the sheet **"PHPP Input "** is automatically taken over. If the values of the PHPP are to be taken over, must be set in the area **"PHPP Import "** starting from line 74 the slider on "always first direct input, then only PHPP import, otherwise default values".
![](https://user-images.githubusercontent.com/80957185/112313580-4ed66580-8ca8-11eb-9560-7c4a9ed61ca7.png)
<br>
Under **"Project "** a general description of the project can be inserted
![](https://user-images.githubusercontent.com/80957185/112313731-76c5c900-8ca8-11eb-8695-ad77a444744e.png)
<br>
Under **"Reference values "** the quarter data are entered. These serve for the comparison and computation of specific Kennwerden. It is to be noted here that the external wall WITHOUT window surfaces must be entered, since this has a different U-value.
![](https://user-images.githubusercontent.com/80957185/112313998-cb694400-8ca8-11eb-8663-a5f117cd0897.png)
<br>
In the **"Life cycle assessment and thermal quality "** the respective U-values of the building components are defined. By clicking on "Go to input" is referred to the sheet **"SIM "** in which the respective U-values of the variants, for example, according to OIB RL 6 can be entered. By clicking on the button "Go to thermal envelope selection field" you are referred to the sheet **"Dashboard "** in which the individual variants can then be switched over.
![](https://user-images.githubusercontent.com/80957185/112314265-1daa6500-8ca9-11eb-875b-4f2f66c30f3d.png)
<br>
In the sections **"Building physics", "Building services" and "Demand side management "** the neighborhood data for energy efficiency as well as energy supply can be entered. For this purpose, the PHPP import, a direct entry or the default value can be used.
![](https://user-images.githubusercontent.com/80957185/112314720-a1fce800-8ca9-11eb-99fd-264a2b24a344.png)
<br>
Under **"Mobility "** the use of vehicles as well as the share of e-cars can be varied. By clicking on the button "Go to the input area of mobility" is referred to the sheet **"SIM "** in which the individual mobility data can be entered.
Under **"Go to region type selection field in the dashboard "** the individual variants can be simulated.
![](https://user-images.githubusercontent.com/80957185/112315020-f7d19000-8ca9-11eb-8285-4e3d59e744a9.png)
<br>
Under **"Solar gains" and "Scaling factors "** window data as well as scaling to heat loads can be made.
<br><br>
Finally, **"Input Save/Load "** can be clicked on *"Inputs Save "* all project-specific inputs in the form of a .csv file. These data can be implemented afterwards by clicking on *"Load Inputs "* into a new file.
![](https://user-images.githubusercontent.com/80957185/112315432-6e6e8d80-8caa-11eb-9673-948e959ae8fa.png)
<br><br>
### SIM
The SIM sheet uses the data input from the **"Input "** sheet. Here, only the data inputs which are referred to from the **"Input "** sheet are to be entered-<br><br>.
The U-values of the components can be entered in the cells M7 to AD16. Here the columns represent the various components and the rows the individual variants. The variants can be switched afterwards in the **"Dashboard "**.
![](https://user-images.githubusercontent.com/80957185/112317019-f1dcae80-8cab-11eb-9daf-1f37c3e21cde.png)
<br>
The mobility can be entered in the cells DF7 to DS10 whereby here again the columns represent the individual values and the rows the variants which can be switched over in the **"Dashboard "**.
![](https://user-images.githubusercontent.com/80957185/112317130-091b9c00-8cac-11eb-9ccf-d9a71e1b0a85.png)
<br>
Finally in cell FW6 the CO2 profile must be selected over which is calculated. This is defined in the sheet **"CO2,PE "**.
<br>
In the cells KH56 and onwards outdoor temperatures of the climate data can be inserted and considered. Here an extension is to be done, in which cold water temperatures and further location-bound values can be inserted.
<br><br>
### Variants
The Variants sheet is used to quickly switch between different variants. A variant can be saved by clicking on the "Transfer configuration from Sim!6 here" button. Afterwards, the "Calculate from line to line" button can be used to select the variants that are to be calculated and simulated. This serves the fast overview of the results of various variants.
![](https://user-images.githubusercontent.com/80957185/112317823-b5f61900-8cac-11eb-8573-16bc9809447e.png)
<br><br>
### Results
In the sheet **"Results "** all results are represented as numerical values. For a better and graphical overview, these were also transferred to the **"Dashboard "**.
<br><br>
### Dashboard
In the **"Dashboard "** all results are displayed as diagrams.
![](https://user-images.githubusercontent.com/80957185/112318202-12f1cf00-8cad-11eb-84ec-1f78708d0c8e.png)
<br>
In addition, individual variants can be switched via a button on the side. For example, the PV power can be switched on or off or the thermal building envelope can be changed via the buttons.<br>
![](https://user-images.githubusercontent.com/80957185/112318482-5e0be200-8cad-11eb-9061-5469b5ece87d.png)
<br>
Finally, the load curve in the selected month can be displayed by entering the month in cell W57.
![](https://user-images.githubusercontent.com/80957185/112318738-a75c3180-8cad-11eb-9a65-40522f827a5e.png)
<br><br>
### PHPP Import
To export the data from an already filled PHPP file and import it into the PEExcel, some preparations are required:
1) The sample PHPP "[PHPPBeispiel_Vorlage20200424.xlsm](https://github.com/simonschaluppe/peexcel/tree/master/data)" must be downloaded from the repository.  
2) Steps in your own PHPP file 
* The sheet "Heating load" must be copied and pasted again and named as "Heizlastohne".
* The sheet protection must be removed
* The norm outdoor temperatures as well as the norm outdoor temperatures must be entered
* The solar radiation must be set to "0"
* The internal heat sources must be set to "0"
![](https://user-images.githubusercontent.com/80957185/112494242-27a09680-8d83-11eb-801b-545942de09c2.png)
3) Steps in the example PHPP
* The sheet "PHPPout" must be copied from the PHPP example into the own PHPP.
* Confirm the name equal (more often)
![](https://user-images.githubusercontent.com/80957185/112494522-69c9d800-8d83-11eb-9e53-a6e0a3861928.png)
4) Steps in your own PHPP
* Go to cell "B2" and copy the reference sheet "PHPPExample_Template20200424.xlsm
* Select all cells in the sheet "PHPPout
* Go to "Search and Replace" (ctrl+f) and paste the copy path in "search".
* Leave the field "Replace" empty -> This will refer all references to the current workbook
* Select line 1 to 72 and copy
![](https://user-images.githubusercontent.com/80957185/112495705-6d119380-8d84-11eb-8def-69075da8397a.png)
5) Paste the copied lines in PEExcel in the sheet "PHPP Import" starting from cell A1 with "Paste contents".
**IMPORTANT** necessarily paste via "Paste Contents", otherwise only the formulas will be copied and the values will be lost.
6) The PHPP was successfully transferred to PEExcel! Please still control the values, whether these were also taken over correctly!
<br><br>
### CO2, PE
In the "CO2, PE" sheet, the conversion factors for primary energy and CO2 emissions, i.e. monthly values, are given from cell I37 onwards. It is possible to vary these monthly values as well as the components of the PEQ. For this only in cell FW3 in the sheet "SIM" the table must be selected, in which the desired conversion factors stands. The value "3" stands for example for the 3rd table from left.
![](https://user-images.githubusercontent.com/80957185/112984932-d0723b80-915f-11eb-9790-8c3355537cd1.png)
Typical conversion factors can be obtained from the [IEA](https://www.iea.org/data-and-statistics/charts/average-co2-emissions-intensity-of-hourly-electricity-supply-in-the-european-union-2018-and-2040-by-scenario-and-average-electricity-demand-in-2018) or the [electricitymap](https://www.electricitymap.org/map).
<br>
### Input sheets
As mentioned, the -**ORANGE**- marked tabs are sheets into which can be transferred from other files. these are intuitively designed and can be operated by simply pressing a button. If you are not sure, please open an issue.

## Have fun with the PEExcel wishes the team of the [UASTW](https://www.technikum-wien.at/en/)