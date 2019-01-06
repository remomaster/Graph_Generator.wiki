Die Konsolenanwendung kann unter Windows mit `...> Graph_Generator_Konsolenanwendung.exe` aufgerufen werden.

Folgende Argumente sind verfügbar:
- '-h' Gibt Hilfe zu allen Argumenten aus
- '-v V' Generiert einen Graphen mit *V* Knoten
- '-e E' Generiert einen Graphen mit *E* Kanten
- '-g GI GA' Erstellt einen gewichteten Graphen mit gewichten zwischen *GI* (Inklusiv) und *GA* (Inklusiv)
- '-w WI WA' Erstellt einen Graphen mit minimalem Grad *WI* und maximalem Grad *WA* pro Knoten
- '-m' Erlaubt dem Graphen Multiedge zu besitzen
- '-s' Erlaubt dem Graphen Self-Loop zu besitzen
- '-z' Der Graph ist Zusammenhängend
- '-a S' Der Graph ist Zyklisch, wenn *S* = *ON* und Azyklisch, wenn *S* = *OFF*
- '-t' Der Graph ist ein Tree
- '-f F' Für das Format sind die Werte *AL* für Adjazenzlisten, *AM* für Adjazenzmatrix und *SOI* für das SOI-Format erlaubt

Es ist möglich Widersprüchliche Argumente anzugeben. Bitte beachtet, dass sich nicht alle Argumente kombinieren lassen.