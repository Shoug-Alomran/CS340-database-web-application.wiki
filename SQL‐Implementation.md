# SQL Implementation

## DDL

CREATE TABLE statements were used to define:

- Primary Keys
- Foreign Keys
- NOT NULL constraints
- UNIQUE constraints

---

## DML

The application supports:

- INSERT
- UPDATE
- DELETE
- SELECT

---

## Example Query

SELECT p.Name, a.Date
FROM Patient p
JOIN Appointment a ON p.PatientID = a.PatientID
WHERE a.Date > CURRENT_DATE;