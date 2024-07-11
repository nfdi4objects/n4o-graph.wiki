Das Rückgabeformat der öffentlichen Cypher-API sollte möglichst einfach Maschinenlesbar verarbeitbar sein und muss daher spezifiziert werden. Hier eine Analyse des [Neo4J result format](https://neo4j.com/docs/http-api/current/result-formats/) und daraus entwickelt ein eigenes, vereinfachtes Format:

Array `results` enthält die Ergebnisse (Array weil mehrere Queries zusammen geschickt werden können, soll das erlaubt sein oder reicht eine Query? Beispiel `MATCH (n) RETURN n LIMIT 2; MATCH (x)-[e]->(y) RETURN e LIMIT 1;`) Falls nur eine Query pro Anfrage unterstützt wird, könnte stattdessen der Rückgabewert direkt das Ergebnisarray sein.

Jedes Ergebnis besteht aus den Arrays `columns` (Rückgabefelder) und `row` (Inhalt). Falls die Reihenfolge der Felder nicht relevant ist, könnte die Namen der Rückgabefelder auch direkt als Keys eines Objekt zurückgeliefert werden. Beispiel `MATCH (n) RETURN n LIMIT 2`:

~~~json
[
  { "n": ... },
  { "n": ... }
]
~~~

Pro Wert gibt es zusättlich das Feld `meta` mit `elementId` und `type`.