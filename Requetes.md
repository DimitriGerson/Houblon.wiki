Récupérer les dernières données pour chaque pièces
SELECT m.chambre, m.type, m.valeur, m.timestamp
FROM mesures m
JOIN (
    SELECT chambre, type, MAX(timestamp) AS ts
    FROM mesures
    GROUP BY chambre, type
) latest
ON m.chambre = latest.chambre
AND m.type = latest.type
AND m.timestamp = latest.ts;