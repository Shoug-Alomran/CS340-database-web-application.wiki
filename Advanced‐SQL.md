# Advanced SQL Features

This project demonstrates:

- Nested Queries
- EXISTS
- IN / NOT IN
- Aggregation (COUNT, AVG, SUM)
- GROUP BY
- HAVING
- LEFT OUTER JOIN
- Views

---

## Example: Nested Query

SELECT Name
FROM Patient
WHERE PatientID IN (
    SELECT PatientID
    FROM Appointment
    WHERE DoctorID = 5
);