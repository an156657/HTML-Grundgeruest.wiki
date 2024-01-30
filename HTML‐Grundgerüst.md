# HTML-Grundgerüst

## Rahmen einer jeden HTML-Seite

Jedes HTML-Dokument gibt sich dem Browser gegenüber mit der Zeile
`<!DOCTYPE html>`
als HTML-Seite zu erkennen.

Die gesamte HTML-Seite wird mit dem öffenden HTML-Tag `<html>` und dem schließenden `</html>` eingerahmt.

Zwischen dem `<head>` und dem `</head>` wird der Titel und der Verweis auf die CSS-Datei verlinkt. In der CSS wird das Aussehen definiert. 
`<link rel="stylesheet" href="stylesheet.css">` verlinkt die CSS-Datei.

Zwischen `<titel>` und `</titel>` wird die Beschriftung des Browserfensterreiters definiert.

Zwischen `<body>` und `</body>` steht alles, was im Browserfenster sichtbar sein soll.

Zwischen `<h1>` und `</h1>` wird die Überschrift der Größe 1 bestimmt.

Zwischen `<img>` und `</img>` wird ein Bild verlinkt, das auf der Seite angezeigt werden soll.




Im Head wird der Titel der Seite festgelegt. Im Head wird alles, was auf der Seite nicht angezeigt werden soll geschrieben.
`<head>` 
`<titel>` ... `</titel>`
`</head>`

Im Head wird auch `<link rel="stylesheet" href="stylesheet.css">` eingefügt. In der css wird das Aussehen definiert.
`<head>` 
`<titel>` ... `</titel>`
`<link rel="stylesheet" href="stylesheet.css"`
`</head>`

Der Text, der auf der Seite angezeigt werden soll wird zwischen dem öffenden Body `<body>` und dem schließenden `</body>`geschrieben.
