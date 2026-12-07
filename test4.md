FULL GUIDE — Accounts whose descriptive value is the ORC_KEY (Map Descriptive Field was unset when they were provisioned)

WHAT'S VERIFIED AND WHAT ISN'T

Verified from Oracle sources:
- ORC.ORC_TOS_INSTANCE_KEY is the account's descriptive value. Account VO Javadoc: "the value set in ORC_TOS_INSTANCE_KEY i.e Account Descriptive Field". tcProvisioningOperationsIntf.getProcessInstanceData returns it as "Process Instance.Descriptive Data".
- It is configured on the process definition, not the form: Design Console → Process Definition → Map Descriptive Field (dev guide Table 2-1: "select a field that will be used as an identifier of the process definition after an instance is assigned to a resource object"). That dialog writes TOS_INSTANCE_SRC_FIELD; at provisioning the mapped field's value is copied into ORC_TOS_INSTANCE_KEY.
- The mapping is applied at creation. Changing it later does not rewrite existing rows.
- There is no documented API to backfill it. The interface has a getter (getProcessInstanceData) and no setter; its update-style methods are updateTask, updateProcessDefinitionName, setTasksCompletedManually.

From your own data, not from documentation:
- Accounts created before the mapping are carrying ORC_KEY as their descriptive value.
- UD_RIMIAR_LOGIN holds the LANID and is the value they should carry.

Everything below assumes those two observations. The predicates are built on them deliberately.

STEP 0 — Ground rules

- Do this in UAT before production if you can.
- Any UPDATE against ORC is a direct write outside the engine. It is not documented as supported. Take the backup in Step 4, work in a quiet window, and purge caches afterwards. If you want cover, paste the UPDATE into an SR and get Oracle to sanction it first — that is a one-question SR.
- Never test provisioning behaviour by writing USR or ORC directly; that bypasses orchestration and tells you nothing about the engine.

STEP 1 — Confirm the physical names before anything else

  SELECT owner, table_name FROM all_tables WHERE table_name LIKE 'UD_RIMIAR%';

  SELECT column_name, data_type
  FROM   all_tab_columns
  WHERE  table_name = 'UD_RIMIAR'
  ORDER  BY column_id;

  SELECT column_name FROM all_tab_columns
  WHERE  table_name = 'OIU'
    AND  column_name IN ('USR_KEY','ORC_KEY','POL_KEY','OIU_PROV_MECHANISM');

If the OIU check does not return USR_KEY and ORC_KEY, stop and send me that output — the user-join in Step 2 depends on them.

STEP 2 — Scope the affected population

Count, for this form only:

  SELECT COUNT(*) AS affected
  FROM   orc o
  WHERE  o.orc_tos_instance_key=***
    AND  EXISTS (SELECT 1 FROM ud_rimiar f WHERE f.orc_key = o.orc_key);

Detail, with the value each row should get:

  SELECT o.orc_key,
         o.orc_tos_instance_key AS wrong_value,
         f.ud_rimiar_login      AS should_be_lanid,
         u.usr_login, u.usr_status,
         p.pkg_name
  FROM   orc o
  JOIN   ud_rimiar f ON f.orc_key = o.orc_key
  JOIN   oiu       ON oiu.orc_key = o.orc_key
  JOIN   usr u     ON u.usr_key  = oiu.usr_key
  JOIN   pkg p     ON p.pkg_key  = o.pkg_key
  WHERE  o.orc_tos_instance_key=***
    AND  f.ud_rimiar_login IS NOT NULL
  ORDER  BY u.usr_login;

Estate-wide scan, to find every other process with the same original misconfiguration:

  SELECT p.pkg_name, COUNT(*) AS affected
  FROM   orc o JOIN pkg p ON p.pkg_key = o.pkg_key
  WHERE  o.orc_tos_instance_key=***
  GROUP  BY p.pkg_name
  ORDER  BY affected DESC;

Save the detail output. It is both your work list and your rollback reference.

STEP 3 — Try the zero-risk remediation on one account first

Pick one affected orc_key. In Identity Self Service, open that user → Accounts → Modify Account → Save without changing anything. If nothing changes, edit a harmless field, save, then set it back and save again.

Re-check that one row:

  SELECT orc_key, orc_tos_instance_key FROM orc WHERE orc_key = &orc_key;

I have no documentation saying a form save recomputes the descriptive value. This is an experiment. If the value becomes the LANID, you have a UI/API remediation path and can stop before Step 4. If it stays as the ORC_KEY, the UI route is ruled out and SQL backfill is the only remaining option.

STEP 4 — SQL backfill, scoped narrowly

Use only the ORC_KEY-fallback predicate. Do not backfill on "value doesn't match LANID": that would also overwrite accounts whose descriptive value was legitimately set to something else.

Backup first:

  CREATE TABLE orc_descriptive_backup AS
  SELECT * FROM orc WHERE orc_tos_instance_key=***

Backfill:

  UPDATE orc o
  SET    o.orc_tos_instance_key =
           (SELECT f.ud_rimiar_login FROM ud_rimiar f WHERE f.orc_key = o.orc_key)
  WHERE  o.orc_tos_instance_key=***
    AND  EXISTS (SELECT 1 FROM ud_rimiar f
                 WHERE  f.orc_key = o.orc_key
                   AND  f.ud_rimiar_login IS NOT NULL);

Then, in the same session before committing:

1. Compare the reported "rows updated" with the Step 2 count. They must match. If they don't, ROLLBACK and find out why before doing anything else.
2. Re-run the Step 2 count — it should return 0.
3. Spot-check five rows from your saved work list:

     SELECT orc_key, orc_tos_instance_key FROM orc
     WHERE  orc_key IN (&orc1, &orc2, &orc3, &orc4, &orc5);

4. Only then COMMIT.

Rollback if needed:

  UPDATE orc o
  SET    o.orc_tos_instance_key =
           (SELECT b.orc_tos_instance_key FROM orc_descriptive_backup b
            WHERE b.orc_key = o.orc_key)
  WHERE  EXISTS (SELECT 1 FROM orc_descriptive_backup b WHERE b.orc_key = o.orc_key);
  COMMIT;

STEP 5 — Post-change verification

- Run PurgeCache, then restart the OIM managed server. The descriptive value is read through cached metadata paths, so skip this and you'll think the backfill failed.
- In Self Service, open a few remediated users and confirm the account now displays the LANID instead of a number.
- If you use certifications, check that the account name renders correctly there too — that's one of the places this value surfaces.
- Provision one brand-new account on the same process and check:

    SELECT orc_key, orc_tos_instance_key FROM orc WHERE orc_key = &new_orc_key;

  It must show the LANID. If it still shows the ORC_KEY value, the Map Descriptive Field change is not on the definition actually being instantiated. Compare the account's pkg_name (Step 2 detail) against the definition you edited — a second definition or a stale default is the usual explanation.

STEP 6 — Two gotchas that will bite you later if ignored

- The form-side override. The Account VO Javadoc says that if a process form field carries the property AccountName = true, that field's value is used as the account's unique name instead of the ORC_TOS_INSTANCE_KEY value. I could not find that property documented anywhere in the 12.2.1.4 admin or developer guides, so treat its UI location as unknown. Practical consequence: if some accounts display correctly despite a bad ORC value, this override may be masking the problem rather than the mapping being correct.
- Repeatability. Any process that was ever provisioned without Map Descriptive Field set will have produced the same ORC_KEY-valued rows. The estate-wide scan in Step 2 is the cheapest way to find them all now, rather than rediscovering this one application at a time.

DECISION POINT

This value is descriptive. If nothing in your integrations, reports or certifications depends on it, fixing only new accounts and leaving history alone is a legitimate zero-risk outcome. Run Step 4 only if the display or a downstream consumer genuinely needs the LANID on old accounts.