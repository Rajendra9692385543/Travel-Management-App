# Exercise 0 – Project Setup and Package Creation

## 1. Objective

The objective of this step is to prepare the SAP ABAP development environment, create an ABAP development package, and establish GitHub version control using abapGit.

## 2. Development Environment

| Component | Details |
|---|---|
| IDE | Eclipse with ABAP Development Tools (ADT) |
| SAP Environment | SAP S/4HANA |
| Version Control | GitHub |
| Git Integration | abapGit |
| ABAP Package | `ZRAP_TRAVEL_3722` |
| Superpackage | `ZLOCAL` |

## 3. Group ID

The group ID used for this project is:

`3722`

This identifier is used in the naming of project development objects.

## 4. Create the Development Package

### Step 1: Open Eclipse

Launch Eclipse with ABAP Development Tools and connect to your SAP system.

### Step 2: Create a Package

1. Open the ABAP Project Explorer.
2. Navigate to the ABAP package creation option.
3. Create a new development package.
4. Enter the following details:

| Field | Value |
|---|---|
| Package Name | `ZRAP_TRAVEL_3722` |
| Description | Travel Management Application |
| Superpackage | `ZLOCAL` |
| Software Component | `ZLOCAL` |
| Package Type | Development |

5. Keep the transport layer blank for this local development package.
6. Finish the package creation.

## 5. Assign a Transport Request

1. Select an existing modifiable transport request or create a new one.
2. Provide a meaningful request description.
3. Assign the request during the package creation process.
4. Finish the operation.

**Note:** A transport request is different from a transport layer.

## 6. GitHub Repository Setup

GitHub repository:

[Travel-Management-App](https://github.com/Rajendra9692385543/Travel-Management-App)

The repository is connected to the ABAP development package using abapGit.

### Repository Configuration

| Setting | Value |
|---|---|
| Repository | Travel-Management-App |
| Branch | `main` |
| ABAP Package | `ZRAP_TRAVEL_3722` |
| Git Integration | abapGit |

### GitHub Integration Steps

1. Open abapGit in Eclipse.
2. Register the GitHub repository.
3. Enter the repository URL.
4. Select the `main` branch.
5. Link the repository to package `ZRAP_TRAVEL_3722`.
6. Verify that the repository opens successfully.

## 7. Expected Result

After completing this setup:

- The development package is available in Eclipse.
- The package is created under the `ZLOCAL` superpackage.
- A transport request is assigned.
- The GitHub repository is connected through abapGit.
- The repository is ready to track ABAP development objects.

The development environment is now ready for creating the Travel and Booking database tables and developing the RAP application.
