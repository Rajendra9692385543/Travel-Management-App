# Exercise 10 – Authorizations

## 1. Introduction

In Exercise 9, validations were implemented to ensure that Travel instances contain valid and consistent data before being saved.

In this exercise, instance and global authorization control are implemented for the Travel business object.

The objective is to control which operations a user can perform based on the Travel Status.

The authorization scenario used in this exercise is:

- Users are allowed to reject a Travel instance by setting its status to `X`.
- Once a Travel instance is rejected and saved, users should no longer be able to edit or delete it.
- Authorization checks control the availability of operations in the Travel application.

The following tasks are covered:

- Create an authorization field.
- Create an authorization object.
- Define authorization master and authorization dependent entities.
- Implement instance and global authorization methods.
- Test authorization behavior using the Travel application preview.

**Important:** The SAP ABAP trial environment does not allow individual user authorizations to be adjusted. Therefore, different authorization scenarios are simulated by modifying the corresponding method implementations.

## 2. Exercise 10.1 – Create the Authorization Field

An authorization field is required to control access based on the Travel Status.

### Step 1: Create the Authorization Field

1. Open Eclipse ADT.
2. In Project Explorer, locate the package `ZRAP_TRAVEL_3722`.
3. Expand the Authorizations section.
4. Right-click Authorizations and select **New → Authorization Field**.

If the Authorizations section is not visible:

1. Right-click the package `ZRAP_TRAVEL_3722`.
2. Select **New → Other ABAP Repository Object**.
3. Search for `Authorization Field`.
4. Select the appropriate object and continue.

### Step 2: Enter Authorization Field Details

Maintain the following name:

`ZOSTAT3722`

Continue to the next screen and assign a transport request.

### Step 3: Maintain the Data Element

In the authorization field editor, enter the following Data Element:

`/DMO/OVERALL_STATUS`

Save the authorization field.

An activation is not required for this object.

## 3. Exercise 10.2 – Create the Authorization Object

The authorization object groups the authorization fields and permitted activities used during authorization checks.

### Step 1: Create the Authorization Object

1. Open the authorization field `ZOSTAT3722`.
2. In the **What's next?** section, choose **Create a new Authorization Object and assign the Authorization Field to it**.
3. Enter the following details:

   - Name: `ZOSTAT3722`
   - Description: `Authorization object for Travel Status`

4. Continue and assign a transport request.
5. Click Finish.

### Step 2: Maintain Authorization Fields

The authorization object contains the following fields:

- `ZOSTAT3722`
- `ACTVT`

The authorization field `ZOSTAT3722` represents the Travel Status, while `ACTVT` represents the activity being performed.

### Step 3: Maintain Permitted Activities

Under Permitted Activities, add the following activity values:

| Activity | Description |
|---|---|
| 01 | Add or Create |
| 02 | Change |
| 03 | Display |
| 06 | Delete |

Save the authorization object.

The Object Class is filled automatically.

## 4. Exercise 10.3 – Define Authorization Master and Authorization Dependent

In RAP, the authorization master defines where authorization checks are implemented.

Other entities in the composition hierarchy can delegate their authorization checks to the master through an association.

In this exercise:

- Travel is the authorization master.
- Booking is authorization dependent on Travel.

### Step 1: Open the Base Behavior Definition

1. Open Eclipse ADT.
2. Press `Ctrl + Shift + A`.
3. Search for `ZI_RAP_Travel_3722`.
4. Open the base behavior definition.

### Step 2: Define Travel as Authorization Master

Inside the Travel entity, add the following declaration immediately after the `etag master LocalLastChangedAt` statement:

```abap
authorization master ( instance, global )
```

This enables both instance-level and global authorization checks for Travel.

### Step 3: Define Booking as Authorization Dependent

Inside the Booking entity, add the following declaration immediately after the `etag master LocalLastChangedAt` statement:

```abap
authorization dependent by _Travel
```

This delegates Booking authorization checks to its associated Travel instance.

### Step 4: Save and Activate

1. Save the behavior definition.
2. Activate it.
3. Verify that no activation errors remain.

## 5. Exercise 10.4 – Implement Authorization Methods

The authorization methods are implemented in the Travel behavior implementation class.

### Step 1: Open the Behavior Implementation Class

Open:

`ZBP_I_RAP_TRAVEL_3722`

Select the Travel entity and open the **Local Types** tab.

### Step 2: Add the Authorization Implementation

Replace the complete code in the Local Types tab with the workshop implementation.

The source code is maintained separately in:

`sources/EX10_4_CLAS_ZBP_I_RAP_TRAVEL.txt`

### Step 3: Understand the Helper Methods

The implementation contains three helper methods that perform the authorization checks.

**is_update_granted**

Checks whether the user is authorized to update a Travel instance based on its Travel Status.

**is_delete_granted**

Checks whether the user is authorized to delete a Travel instance.

**is_create_granted**

Checks whether the user is authorized to create a new Travel instance.

These methods use `AUTHORITY-CHECK` and return a Boolean result indicating whether the requested operation is permitted.

### Step 4: Understand Instance Authorization

The instance authorization handler is:

`get_authorizations`

It checks the authorization of individual Travel instances using their existing data in the persistent table:

`ZRAP_ATRAV_3722`

The existing database record is treated as the before-image during authorization processing.

The implementation handles:

- Update authorization.
- Delete authorization.
- Create authorization for new draft instances.

The `requested_authorizations` parameter identifies which authorization checks are requested by the RAP framework.

The method maps these requests to the corresponding activities:

- `01` – Create
- `02` – Change
- `06` – Delete

### Step 5: Understand Global Authorization

The global authorization handler is:

`get_global_authorizations`

It performs authorization checks that do not depend on a particular Travel instance.

It can be used for operations such as creating a new instance and controlling static actions.

### Step 6: Save and Activate

1. Save the behavior implementation class.
2. Activate it.
3. Verify that the implementation has no syntax or activation errors.

**Note:** Since individual user authorizations cannot be adjusted in the SAP trial environment, the workshop simulates restricted authorization scenarios through changes in the method implementations. This is for demonstration purposes and is not the recommended approach for productive systems.

## 6. Exercise 10.5 – Preview the Travel Application

After implementing the authorization methods, test the behavior in the SAP Fiori Elements application.

### Step 1: Open the Service Binding

1. Open the service binding `ZUI_RAP_TRAVEL_O4_3722`.
2. Make sure that the service binding is published.
3. Open the service preview.
4. Select the Travel entity set.
5. Refresh the application if the preview is already open.

### Step 2: Verify Authorization Behavior

Open a rejected Travel instance with Travel Status `X`.

Check the available operations in the Travel object page.

The expected behavior is:

- Editing a rejected Travel instance is not allowed.
- Deleting a rejected Travel instance is not allowed.
- The authorization controls the availability of the corresponding operations.

### Step 3: Application Preview

The following screenshot shows the completed Travel application preview.

![Travel Application – Authorization Preview](images/travel-authorization-preview.png)

The displayed Travel instance has:

- Travel ID: `197`
- Overall Status: `X` (Rejected)
- Agency: Kings corner
- Customer: Hoffen
- Two associated bookings

The Edit and Delete operations are unavailable for this rejected Travel instance.

## 7. Expected Result

After completing Exercise 10:

- Authorization field `ZOSTAT3722` is created.
- Authorization object `ZOSTAT3722` is created.
- Permitted activities are maintained.
- Travel is defined as the authorization master.
- Booking is defined as authorization dependent on Travel.
- Instance and global authorization methods are implemented.
- Authorization behavior is tested through the Travel application preview.

## 8. Source Code Structure

The source code files for this exercise are maintained separately in the `sources` folder.

```text
Exercise-10/
├── README.md
├── images/
│   └── travel-authorization-preview.png
└── sources/
    ├── EX10_3_BDEF_ZI_RAP_TRAVEL.txt
    └── EX10_4_CLAS_ZBP_I_RAP_TRAVEL.txt
```

## 9. Summary

In this exercise, authorization control was implemented for the Travel business object.

An authorization field and authorization object were created to control operations based on Travel Status. Travel was defined as the authorization master, while Booking was configured as authorization dependent.

Instance and global authorization methods were implemented to control create, update, and delete operations.

The completed application preview demonstrated the authorization behavior for a rejected Travel instance.

**Congratulations! You have completed the SAP ABAP RAP Travel Management workshop exercises covered in this project.**
