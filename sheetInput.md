# Deutsch
In diesem Blatt werden die wesentlichen projektspezifischen Inputs für die Simulation eines Plusenergiequartiers vorgenommen. Der nachfolgenden Tabelle kann die Farbcodierung der Zellen entnommen werden: <br>
![](https://user-images.githubusercontent.com/80957185/112313056-bdff8a00-8ca7-11eb-9373-617424568051.png)
<br>
Grundsätzlich bestehen hier 3 Möglichkeiten an Werten, welche für die Simulation herangezogen werden sollen:
1. **Direkt**- ist der jeweilige Wert für das Projekt bekannt, kann dieser hier eingegeben werden
2. **PHPP Import** - ist für das Projekt eine PHPP-Datei vorhanden, kann diese im Blatt "PHPP Input" importiert und die Werte hier verwendet werden (Achtung, dies ist nicht für alle Zellen möglich)
3. **Default** - ist der jeweilige Wert für das Projekt nicht bekannt und es ist keine PHPP-Datei vorhanden oder will nicht verwendet werden, werden diese Werte für die Simulation verwendet. Es handelt sich also hier um _kein Eingabefeld_
<br>
Um zu entscheiden, welche dieser Möglichkeiten in welcher Reihenfolge herangezogen werden soll gibt es ab Zeile 74 bei PHPP Import ein Auswahlfeld:

* "Nie PHPP Import Werte verwenden. Nur Direkteingabe und sonst Defaultwerte"
* "Immer zuerst Direkteingabe verwenden, dann erst PHPP Import, sonst Defaultwerte"
* "Immer zuerst PHPP Import verwenden, falls vorhanden. Dann erst Direkteingabe, sonst Defaults"

![](https://user-images.githubusercontent.com/80957185/112313580-4ed66580-8ca8-11eb-9560-7c4a9ed61ca7.png)
<br>
Unter **"Projekt"** kann eine Allgemeine Beschreibung des Projektes eingefügt werden. Zusätzlich können die zu verwendenden Klimadaten gewählt werden. Durch klicken auf den Button "zu den Klimadaten" wird auf das Blatt [Klimadaten](https://github.com/simonschaluppe/peexcel/wiki/sheetWetterdaten_Meteonorm) verwiesen.
![](https://user-images.githubusercontent.com/80957185/116231555-51b9ef80-a759-11eb-8bd7-9a509aa9b26f.png)
<br>
Unter **"Bezugsgrößen"** werden die Quartierdaten eingegeben. Diese dienen zum Vergleich und Errechnen von spezifischen Kennwerden. Zu beachten ist Hierbei, dass die Außenwand OHNE Fensterflächen eingegeben werden muss, da diese einen anderen U-Wert aufweist.
![](https://user-images.githubusercontent.com/80957185/112313998-cb694400-8ca8-11eb-8663-a5f117cd0897.png)
<br>
In der **"Ökobilanz und thermische Qualität"** werden die jeweiligen U-Werte der bauteile definiert. Durch klicken auf "Gehe zur Eingabe" wird auf das Blatt **"SIM"** verwiesen in welchem die jeweiligen U-Werte der Varianten Beispielsweise gemäß OIB RL 6 eingegeben werden können. Durch Klicken auf den Button "Gehe zum Auswahlfeld thermische Hülle" wird auf das Blatt **"Dashboard"** verwiesen in welchem die einzelnen Varianten anschließend umgeschalten werden.
![](https://user-images.githubusercontent.com/80957185/112314265-1daa6500-8ca9-11eb-875b-4f2f66c30f3d.png)
<br>
In den Abschnitten **"Bauphysik", "Haustechnik" und "Demand Side Management"** können die Quartiersdaten zur Energieeffizient sowie der Energieversorgung eingetragen werden. Hierzu kann der PHPP Import, eine Direkteingabe oder der Defaultwert verwendet werden.
Bei Windkraft Peakshaving wird hier auf ein spezielles Modell referenziert. Dieses besagt, dass wenn die Erzeugung im Windpark zu einem Zeitpunkt einen gewissen Prozentsatz der installierten Leistung (hier "Freigabe Wind" mit 40%) überschreitet, diese Energie als Peakshaving gilt und im Quartier verwendet werden kann. Hintergrund ist die Risikovermeidung seitens des Windparkbetreibers zu Zeiten mit negativen Energiepreisen in das Netz einspeisen oder generell abregeln zu müssen. Da die Erzeugung eines Windparks zu windstarken Zeiten grundsätzlich den Bedarf weit überschreitet und auch den Netzanschluss des Quartiers überlasten könnte, ist hier eine maximale Ladeleistung zu vergeben, um die Windnutzung zu begrenzen. 
![](https://user-images.githubusercontent.com/80957185/112314720-a1fce800-8ca9-11eb-99fd-264a2b24a344.png)
<br>
Unter **"Mobilität"** kann die Nutzung von Fahrzeugen sowie der Anteil von E-Cars variiert werden. Durch klicken auf den Button "Gehe zur Eingabebereich der Mobilität" wird auf das Blatt **"SIM"** verwiesen in welchem die einzlenen Mobilitätsdaten eingegeben werden können.
Unter **"Gehe zum Auswahlfeld Regionstyp im Dashboard"** können die einzelnen Varianten Simuliert werden.
![](https://user-images.githubusercontent.com/80957185/112315020-f7d19000-8ca9-11eb-8285-4e3d59e744a9.png)
<br>
Unter **"Solare Gewinne"** können Fensterdaten, wie Flächen, g-Werte oder Abminderungsfaktoren eingegeben werden.
![image](https://user-images.githubusercontent.com/80960290/114039601-2d1dd680-9883-11eb-9787-b0e4d674836c.png)
<br>
Bei **"Skalierungsfaktoren"** können die Bedarfe händisch skaliert werden. Da die Bedarfe auf entsprechenden Normen basieren, kann dies oft nützlich sein. Für die inneren Wärmen und den Nutzerstrom besteht weiters die Möglichkeit die Skalierung auf nutzungsspezifischer Ebene vorzunehmen, also z.B. nur den Nutzerstrom für Wohnen zu skalieren.
![image](https://user-images.githubusercontent.com/80960290/114040032-84bc4200-9883-11eb-8c42-c908f8e5ebff.png)
<br>
Zuletzt kann über **"Input Save/Load"** durch klicken auf *"Inputs Speichern"* alle Projektspezifischen Inputs in Form einer .csv Datei abgelegt werden. Diese Daten können anschließend durch klicken auf *"Inputs laden"* in ein neues File implementiert werden.
![](https://user-images.githubusercontent.com/80957185/112315432-6e6e8d80-8caa-11eb-9673-948e959ae8fa.png)
<br><br>

# English
In this sheet, the main inputs for the simulation of a plus energy quarter are made. In the following table the color coding of the cells can be seen: <br>
![](https://user-images.githubusercontent.com/80957185/112313056-bdff8a00-8ca7-11eb-9373-617424568051.png)
<br>
Basically there are 3 options for values that should be used for the simulation:
1. **Direct** - if the respective value for the project is known, it can be entered here
2. **PHPP Import** - if a PHPP file is available for the project, it can be imported into the "PHPP Input" sheet and the values used here (attention, this is not possible for all cells)
3. **Default** - if the respective value for the project is not known and no PHPP file is available or does not want to be used, these values are used for the simulation. So this is _not an input field_

In order to decide which of these options should be used in which order, there is a selection field from line 74 at PHPP import:

* "Nie PHPP Import Werte verwenden. Nur Direkteingabe und sonst Defaultwerte" --> "Never use PHPP import values. Only direct entry and otherwise default values"
* "Immer zuerst Direkteingabe verwenden, dann erst PHPP Import, sonst Defaultwerte" --> "Always use direct input first, then PHPP import first, otherwise default values"
* "Immer zuerst PHPP Import verwenden, falls vorhanden. Dann erst Direkteingabe, sonst Defaults" --> "Always use PHPP import first, if available. Then direct input first, otherwise defaults"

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
In the sections **"Building physics", "Building services" and "Demand side management"** the neighborhood data for energy efficiency as well as energy supply can be entered. For this purpose, the PHPP import, a direct entry or the default value can be used.
![](https://user-images.githubusercontent.com/80957185/112314720-a1fce800-8ca9-11eb-99fd-264a2b24a344.png)
<br>
Under **"Mobility"** the use of vehicles as well as the share of e-cars can be varied. By clicking on the button "Go to the input area of mobility" is referred to the sheet **"SIM "** in which the individual mobility data can be entered.
Under **"Go to region type selection field in the dashboard "** the individual variants can be simulated.
![](https://user-images.githubusercontent.com/80957185/112315020-f7d19000-8ca9-11eb-8285-4e3d59e744a9.png)
<br>
Window data such as areas, g-values or reduction factors can be entered under **"Solare Gewinne"**.
![image](https://user-images.githubusercontent.com/80960290/114039601-2d1dd680-9883-11eb-9787-b0e4d674836c.png)
<br>
With **"Skalierungsaktoren"** the loads can be scaled manually. Since the requirements are based on relevant standards, this can often be useful. For the internal heat and the user electricity, there is also the option of scaling on a usage-specific level, e.g. only scaling the user electricity for living.
![image](https://user-images.githubusercontent.com/80960290/114040032-84bc4200-9883-11eb-8c42-c908f8e5ebff.png)
<br>
Finally, **"Input Save/Load "** can be clicked on *"Inputs Save "* all project-specific inputs in the form of a .csv file. These data can be implemented afterwards by clicking on *"Load Inputs "* into a new file.

![](https://user-images.githubusercontent.com/80957185/112315432-6e6e8d80-8caa-11eb-9673-948e959ae8fa.png)
<br>