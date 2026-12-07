# OIM 12c — Fixing accounts whose descriptive value is the ORC_KEY

**Scope:** accounts provisioned before *Map Descriptive Field* was set on the process definition, so `ORC.ORC_TOS_INSTANCE_KEY` holds the account's own `ORC_KEY` instead of the LANID stored in `UD_RIMIAR.UD_RIMIAR_LOGIN`.

---

## 1. What this column is

| Claim | Status | Source |
|---|---|---|
| `ORC_TOS_INSTANCE_KEY` is the account's descriptive value ("Account Descriptive Field") | Doc-verified | `Account.getAccountDescriptiveField()` Javadoc |
| It is exposed to APIs as "Process Instance.Descriptive Data" | Doc-verified | `tcProvisioningOperationsIntf.getProcessInstanceData()` Javadoc |
| The source field is chosen on the **process definition**, via the **Map Descriptive Field** button in Design Console | Doc-verified | Dev guide, Table 2-1 "Fields of the Process Definition Form" |
| That dialog writes `TOS_INSTANCE_SRC_FIELD`; the mapped field's runtime value is copied into `ORC_TOS_INSTANCE_KEY` at provisioning | Doc-verified (mapping) + mechanism | Dev guide §2.3; your DM export shows `TOS_INSTANCE_SRC_FIELD` |
| Changing the mapping later does **not** rewrite existing rows | Doc-consistent; confirm by test | — |
| There is **no documented API setter** for the descriptive value | Verified by method list | `tcProvisioningOperationsIntf` has `getProcessInstanceData` only |
| Affected rows carry `ORC_KEY` as the descriptive value | **Your observation**, not documented | Your data |
| `UD_RIMIAR_LOGIN` holds the LANID | **Your statement** | Your data |

> The "engine falls back to ORC_KEY when nothing is mapped" behaviour is an inference from your data, not a documented behaviour. The predicates below are built on it because you confirmed it.

---

## 2. Ground rules

- Do UAT before production.
- Any `UPDATE` against `ORC` is a direct write outside the engine and is **not documented as supported**. Take the backup in Step 4, work in a quiet window, purge caches afterwards. For cover, paste the `UPDATE` into an SR and get Oracle to sanction it.
- Never test provisioning behaviour by writing `USR` or `ORC` directly — that bypasses orchestration and proves nothing about the engine.
- Run everything from the file, not retyped from chat.

---

## 3. Step 1 — Confirm physical names

```sql
SELECT owner, table_name FROM all_tables WHERE table_name LIKE 'UD_RIMIAR%';

SELECT column_name, data_type
FROM   all_tab_columns
WHERE  table_name = 'UD_RIMIAR'
ORDER  BY column_id;

SELECT column_name FROM all_tab_columns
WHERE  table_name = 'OIU'
  AND  column_name IN ('USR_KEY','ORC_KEY','POL_KEY','OIU_PROV_MECHANISM');
```

If the last query does not return `USR_KEY` and `ORC_KEY`, stop — the user join in Step 2 depends on them.

---

## 4. Step 2 — Scope the affected population

### 4a. Count, this form only

```sql
SELECT COUNT(1) AS affected
FROM   orc o
WHERE  o.orc_tos_instance_key = TO_CHAR(o.orc_key)
  AND  EXISTS (SELECT 1 FROM ud_rimiar f WHERE f.orc_key = o.orc_key);
```

### 4b. Detail, with the value each row should get

Save this output: it is your work list and rollback reference.

```sql
SELECT o.orc_key,
       o.orc_tos_instance_key AS wrong_value,
       f.ud_rimiar_login      AS should_be_lanid,
       u.usr_login,
       u.usr_status,
       p.pkg_name
FROM   orc o
JOIN   ud_rimiar f ON f.orc_key = o.orc_key
JOIN   oiu       ON oiu.orc_key = o.orc_key
JOIN   usr u     ON u.usr_key  = oiu.usr_key
JOIN   pkg p     ON p.pkg_key  = o.pkg_key
WHERE  o.orc_tos_instance_key = TO_CHAR(o.orc_key)
  AND  f.ud_rimiar_login IS NOT NULL
ORDER  BY u.usr_login;
```

### 4c. Same misconfiguration anywhere else in the estate

```sql
SELECT p.pkg_name, COUNT(1) AS affected
FROM   orc o JOIN pkg p ON p.pkg_key = o.pkg_key
WHERE  o.orc_tos_instance_key = TO_CHAR(o.orc_key)
GROUP  BY p.pkg_name
ORDER  BY affected DESC;
```

---

## 5. Step 3 — Zero-risk test on one account first

Pick one affected `orc_key`. In Identity Self Service: user → Accounts → Modify Account → Save (no change). If nothing happens, edit a harmless field, save, revert, save again.

```sql
SELECT orc_key, orc_tos_instance_key FROM orc WHERE orc_key = &orc_key;
```

No documentation says a form save recomputes the descriptive value — treat this as an experiment.

- **Value became the LANID** → you have a UI/form-API remediation path. Skip Step 4.
- **Value unchanged** → UI route ruled out; SQL backfill is the only remaining option.

---

## 6. Step 4 — SQL backfill, narrowly scoped

Use **only** the ORC_KEY-fallback predicate. Do not widen it to "value doesn't match LANID": that would also overwrite accounts whose descriptive value is legitimately different.

### 4a. Backup

```sql
CREATE TABLE orc_descriptive_backup AS
SELECT * FROM orc WHERE orc_tos_instance_key = TO_CHAR(orc_key);
```

### 4b. Backfill

```sql
UPDATE orc o
SET    o.orc_tos_instance_key =
         (SELECT f.ud_rimiar_login FROM ud_rimiar f WHERE f.orc_key = o.orc_key)
WHERE  o.orc_tos_instance_key = TO_CHAR(o.orc_key)
  AND  EXISTS (SELECT 1 FROM ud_rimiar f
               WHERE  f.orc_key = o.orc_key
                 AND  f.ud_rimiar_login IS NOT NULL);
```

### 4c. Before committing

1. "Rows updated" must equal the Step 4a-of-guide-2 count (the `affected` count). Mismatch → `ROLLBACK` and investigate.
2. Re-run the count query — it must return `0`.
3. Spot-check rows from your saved work list:

```sql
SELECT orc_key, orc_tos_instance_key FROM orc
WHERE  orc_key IN (&orc1, &orc2, &orc3);
```

4. Only then:

```sql
COMMIT;
```

### 4d. Rollback, only if needed

```sql
UPDATE orc o
SET    o.orc_tos_instance_key =
         (SELECT b.orc_tos_instance_key FROM orc_descriptive_backup b
          WHERE b.orc_key = o.orc_key)
WHERE  EXISTS (SELECT 1 FROM orc_descriptive_backup b WHERE b.orc_key = o.orc_key);
COMMIT;
```

---

## 7. Step 5 — Verification and prevention

1. Run **PurgeCache**, restart the OIM managed server. Cached metadata will otherwise make the backfill look like it failed.
2. In Self Service, open several remediated users and confirm the account shows the LANID rather than a number. Check certifications too if you use them.
3. Provision **one new account** on the same process:

```sql
SELECT orc_key, orc_tos_instance_key FROM orc WHERE orc_key = &new_orc_key;
```

It must show the LANID. If it still shows the ORC_KEY value, the Map Descriptive Field change is not on the definition actually being instantiated — compare that account's `pkg_name` (Step 4b detail output) against the definition you edited.

---

## 8. Gotchas

- **Form-side override.** The `Account` Javadoc says that if a process form field carries `AccountName = true`, that field's value is used as the account's unique name instead of the `ORC_TOS_INSTANCE_KEY` value. I could not find this property documented anywhere in the 12.2.1.4 admin or developer guides, so its UI location is unverified. Consequence: accounts displaying correctly despite a bad ORC value may be masked by this override rather than correctly mapped.
- **Repeatability.** Any process ever provisioned without Map Descriptive Field set produced the same ORC_KEY-valued rows. The estate-wide scan finds them all now.
- **Type assumption.** `TO_CHAR(o.orc_key)` assumes `ORC_TOS_INSTANCE_KEY` is character and `ORC_KEY` numeric. If you hit a type error, compare directly: `o.orc_tos_instance_key = o.orc_key`.

---

## 9. Decision point

This value is descriptive — it names the account in account lists, certifications and API responses. If nothing downstream depends on it, fixing only new accounts and leaving history alone is a legitimate zero-risk outcome. Run Step 4 only if a display or a downstream consumer genuinely needs the LANID on old accounts.

---

## Sources

- Dev guide, Developing Provisioning Processes (12.2.1.4): https://docs.oracle.com/en/middleware/idm/identity-governance/12.2.1.4/omdev/developing-provisioning-processes.html
- `oracle.iam.provisioning.vo.Account` Javadoc: https://docs.oracle.com/cd/E68486_01/oim/OMJAV/oracle/iam/provisioning/vo/Account.html
- `Thor.API.Operations.tcProvisioningOperationsIntf` Javadoc: https://docs.oracle.com/cd/E52734_01/oim/OMJAV/Thor/API/Operations/tcProvisioningOperationsIntf.html

Companion runnable SQL file: `oim-descriptive-field-fix.sql`


CREATE TABLE orc_descriptive_backup AS
SELECT o.*
FROM orc o
WHERE o.orc_tos_instance_key=***
AND EXISTS (SELECT 1 FROM ud_rimiar f
WHERE f.orc_key = o.orc_key
AND f.ud_rimiar_login IS NOT NULL);