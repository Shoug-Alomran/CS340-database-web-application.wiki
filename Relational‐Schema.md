# Relational Schema

The EER diagram was mapped into relational tables.

---

## Tables Overview

User(UserID, Name, Email, Password)

Doctor(DoctorID, Specialty, UserID FK)

Patient(PatientID, UserID FK)

Appointment(AppointmentID, PatientID FK, DoctorID FK, Date)

Diagnosis(DiagnosisID, AppointmentID FK, Description)

---

## Foreign Keys

- Doctor.UserID → User.UserID
- Patient.UserID → User.UserID
- Appointment.PatientID → Patient.PatientID
- Appointment.DoctorID → Doctor.DoctorID
- Diagnosis.AppointmentID → Appointment.AppointmentID

---

## Integrity Constraints

- Primary keys are NOT NULL
- Foreign keys enforce referential integrity
- ON DELETE CASCADE used where appropriate