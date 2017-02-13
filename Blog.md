## Neuen Post anlegen

Erstelle eine Text-Datei im Ordner 

**news/_posts/** 

mit dem Namensformat

**[Jahr]-[zweistelliger Monat]-[zweistelligere Tag]-[Datei-Titel].md**

Der Datei-Titel darf keine Umlaute, Emojis oder ähnliches enthalten, aus Kleinbuchstaben bestehen und anstelle von Leerzeichen muss das Minus "-" verwendet werden.

Beispiel: **news/_posts/2015-07-05-Ergebnisse-der-Coding-da-Vinci-Preisverleihung.markdown**

Am Anfang in der Datei muss ein Textblock mit den Metainformationen, dann folgt der Inhalt.

## Blogpost-Bilder

Bilder zum Blogpost sollen in den Pfad 
**/img**
gelegt und zu git hinzugefügt werden.
Diese können dann in Metainformationen als ein Hauptbild oder im Text verwendet werden. (siehe unten)

Keine zu großen Dateien (maximal 1 MB) hochladen, bitte bedenke dass die Blogposts auch über langsame Mobilverbindungen gelesen werden.

## Blogpost-Metainformationen

Die Metainformation müssen am Anfang der Datei stehen und von zwei Zeilen mit "---" umschlossen werden.
```
---
author: Petra Musterfrau
date: 2015-12-01 10:42:49
image:
  src: /files/blog/2015/12/dateiname.png
  title: Kurze Bildbeschreibung
  license: Wird in einer Zeile unter dem Bild angezeigt
title: "Hier steht der Titel des Posts (bitte nicht mehr als 90 Zeichen)"
layout: post
---
```

### author
Der Name des/r Autor/in

`Petra Musterfrau`

### date
Das Datum des Blogposts
**[vierstelliges Jahr]**-**[zweistelliger Monat]**-**[zweistelliger Tag]** **[zweistellige Stunde]**:**[zweistellige Uhrzeit]**:**[zweistellige Sekunde]**

z.B. `2015-12-01 13:37:00`

Das Datum am besten immer 2-3 Stunden vordatieren um Probleme mit der Veröffentlichung zu umgehen. Manchmal stimmt die Zeit auf dem eigenen Rechner nicht mit der Zeit auf dem Server überein.

### image src
Die Pfad oder die Url des Bildes

z.B. `/img/dateiname.png`

Bitte _nicht_ die volle Adresse angeben (http:/codingdavinci.de/img/dateiname.png) für lokale Bilder angeben, da sonst bei https://codingdavinci.de die Datei eben nicht über https übertragen wird.

### image title
Dieser Text wird beim Mouse-Over gezeigt und blinden Menschen vorgelesen.

Bitte _nicht_ nur den Dateinamen z.B. "OERcamp-Logo-300px.jpeg" eintragen, sondern eine kurze Beschreibung was auf dem Bild zu sehen ist z.B. `"OERCamp Logo"`.

### image license
Wird in einer Zeile unter dem Bild angezeigt, kann Markdown enthalten.

z.B.
`"[CC BY-NC 2.0](https://creativecommons.org/licenses/by-nc/2.0/), Leif Hinrichsen via [flickr](https://www.flickr.com/photos/leifhinrichsen/15084392262/)"`

oder z.B.
`"CC BY 2.0 Awesome Image by fotografiona"`

### title
Der Titel des Blogposts. Dieser wird auch von Social Media wie Twitter als Text zum Link angezeigt. Deshalb ist eine Länge von maximal 80-90 Zeichen günstig (damit Links und "via @okfnde" etc. mit in einen Tweet passen).

### layout: post
Sagt Jekyll welches Layout verwendet wird. Muss immer angegeben werden und der Wert muss immer `post` sein.

## Blogpost-Text

Der Text kann in Markdown und/oder HTML verfasst werden.