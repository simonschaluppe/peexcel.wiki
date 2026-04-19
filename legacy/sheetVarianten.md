# Deutsch
Das Blatt Varianten dient dem Abspeichern von Varianten und schnellen Umschalten zwischen verschiedenen Varianten zur Simulation. 
Durch Klicken auf den Button "Konfiguration aus Sim!6 hierher übernehmen" können die Eingaben in "Input", die Switches am "Dashboard" und die Ergebnisse daraus als eine Variante abgespeichert werden. Diese Werte befinden sich dann in Zeile 3. Will diese Variante abgelegt werden, muss in Zelle D6 die Zeile ausgewählt werden, in welche diese Variante abgelegt werden soll. Anschließend ist der Button mit dem Pfeil nach unten zu betätigen, um die Variante abzulegen/abzuspeichern.

Umgekehrt besteht auch die Möglichkeit eine zu einem früheren Zeitpunkt bereits abgelegte Variante erneut zu simulieren. Hierzu ist in Zelle D6 die Zeile auszuwählen, in welcher die Variante abgelegt ist, welche simuliert werden soll. Dann ist der Button mit dem Pfeil nach oben zu betätigen und die ausgewählte Variante wird in Zeile 3 kopiert. Um dann wirklich die Ergebnisse dieser Variante zu erhalten bzw. zu sehen, ist, wie in [1.2 Dashboard](https://github.com/simonschaluppe/peexcel/wiki/sheetDashboard) erläutert, "Input aus Varianten-Sheet" auszuwählen.

Zusätzlich besteht die Möglichkeit mehrere bereits abgelegte Varianten erneut zu simulieren. 

* Auf der einen Seite kann dies kann nötig sein, wenn z.B. das PV-Profil, welches in diesen Varianten verwendet wurde, mit neuen Werten überschrieben wurde. 
* Auf der anderen Seite dadurch, dass alle Zellen unterhalb von Zeile 9 bzw. alle Zellen ab Spalte H ausschließlich Werte, also keine Formeln enthalten. So besteht die Möglichkeit eine abgespeicherte Variante händisch mehrmals zu kopieren und die zu ändernden Werte anzupassen. Besonders bei mehreren Sensitivitätsvarianten kann dies eine Zeitersparnis bringen.

Prinzipiell ist hier zu beachten, dass sich die Ergebnisse dadurch noch nicht aktualisieren. Es ist aber auch keine Umschaltung am Dashboard notwendig. Sondern ist hier in den Zellen A6 und A7 der Zeilenbereich mit den zu simulierenden Varianten auszuwählen und dann der Button "Berechnen von Zeile bis Zeile" zu drücken.

![](https://user-images.githubusercontent.com/80957185/116845590-82c97280-abe6-11eb-830c-b6b0bc043594.png)
<br><br>


# English
The Variants sheet is used to quickly switch between different variants. A variant can be saved by clicking on the "Transfer configuration from Sim!6 here" button. Afterwards, the "Calculate from line to line" button can be used to select the variants that are to be calculated and simulated. This serves the fast overview of the results of various variants.
![](https://user-images.githubusercontent.com/80957185/116845590-82c97280-abe6-11eb-830c-b6b0bc043594.png)
<br><br>