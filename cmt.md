-- every account for that user, all columns, so nothing is assumed
SELECT * FROM oiu WHERE usr_key = 352141;

-- the status the UI reads for each
SELECT i.oiu_key, i.app_instance_key, i.orc_key, i.obi_key,
       o.ost_status, o.ost_update
FROM   oiu i
LEFT   JOIN ost o ON o.ost_key = i.ost_key
WHERE  i.usr_key = 352141
ORDER  BY i.oiu_key;
