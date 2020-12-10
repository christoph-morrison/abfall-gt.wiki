# SQL Statements
```
-- Betroffene Straßen an einem benannten Abholtag (distinkt)
SELECT DISTINCT app.`datetime` AS 'Datum', str.name AS 'Angefahrene Straßen' FROM `appointments` AS app
JOIN streets AS str ON app.street_id = str.id
WHERE app.`datetime` = '2020-12-10 07:00:00'

-- Anzahl betroffener Straßen an einem benannten Abholtag
SELECT `datetime` AS 'Datum', COUNT(DISTINCT app.street_id) AS 'Angefahrene Straßen' FROM `appointments` AS app
WHERE `datetime` = '2020-12-10 07:00:00'

-- Anzahl betroffener Straßen gruppiert nach Abholungstermin (distinkt)
SELECT `datetime` AS 'Datum', COUNT(DISTINCT app.street_id) AS 'Angefahrene Straßen' FROM `appointments` AS app
GROUP BY `datetime`;
```