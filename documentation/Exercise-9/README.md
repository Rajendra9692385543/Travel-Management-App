# Exercise 9 – Validations

## 1. Introduction

In Exercise 8, determinations were defined and implemented for the Travel and Booking business objects.

In this exercise, validations are added to the Travel business object to ensure that the data entered by users is consistent and valid before it is saved.

Validations are automatically triggered by the RAP framework when their defined conditions are fulfilled. If an instance contains inconsistent data, the validation can prevent it from being saved and return an appropriate error message to the user.

The following tasks are covered in this exercise:

- Create a message class containing custom validation messages.
- Create an exception class to handle T100 messages.
- Add validations to the Travel behavior definition.
- Implement the validation methods in the behavior implementation class.
- Assign validations to the draft determine action Prepare.
- Test the validations using the Travel application preview.

## 2. Exercise 9.1 – Create the Message Class

A message class is required to define the custom messages that will be displayed when validation errors occur.

### Step 1: Create the Message Class

1. Open Eclipse ADT.
2. In Project Explorer, right-click the package `ZRAP_TRAVEL_3722`.
3. Select **New → Other ABAP Repository Object**.
4. Search for **Message Class**.
5. Select Message Class and click Next.
6. Enter the following details:

   - Name: `ZRAP_MSG_3722`
   - Description: `RAP Messages`

7. Assign a transport request.
8. Click Finish.

### Step 2: Define the Messages

Create the following five messages in the message class:

| Message Number | Short Text |
|---|---|
| 001 | Begin date &1 must not be after end date &2 for travel &3 |
| 002 | Begin date &1 must be on or after system date |
| 003 | Customer &1 unknown |
| 004 | Agency &1 unknown |
| 005 | You are not authorized to perform this activity |

9. Save the message class.
10. Activate it.

The message class `ZRAP_MSG_3722` is now ready to be used by the exception class and validation methods.

## 3. Exercise 9.2 – Create the Exception Class

The exception class is responsible for handling the custom T100 messages defined in the message class.

### Step 1: Create the Exception Class

1. Right-click the package `ZRAP_TRAVEL_3722`.
2. Select **New → ABAP Class**.
3. Enter the following details:

   - Name: `ZCM_RAP_3722`
   - Description: `RAP Messages`
   - Superclass: `CX_STATIC_CHECK`

4. Under Interfaces, add:

   `IF_ABAP_BEHV_MESSAGE`

5. Assign a transport request.
6. Click Finish.

### Step 2: Add the Exception Class Source Code

Replace the generated class code with the complete workshop implementation.

The source code is maintained separately in:

`documentation/Exercise-9/sources/EX9_2_CLAS_ZCM_RAP.txt`

Copy the code into the class `ZCM_RAP_3722`.

Replace every occurrence of `####` with `3722`.

The exception class defines constants for the five T100 messages and the required variables for storing message parameters. It also handles the alpha conversion of NUMC parameters to remove leading zeros.

7. Save the class.
8. Activate it.

## 4. Exercise 9.3 – Add Validations to the Behavior Definition

The validations are declared in the base behavior definition of the Travel business object.

### Step 1: Open the Base Behavior Definition

1. Open Eclipse ADT.
2. Press `Ctrl + Shift + A`.
3. Search for `ZI_RAP_Travel_3722`.
4. Open its base behavior definition.

### Step 2: Add the Validation Definitions

Inside the Travel entity, add the following declarations immediately after the previously defined determinations:

```abap
validation validateAgency   on save { field AgencyID; create; }
validation validateCustomer on save { field CustomerID; create; }
validation validateDates    on save { field BeginDate, EndDate; create; }
```

These validations perform the following checks:

- **validateAgency:** Checks whether the entered Agency ID exists.
- **validateCustomer:** Checks whether the entered Customer ID exists.
- **validateDates:** Checks whether the travel begin date and end date are valid.

### Step 3: Save and Activate

1. Save the behavior definition.
2. Activate it.

### Step 4: Update the Behavior Implementation

Open the behavior implementation class:

`ZBP_I_RAP_TRAVEL_3722`

Open the **Local Types** tab.

Replace the complete existing code with the workshop implementation maintained in:

`documentation/Exercise-9/sources/EX9_3_CLAS_ZBP_I_RAP_TRAVEL.txt`

Replace all occurrences of `####` with `3722`.

The implementation contains three validation methods:

**validateAgency**

- Reads the Agency IDs provided for the Travel instances.
- Checks the IDs against `/DMO/AGENCY`.
- Marks invalid Travel instances as failed.
- Reports the corresponding error message using the exception class.

**validateCustomer**

- Reads the Customer IDs provided for the Travel instances.
- Checks the IDs against `/DMO/CUSTOMER`.
- Marks invalid Travel instances as failed.
- Reports the corresponding customer error message.

**validateDates**

- Checks whether the end date is earlier than the begin date.
- Checks whether the begin date is earlier than the current system date.
- Marks invalid Travel instances as failed.
- Reports the appropriate date validation message.

The `FAILED` parameter identifies instances that cannot be saved. The `REPORTED` parameter carries the messages that can be displayed to the application user.

The implementation also clears previous state messages at the beginning of the validation so that outdated messages do not remain after the instance data changes.

5. Save the behavior implementation class.
6. Activate it.

## 5. Exercise 9.4 – Add Draft Determine Action Prepare

Before a draft instance becomes active, the RAP framework can execute validations and determinations through the special draft determine action `Prepare`.

In this exercise, all three validations must be assigned to this action.

### Step 1: Open the Base Behavior Definition

Open:

`ZI_RAP_Travel_3722`

### Step 2: Add the Prepare Action

Inside the Travel entity, add the following declaration immediately after the validation definitions:

```abap
draft determine action Prepare {
    validation validateAgency;
    validation validateCustomer;
    validation validateDates;
}
```

This ensures that all three validations are executed when the draft instance is prepared for activation.

### Step 3: Save and Activate

1. Save the behavior definition.
2. Activate it.
3. Check that there are no activation errors.

## 6. Exercise 9.5 – Preview the Travel Application

After implementing the validations, test them through the SAP Fiori Elements application.

### Step 1: Open the Service Binding

1. Open the service binding `ZUI_RAP_TRAVEL_O4_3722`.
2. Make sure that the service binding is published.
3. Open the service preview.
4. Select the Travel entity set.

### Step 2: Test the Validations

Create or edit a Travel instance and test the following conditions:

**Test 1 – Invalid Agency ID**

Enter an Agency ID that does not exist.

Expected result: The application reports the unknown Agency error.

**Test 2 – Invalid Customer ID**

Enter a Customer ID that does not exist.

Expected result: The application reports the unknown Customer error.

**Test 3 – Invalid Travel Dates**

Enter an end date earlier than the begin date.

Expected result: The application reports that the begin date must not be after the end date.

**Test 4 – Begin Date Earlier Than System Date**

Enter a begin date earlier than the current system date.

Expected result: The application reports that the begin date must be on or after the system date.

### Step 3: Verify the Results

Check that invalid Travel instances cannot be saved or activated and that the corresponding validation messages are displayed.

**Note:** The workshop mentions a known backend issue that may produce an `Unspecified provider error occurred` message. It can be ignored as described in the original workshop instructions.

## 7. Expected Result

After completing Exercise 9:

- Message class `ZRAP_MSG_3722` is created with five custom messages.
- Exception class `ZCM_RAP_3722` is created and activated.
- Three validations are added to the Travel behavior definition.
- Validation methods are implemented in `ZBP_I_RAP_TRAVEL_3722`.
- All validations are assigned to the draft determine action `Prepare`.
- The Travel application displays appropriate messages when invalid data is entered.

## 8. Source Code Structure

The source code files for this exercise are maintained separately in the `sources` folder.

```text
Exercise-9/
├── README.md
└── sources/
    ├── EX9_2_CLAS_ZCM_RAP.txt
    ├── EX9_3_CLAS_ZBP_I_RAP_TRAVEL.txt
    └── EX9_4_BDEF_ZI_RAP_TRAVEL.txt
```

Replace every `####` placeholder in the workshop source code with your Group ID `3722` before using it in Eclipse ADT.

## 9. Summary

In this exercise, custom T100 messages and an exception class were created to support validation error handling.

Three validations were implemented to check Agency IDs, Customer IDs, and Travel dates. These validations were then assigned to the draft determine action `Prepare` to ensure that inconsistent draft data is checked before activation.

**Next Exercise:** Exercise 10 – Authorizations (Optional).
