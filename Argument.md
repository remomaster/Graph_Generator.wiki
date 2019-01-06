Die Konsolenanwendung kann unter Windows mit `...> Graph_Generator_Konsolenanwendung.exe` aufgerufen werden. `Defaultwerte sind nach dem Argument`

Folgende Argumente sind verfügbar:
- `-h` Gibt Hilfe zu allen Argumenten aus
- `-v V` `5-200` Generiert einen Graphen mit *V* Knoten
- `-e E` `random` Generiert einen Graphen mit *E* Kanten
- `-g GI GA` `nicht gewichtet` Erstellt einen gewichteten Graphen mit gewichten zwischen *GI* (Inklusiv) und *GA* (Inklusiv)
- `-w WI WA` `random` Erstellt einen Graphen mit minimalem Grad *WI* und maximalem Grad *WA* pro Knoten
- `-m` `keine Multiedge` Erlaubt dem Graphen Multiedge zu besitzen
- `-s` `keine Self-Loop` Erlaubt dem Graphen Self-Loop zu besitzen
- `-z` `random Zusammenhängend oder nicht` Der Graph ist Zusammenhängend
- `-a S` `random ON or OFF` Der Graph ist Zyklisch, wenn *S* = *ON* und Azyklisch, wenn *S* = *OFF*
- `-t` `random Tree oder nicht` Der Graph ist ein Tree
- `-f F` `SOI-Format` Für das Format sind die Werte *AL* für Adjazenzlisten, *AM* für Adjazenzmatrix und *SOI* für das SOI-Format erlaubt

Es ist möglich Widersprüchliche Argumente anzugeben. Bitte beachte, dass sich nicht alle Argumente kombinieren lassen.