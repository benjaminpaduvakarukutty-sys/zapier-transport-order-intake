# Transport order intake with change detection (Zapier)

**EN:** A Zapier prototype for the dispatch desk of a trucking company. Customers send transport requests by email and often change them in a second email. This Zap reads every email with AI, decides whether it is a **new order** or a **change**, and keeps **one draft order per reference** in a table. A dispatcher checks the draft before it is used.

**DE:** Ein Zapier-Prototyp für die Disposition einer Spedition. Kunden schicken Transportanfragen per E-Mail und ändern sie oft in einer zweiten E-Mail. Dieser Zap liest jede E-Mail mit KI, erkennt, ob es ein **neuer Auftrag** oder eine **Änderung** ist, und führt **einen Auftragsentwurf pro Referenz** in einer Tabelle. Die Disposition prüft den Entwurf, bevor er genutzt wird.

## Flow

```
1 Gmail (new email, subject contains "Transportanfrage")
        |
2 AI by Zapier (extract fields + classify: neu / änderung)
        |
3 Paths
   |-- Neuer Auftrag:  5 Zapier Tables - Create Record (Status = Entwurf)
   |-- Änderung:       7 Zapier Tables - Find Records (by Referenz)
                       8 Zapier Tables - Update Record (time, history, Status = Entwurf)
```

Zapier cannot export a Zap as a file on this plan, so this repository documents the build so it can be rebuilt step by step.

## Steps

| # | App | Event | Setup |
|---|---|---|---|
| 1 | Gmail | New Email Matching Search | Search: `subject:Transportanfrage` |
| 2 | AI by Zapier | Analyze and return data | Prompt below, input: email body (Body Plain) |
| 3 | Paths | Split into paths | Two paths |
| 4 | Path A "Neuer Auftrag" | Condition | Transport Type contains `neu` |
| 5 | Zapier Tables | Create Record | Table `Aufträge`, fields from step 2, Status `Entwurf` |
| 6 | Path B "Änderung" | Condition | Transport Type contains `nderung` |
| 7 | Zapier Tables | Find Records | Lookup field `Referenz` is exactly Reference Number from step 2 |
| 8 | Zapier Tables | Update Record | Record ID from step 7; Uhrzeit, Verlauf from step 2; Status `Entwurf` |

## AI prompt (step 2)

```
Du bist Assistent in der Disposition einer Spedition. Lies die folgende E-Mail und gib diese Felder zurück:

- typ: "neu" wenn es eine neue Transportanfrage ist, "änderung" wenn eine bestehende Anfrage geändert wird
- referenz: die Referenznummer (z.B. T-1001)
- kunde: Name der Firma
- von: Abholort
- nach: Lieferort
- datum: Datum
- uhrzeit: Uhrzeit
- ware: Ware und Menge
- aenderung: wenn typ "änderung" ist, beschreibe kurz was geändert wurde, sonst leer

Wenn etwas fehlt, schreibe "unbekannt".

E-Mail: [Body Plain from step 1]
```

## Table `Aufträge` (Zapier Tables)

| Field | Type |
|---|---|
| Referenz | Text |
| Kunde | Text |
| Von | Text |
| Nach | Text |
| Datum | Text |
| Uhrzeit | Text |
| Ware | Text |
| Status | Dropdown: Entwurf, Bestätigt |
| Verlauf | Long text |

Zapier Tables stands in for the real dispatch system (TMS). In production only the last step changes: write to the TMS through its API instead of the table.

## Test

**Email 1 (new order)** - Subject: `Transportanfrage T-1001`

> Hallo, hier ist eine neue Transportanfrage. Referenz T-1001. Kunde: Getränke Müller GmbH. Abholung in Köln, Lieferung nach Bonn, am 28.11. um 14:00 Uhr. Ware: 12 Paletten Getränke.

Result: one new row, T-1001, Köln to Bonn, 14:00, Status Entwurf.

**Email 2 (change)** - Subject: `Transportanfrage T-1001 Änderung`

> Hallo, kleine Änderung zur Referenz T-1001: Die Abholung in Köln bitte nicht um 14:00 Uhr, sondern erst um 16:00 Uhr. Alles andere bleibt gleich.

Result: still **one row**. Uhrzeit changed to 16:00, Verlauf shows the change, Status back to Entwurf for the dispatcher to check.

## What the test showed (known limits)

- A change email that does not repeat the date made the AI answer "unbekannt", and the update wrote that over the correct date. Fix: on the change path, only update fields the email actually mentions.
- The Ware field in step 5 was mapped as plain text instead of the AI field. Fix: map the Goods field from step 2.
- Verlauf keeps only the latest change. Next step: append each change with a timestamp.
- A change for a reference that does not exist stops the Zap. Next step: notify the dispatcher instead.

## Related

- Same idea in n8n: [n8n-transport-email-to-sheets](https://github.com/benjaminpaduvakarukutty-sys/n8n-transport-email-to-sheets)

---
Built by **Benjamin Paduva** · [milosquirrel.de](https://milosquirrel.de)
