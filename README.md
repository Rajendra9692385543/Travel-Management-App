# Travel Management App

A Travel Management application developed using **SAP ABAP RESTful Application Programming Model (RAP)** in SAP S/4HANA.

The project focuses on building a structured travel management solution using ABAP development tools, database tables, Core Data Services (CDS), business object behavior definitions, and service exposure.

## Project Overview

The Travel Management App is designed to manage travel-related information, including travel records and their associated bookings.

The project is being developed using SAP's ABAP RESTful Application Programming Model (RAP), following a structured approach to data modeling and application development.

## Technologies Used

- SAP S/4HANA
- ABAP Development Tools (ADT) in Eclipse
- ABAP RESTful Application Programming Model (RAP)
- Core Data Services (CDS)
- ABAP
- abapGit
- GitHub

## Project Structure

```text
Travel-Management-App/
│
├── src/
│   ├── package.devc.xml
│   └── zrap_atrav_3722.tabl.xml
│
├── README.md
│
└── documentation/
```

**Note:** The `src` directory contains ABAP repository objects serialized by abapGit. The logical object hierarchy is displayed in Eclipse ADT.

## Current Development

### Database Layer

- [x] Create Travel database table (`ZRAP_ATRAV_3722`)
- [ ] Create Booking database table
- [ ] Implement demo data generation

### Data Modeling

- [ ] Create Travel CDS view entities
- [ ] Create Booking CDS view entities
- [ ] Define associations and compositions

### Business Logic

- [ ] Create behavior definitions
- [ ] Implement behavior classes
- [ ] Add validations and determinations

### Service Layer

- [ ] Create service definitions
- [ ] Create service bindings
- [ ] Test the application interface

## Development Environment

- **IDE:** Eclipse with ABAP Development Tools
- **ABAP Package:** `ZRAP_TRAVEL_3722`
- **Version Control:** GitHub
- **Git Integration:** abapGit

## Version Control

This project uses GitHub and abapGit to maintain version history and track development changes.

Each major development component is committed separately to maintain a clear project history.

## Project Status

**In Development**

More features and technical components will be added as development progresses.

---

Developed as an SAP ABAP RAP learning and development project.
