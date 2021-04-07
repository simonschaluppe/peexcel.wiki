# Deutsch
Um einen Überblick über die Simulationsarchitektur zu erhalten wurde diese in Form eines Ablaufdiagrammes dargestellt.<br>
![](https://user-images.githubusercontent.com/80957185/113854431-29b11f00-979f-11eb-810b-47d659553aa9.png)<br>
Hierbei wird standardgemäß die Simulation über eine direkte Eingabe ins ["Input"](https://github.com/simonschaluppe/peexcel/wiki/sheetInput)-Blatt oder über den Import eines PHPP-Files in das ["PHPP-Import"](https://github.com/simonschaluppe/peexcel/wiki/sheetPHPP-Input)-Sheet gestartet. <br>
Diese Eingaben werden anschließend im ["SIM"](https://github.com/simonschaluppe/peexcel/wiki/sheetSIM)-Blatt übernommen und mit den CO2-Konversionsfaktoren aus dem Blatt ["CO2,PE"](https://github.com/simonschaluppe/peexcel/wiki/sheetCO2,PE) Ergänzt. <br>
Die Simulation wird zusätzlich mit den aus dem Blatt ["Energiesumme"](https://github.com/simonschaluppe/peexcel/wiki/sheetEnergiesumme) hinterlegten Nutzerprofilen ergänzt um die verschiedenen Gebäudetypen abzudecken.<br>
Die Berechnung wird nun durchgeführt und im Blatt ["Ergebnisse"](https://github.com/simonschaluppe/peexcel/wiki/sheetErgebnisse) als Zahlenwerte dargestellt. Zur übersichtlicheren Verwendung des Tools wurden zusätzlich die Ergebnisse als Infografiken im Blatt ["Dashboard"](https://github.com/simonschaluppe/peexcel/wiki/sheetDashboard) veranschaulicht.<br>
Im ["Dashboard"](https://github.com/simonschaluppe/peexcel/wiki/sheetDashboard) Widerum können einzelne Energieträger Zu- und Abgeschalten werden, um diverse Varianten zu Simulieren. So können Beispielsweise unterschiedliche [PV-Varianten](https://github.com/simonschaluppe/peexcel/wiki/sheetPV&Wind) mit unterschiedlichen [solaren Gewinnen](https://github.com/simonschaluppe/peexcel/wiki/sheetSolare_Gewinne) oder [Mobilitätskonzepte](https://github.com/simonschaluppe/peexcel/wiki/sheetMobilit%C3%A4t) und [Fahrverhalten](https://github.com/simonschaluppe/peexcel/wiki/sheetECars) durchsimuliert werden. <br>
Zuletzt können diese Einstellungen auch im Blatt ["Varianten"](https://github.com/simonschaluppe/peexcel/wiki/sheetVarianten) Abgespeichert werden um diese schnell Ändern und durchsimulieren zu können. Hierzu muss nur der gewünschte Wert angepasst und die Korrekte Einstellung im Dashboard getroffen werden und die Simulation kann für mehrere Varianten durchlaufen werden. <br>
Diese Simulation der Varianten wird anschließend im ["log"](https://github.com/simonschaluppe/peexcel/wiki/sheetlog)-Blatt aufgezeichnet um für Zukünftige Nutzer zu Dokumentieren.<br>

Für eine Detailliertere beschreibung der Zusammenhänge und Verknüpfungen zwischen den Blättern wird in die Zugehörigen Wiki-Einträge verwiesen<br>
  4.1 [Zustände](https://github.com/simonschaluppe/peexcel/wiki/corrZust%C3%A4nde)<br>
  4.2 [Wind Peak Shaving](https://github.com/simonschaluppe/peexcel/wiki/corrWind-Peak-Shaving)<br>
  4.3 [Mobilität](https://github.com/simonschaluppe/peexcel/wiki/corrMobilit%C3%A4t)<br>
  4.4 [Speicher](https://github.com/simonschaluppe/peexcel/wiki/corrSpeicher)<br>
  4.5 [Photovoltaik](https://github.com/simonschaluppe/peexcel/wiki/corrPV)<br>
  4.6 [Wärmebilanzen](https://github.com/simonschaluppe/peexcel/wiki/corrW%C3%A4rmebilanzen)<br><br>

# English
In order to get an overview of the simulation architecture it was presented in the form of a flowchart.<br>
![](https://user-images.githubusercontent.com/80957185/113854431-29b11f00-979f-11eb-810b-47d659553aa9.png)<br>
Here, by default, the simulation is started via a direct input into the ["Input"](https://github.com/simonschaluppe/peexcel/wiki/sheetInput) sheet or via the import of a PHPP file into the ["PHPP Import"](https://github.com/simonschaluppe/peexcel/wiki/sheetPHPP-Input) sheet. <br>
These inputs are then transferred to the ["SIM"](https://github.com/simonschaluppe/peexcel/wiki/sheetSIM) sheet and supplemented with the CO2 conversion factors from the ["CO2,PE"](https://github.com/simonschaluppe/peexcel/wiki/sheetCO2,PE) sheet. <br>
The simulation is additionally supplemented with the user profiles deposited from the ["Energy sum"](https://github.com/simonschaluppe/peexcel/wiki/sheetEnergiesumme) sheet to cover the different building types.<br>
The calculation is now performed and displayed as numerical values in the sheet ["Results"](https://github.com/simonschaluppe/peexcel/wiki/sheetErgebnisse). For a clearer use of the tool, the results were additionally illustrated as infographics in the sheet ["Dashboard"](https://github.com/simonschaluppe/peexcel/wiki/sheetDashboard).<br>
In the ["Dashboard"](https://github.com/simonschaluppe/peexcel/wiki/sheetDashboard) again, individual energy sources can be switched on and off to simulate various variants. For example, different [PV variants](https://github.com/simonschaluppe/peexcel/wiki/sheetPV&Wind) with different [solar gains](https://github.com/simonschaluppe/peexcel/wiki/sheetSolare_Gewinne) or [mobility concepts](https://github.com/simonschaluppe/peexcel/wiki/sheetMobilit%C3%A4t) and [driving behavior](https://github.com/simonschaluppe/peexcel/wiki/sheetECars) can be simulated. <br>
Finally, these settings can also be saved in the sheet ["Variants"](https://github.com/simonschaluppe/peexcel/wiki/sheetVarianten) to be able to quickly change and simulate them. To do this, only the desired value must be adjusted and the correct setting in the dashboard and the simulation can be run for multiple variants. <br>
This simulation of the variants is then recorded in the ["log"](https://github.com/simonschaluppe/peexcel/wiki/sheetlog) sheet to document for future users.<br>

For a more detailed description of the relationships and links between the sheets, please refer to the related wiki entries<br>
  4.1 [Conditions](https://github.com/simonschaluppe/peexcel/wiki/corrZust%C3%A4nde)<br>
  4.2 [Wind Peak Shaving](https://github.com/simonschaluppe/peexcel/wiki/corrWind-Peak-Shaving)<br>
  4.3 [Mobility](https://github.com/simonschaluppe/peexcel/wiki/corrMobilit%C3%A4t)<br>
  4.4 [Storage](https://github.com/simonschaluppe/peexcel/wiki/corrSpeicher)<br>
  4.5 [Photovoltaik](https://github.com/simonschaluppe/peexcel/wiki/corrPV)<br>
  4.6 [Heat Bilances](https://github.com/simonschaluppe/peexcel/wiki/corrW%C3%A4rmebilanzen)<br><br>