## Installation

Dieser Artikel beschreibt detailiert die Installation der Casio Begleitanwendung für Windows, das Verbinden des Taschenrechners mit dem Computer und der Begleitanwendung, sowie die Übertragung der heruntergeladenen Programme der Casio Programmsammlung auf den Taschenrechner; letzteres kann auch von GTR zu GTR erfolgen.

#### 0. Voraussetzungen

* Windows Computer mit Administratorzugang und Internetzugriff
* Casio GTR der Serie fx-8960G oder fx-8960GII
* Mini-USB auf USB-A Verbindungskabel
* dreipoliges 2,5 mm Klinkenkabel (für GTR zu GTR)

#### 1. Casio Begleitanwendung

1. [Support Software](https://edu.casio.com/forteachers/er/software/) Seite von Casio in einem Webbrowser aufrufen.
2. Lizensbedingungen durch Klicken auf `I have read and agreed on the terms and conditions.` aktzeptieren.
3. Begleitanwendung unter dem Punkt `Program Link Software(FA-124)` durch Kicken auf `Download Version 2.04(for Windows)` herunterladen.
4. Heruntergeladenes ZIP-Archiv `fa124_inst_204_2.zip` öffnen und die enthaltene Datei `CASIO FA-124.exe` durch Doppelklick ausführen.
5. Dem Installationsassistenten folgen ([Fotostrecke](https://github.com/DesertCookie/casio-application-collection/blob/master/wiki/images/fotostrecke-fa-124-installationsassistent.md)).

*Hinweis: Während der Installation versucht der Assistent eine Gerätetsoftware (siehe [Bild](https://github.com/DesertCookie/casio-application-collection/blob/master/wiki/images/fa-124-installationsassistent_07.png)) zu installieren. Diese Muss zwangsläufig installiert werden, damit der GTR vom Computer erkannt wird!*

#### 2. GTR mit Begleitanwendung verbinden

1. `CASIO FA-124` starten.
2. Den GTR mit Hilfe des Mini-USB auf USB-A Verbindungskabels mit dem Computer verbinden.
3. Auf dem GTR folgende Einstellung übernehmen:  
`Connection Mode: DataTrans` (Taste `F1`)
4. In der Begleitanwendung Schaltfläche `Connect` anklicken (erstes Icon im Unterfenster `Calculator`).
5. Auf Beendigung des Synchronisierungsprozesses warten.

Durch den Massenspeicher des GTR, sowie den lokalen Speicher auf dem Computer kann über die dargestellten Verzeichnisbäume in den beiden Unterfenstern `Calculator` und `FA-124` navigiert werden. Dateien lassen sich per Drag'n'Drop verschieben.  
Zum Trennen der Verbindung kann in der Begleitanwendung die Schaltfläche `Disconnect`, oder auf dem GTR die Taste `AC/on` betätigt werden.

Eine detailiertere Einführung in den Umgang mit FA-124 kann [hier](https://github.com/DesertCookie/casio-programmsammlung/wiki/fa-124) gefunden werden.

#### 3. Programme installieren

1. Gewünschtes Programmset aus den [Downloads](https://github.com/DesertCookie/casio-programmsammlung/releases) oder aus der [Programmliste](https://github.com/DesertCookie/casio-programmsammlung/wiki/home#programmliste) herunterladen.
2. Heruntergeladene G2R-Datei per Drag'n'Drop auf `FA-124` im Unterfenster `FA-124` fallenlassen.
3. Das nun unter `FA-124` hinzugekommene Image erweitern.
4. Per Drag'n'Drop die enthaltenen Programme auf den Taschenrechner übertragen.

*Hinweis: Werden die importierten G2R-Dateien gelöscht (beispielsweise beim Bereinigen des Download-Ordners) kann es zu Problemen kommen. Die Begleitanwendung zeigt das Image weiterhin an, kann die Datei aber nicht mehr finden. Um diesen Problem zu umgehen ist es ratsam die heruntergeladenen G2A-Dateien im Standardverzeichnis der Begleitanwendung zu speicher: `C:/Users/<name>/Dokumente/CASIO/FA-124`!*

#### Alternativ: Von GTR zu GTR

1. Auf beiden GTR das Hauptmenü öffnen (Taste `MENU`).
2. Auf beiden GTR das Untermenü `LINK` betreten (Taste `E`).
3. Folgende Einstellungen übernehmen:  
   `Cable Type: 3pin`  
   `Wakeup: On`  
   `Capture: Memory`
4. Auf dem empfangenden GTR den Empfangsmodus einschalten (Taste `F2`).
5. Auf dem sendenden GTR in den Transfermodus schalten (Taste `F1`).
6. Den Hauptspeicher (`Main Memory`) betreten (Taste `F1`).
7. In den Selektionsmodus wechseln (Taste `F1`).
8. In den Ordner `<PROGRAM>` navigieren.
9. Mit `SEL` alle zu übertragenden Programme auswählen (Taste `F1`).
10. Übertragung mit `TRAN` starten (Taste `F6`).
11. Übertragungsanweisung bestätigen (Taste `F1`).
12. Auf Beendigung des Übertragungsprozesses warten.

*Hinweis: Auf dem empfangenden GTR bereits existierende Programme können nach Bestätigung auf dem sendenden GTR einfach überschrieben werden.*
