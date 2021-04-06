# Deutsch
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
# English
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