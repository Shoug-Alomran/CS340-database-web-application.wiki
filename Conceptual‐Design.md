# Conceptual Design (EER)

## Overview

The system was first modeled using an Enhanced Entity-Relationship (EER) diagram.

The EER model includes:

- Strong entities
- Weak entities
- Specialization/Generalization
- Participation constraints
- Cardinality constraints

---

## Key Entities

- User
- Patient
- Doctor
- Appointment
- Session
- Diagnosis

---

## Constraints Modeled

- Total Participation
- Partial Participation
- One-to-Many relationships
- Many-to-Many relationships
- Weak entities with identifying relationships

---

## Design Decisions

- Superclass/subclass structure used for role-based modeling
- Recursive relationships modeled where necessary
- Composite attributes decomposed appropriately