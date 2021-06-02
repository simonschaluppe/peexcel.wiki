In diesem Kapitel werden die Bedienung und Funktion des Variantentools bzw. der einzelnen Cluster zur Variantenerstellung erklärt.

# Deutsch
## Variantentool

Folgende Tabellenblätter werden hierfür benötigt:

* ClusterÜbersicht
* ClusterHilfe
* Varianten

![sheetnames](https://user-images.githubusercontent.com/66670686/120550029-a144a880-c3f4-11eb-855c-f65b7d928d18.PNG)

### ClusterÜbersicht
_Erklärung zu Sets, Eingabe und Anzahl der Varianten_

Im Blatt ClusterÜbersicht befindet sich links der Teil Basis. Rechts davon sind aufzählend aufgereiht die einzelnen Cluster 1-7 abgebildet.
![Clusterübersicht1](https://user-images.githubusercontent.com/66670686/120550049-a86bb680-c3f4-11eb-95a0-f9e50d6fa013.png)

In folgendem Bild wird Basis und Cluster 1 und alle zugehörigen Funktionen näher erklärt:
![Clusterübersicht](https://user-images.githubusercontent.com/66670686/120550055-aace1080-c3f4-11eb-8077-f6850bdabac4.png)

Basis zeigt die Namen der Sets und die dazugehörenden Parameter inklusive Parameterwert. Hier werden die Werte aus Input zugeordnet. Die einzelnen Sets sind zusammengehörige Parameter, welche farblich gekennzeichnet sind (grün).

In Cluster 1 gibt es drei Bereiche:
* Parameterwerte (rot)
* Eingabefeld für Variationen (blau)
* Einstellung Set einzeln oder gesamt (orange)

Ganz links in Cluster 1 befinden sich die Parameterwerte bzw. Basiswerte für in dem Fall Cluster 1. Rechts davon befindet sich das Eingabefeld, in welchem die einzelnen Parameter nach Belieben variiert werden können. Hier kann mit _Von_ und _Bis_ inklusive _Step_ angenommen werden, wie viele Variationen ein Parameter annehmen soll. Die Einstellungen am Anfang jedes Sets definieren, ob das jeweilige Set einzelnen oder gesamt als Set variiert werden soll. Einzeln bedeutet, dass die Parameter innerhalb des Sets auch miteinander variiert werden. Dadurch steigt die Anzahl der Varianten schnell stark an.

Beim Set Switch ist die Eingabe etwas anders. Hier können einige Parameter nur die Werte TRUE und FALSE annehmen. Die Variation dieser ist dadurch auf 2 Variationen pro Parameter begrenzt und wird über die roten Felder mit einem "x" gesteuert.

![sw](https://user-images.githubusercontent.com/66670686/120550056-abff3d80-c3f4-11eb-9d78-6fb3cd36fa68.png)

Unter jedem Cluster befindet sich so eine Box:
![Box Anzahl](https://user-images.githubusercontent.com/66670686/120550064-ad306a80-c3f4-11eb-8db2-022cd4d2971d.png)

Hier wird angezeigt, wie viele Varianten durch die vorgenommene Einstellung entstehen würden. Bzw. wird ersichtlich, bei welchen Sets die Einstellung für einzeln vorgenommen wurde. FALSE = Parameter nicht einzeln, wobei bei Set Heizen/Kühlen einzeln variiert wird.

_Erklärung zu Buttons und deren Funktionen_

Folgende Funktionen und Buttons sind für alle 7 Cluster vollkommen gleich:

![clusterbuttons](https://user-images.githubusercontent.com/66670686/120550070-ae619780-c3f4-11eb-8b97-7d5ec057ee37.png)

Bei Basis sind folgende Buttons integriert:
![basisbuttons](https://user-images.githubusercontent.com/66670686/120550072-af92c480-c3f4-11eb-8f45-600a96643d00.png)
* Schrittgröße festlegen: Man kommt zum richtigen Feld im Excel um die Liste der Schrittgröße zu erweitern bzw. zu bearbeiten
* Alle Cluster Berechnen: Diesen Button gibt es ebenso im Blatt Varianten, damit werden alle Cluster berechnet. Dazu später mehr.
* Basiswerte aus Input: Überträgt die Basiswerte aus Basis in alle Cluster (Vorsicht, wenn man hier schon eine Änderung vorgenommen hat oder eine neue Basis zugeordnet hat)

### ClusterHilfe
Dieses Blatt dient nur als Übertrag des Index und für die Berechnung der Varianten. Hier muss und darf nicht geändert werden.

### Varianten
In diesen Blatt werden alle möglichen Varianten bzw. Parameterzusammenstellungen gesammelt und benannt.
![varianten1](https://user-images.githubusercontent.com/66670686/120550092-b588a580-c3f4-11eb-88c5-a8a40d06b010.png)

Der blaue Bereich ist dazu da, um die hier definierten Zeilen zu simulieren. Dazu gibt man an von welcher und bis zu welcher Zeile simuliert werden soll. Nach dem Betätigen des Buttons _Berechnen von Zeile bis Zeile_ werden die jeweiligen Varianten simuliert und die Ergebnisse rechts ab Spalte GW abgespeichert.
![ergebniss](https://user-images.githubusercontent.com/66670686/120550088-b3bee200-c3f4-11eb-85aa-c29e2ee7b762.png)

Der rote Bereich definiert einige Varianten, welche hier gespeichert werden können. Diese müssen jedoch händisch von den Clusterberechnungen hochkopiert werden oder eingetragen werden. Auch die Benennung findet händisch statt.

Der violette Bereich definiert 20 Basisvarianten, welche selbst definiert werden können. hier findet dieselbe Vorgangsweise statt wie zuvor für den roten Bereich beschrieben.

AB Zeile 45 werden Varianten aus den zuvor vorgenommenen Parametervariationen erstellt. Es kann hierzu der Button _Berechnen_ in jedem Cluster verwendet werden oder der Button _Alle Cluster Berechnen_ über den Basiswerten oder im Blatt Varianten verwendet werden, um alle Cluster auf einmal zu berechnen. Sollte ein Cluster leer sein oder keine Änderung vorgenommen worden sein, wird lediglich eine Zeile mit dem Titel "Cluster X ist leer" erstellt und zum nächsten Cluster übergegangen.

![varianten](https://user-images.githubusercontent.com/66670686/120550075-b0c3f180-c3f4-11eb-93af-7f6125d440c7.png)

! WICHTIG ! Wenn der Button _Alle Cluster Berechnen_ aktiviert wird, werden alle vorherigen Varianten ab Zeile 45 gelöscht. Hier wird das Makro _clear_variantensheet_ aktiviert. Dies kann in VBA einfach deaktiviert werden. 
Das Variantensheet ab Zeile 45 kann auch händisch mit dem Button _Clear_ gesäubert werden.

## Vorgangsweise um eine Variante zu erstellen und danach zu berechnen:

1. Parametervariationen und Schrittgröße (Step) in den jeweiligen Clustern in Blatt ClusterÜbersicht eintragen
2. Excel Berechnen, um die Anzahl an Varianten unter jeden Cluster sehen zu können (es empfiehlt sich das automatische Berechnen auf manuell zu schalten)
3. Wenn alles passt: Button _Berechnen_ oder Button _Alle Cluster Berechnen_
4. In Blatt Varianten Zeile(n) auswählen, die simuliert werden sollen und auf Button _Berechnen von Zeile bis Zeile_ klicken
5. Ergebnisse ab Spalte GW kontrollieren


# English