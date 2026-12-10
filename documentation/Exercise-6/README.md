# Exercise 6 – Business Object Behavior Definition

## 1. Objective

The objective of this exercise is to define the business object behavior for the Travel Management application using the ABAP RESTful Application Programming Model (RAP).

The behavior definition establishes the operations, draft handling, locking, numbering, field control, and database table mappings for the Travel and Booking business objects.

## 2. Development Overview

This exercise covers:

- Creating a managed behavior definition.
- Enabling draft functionality.
- Defining behavior for Travel and Booking entities.
- Configuring create, update, and delete operations.
- Defining associations between Travel and Booking.
- Creating draft persistence tables.
- Previewing the Travel Management Fiori application.

## 3. Create the Behavior Definition

### Step 1: Open the Travel Interface CDS View

1. Open the ABAP package `ZRAP_TRAVEL_3722` in Eclipse ADT.
2. Navigate to the interface CDS view `ZI_RAP_Travel_3722`.
3. Right-click the Travel interface CDS view.
4. Select **New → Behavior Definition**.
5. Create the behavior definition for the root Travel entity.

The behavior definition is created for the Travel root entity and includes the Booking entity because Travel contains a composition association to Booking.

### Step 2: Configure the Behavior Definition

The behavior definition uses the managed implementation approach with draft support.

The following configuration is used:

- Managed behavior implementation.
- Draft-enabled business objects.
- Travel as the root entity.
- Booking as the dependent entity.
- Managed numbering for UUID fields.
- Field control and database mappings.

### Step 3: Travel Behavior Definition

The Travel behavior definition includes create, update, and delete operations. It also enables the creation of associated Booking records.

```abap
managed;
with draft;

define behavior for ZI_RAP_Travel_3722 alias Travel
  implementation in class zbp_i_rap_travel_3722 unique
  persistent table zrap_atrav_3722
  draft table zrap_dtrav_3722
  lock master total etag LastChangedAt
  etag master LocalLastChangedAt
{
  create;
  update;
  delete;

  association _Booking { create; with draft; }

  field ( numbering : managed, readonly ) TravelUUID;
  field ( readonly ) TravelID, TotalPrice, TravelStatus;
  field ( readonly ) LastChangedAt, LastChangedBy,
                     CreatedAt, CreatedBy, LocalLastChangedAt;
  field ( mandatory ) AgencyID, CustomerID;

  mapping for zrap_atrav_3722
  {
    TravelUUID = travel_uuid;
    TravelID = travel_id;
    AgencyID = agency_id;
    CustomerID = customer_id;
    BeginDate = begin_date;
    EndDate = end_date;
    BookingFee = booking_fee;
    TotalPrice = total_price;
    CurrencyCode = currency_code;
    Description = description;
    TravelStatus = overall_status;
    CreatedBy = created_by;
    CreatedAt = created_at;
    LastChangedBy = last_changed_by;
    LastChangedAt = last_changed_at;
    LocalLastChangedAt = local_last_changed_at;
  }
}
```

### Step 4: Booking Behavior Definition

The Booking behavior definition establishes Booking as a dependent entity of Travel.

It supports update and delete operations and uses dependent locking through the Travel association.

```abap
define behavior for ZI_RAP_Booking_3722 alias Booking
  implementation in class zbp_i_rap_booking_3722 unique
  persistent table zrap_abook_3722
  draft table zrap_dbook_3722
  lock dependent by _Travel
  etag master LocalLastChangedAt
{
  update;
  delete;

  association _Travel { with draft; }

  field ( numbering : managed, readonly ) BookingUUID;
  field ( readonly ) TravelUUID, BookingID;
  field ( readonly ) CreatedBy, LastChangedBy, LocalLastChangedAt;

  mapping for zrap_abook_3722
  {
    BookingUUID = booking_uuid;
    TravelUUID = travel_uuid;
    BookingID = booking_id;
    BookingDate = booking_date;
    CustomerID = customer_id;
    CarrierID = carrier_id;
    ConnectionID = connection_id;
    FlightDate = flight_date;
    FlightPrice = flight_price;
    CurrencyCode = currency_code;
    CreatedBy = created_by;
    LastChangedBy = last_changed_by;
    LocalLastChangedAt = local_last_changed_at;
  }
}
```

## 4. Create Draft Tables

Draft tables are required to store temporary changes while users edit Travel and Booking records before saving them.

### Step 1: Create the Travel Draft Table

1. Open the Travel behavior definition.
2. Use the Quick Fix option for the missing draft table.
3. Select the option to create the draft table.
4. Create the table with the name:

   `ZRAP_DTRAV_3722`

### Step 2: Create the Booking Draft Table

1. Open the Booking behavior definition.
2. Use the Quick Fix option for the missing draft table.
3. Select the option to create the draft table.
4. Create the table with the name:

   `ZRAP_DBOOK_3722`

### Draft Table Overview

| Business Object | Draft Table       |
| --------------- | ----------------- |
| Travel          | `ZRAP_DTRAV_3722` |
| Booking         | `ZRAP_DBOOK_3722` |

## 5. Activate the Objects

1. Save the behavior definition.
2. Ensure that both draft tables have been created.
3. Activate the draft tables.
4. Activate the behavior definition.
5. Check the Problems view for syntax or activation errors.

## 6. Fiori Application Preview

The Travel Management application was successfully opened using the published OData V4 UI service created in Exercise 5.

### Travel List Page

The list report displays the available travel records with search, filtering, and navigation options.



### Travel Object Details

The object page displays the selected travel record, including its travel information and associated Booking records.



## 7. Current Implementation Status

The following components have been created in this exercise:

- Managed behavior definition for Travel.
- Behavior definition for Booking.
- Draft table for Travel.
- Draft table for Booking.
- Travel list report and object page preview.

The behavior implementation classes and subsequent behavior projection configuration are the next development steps.

## 8. Result

The managed behavior definition for the Travel and Booking business objects has been created with draft support.

Both draft persistence tables have been created, and the Travel Management Fiori application has been successfully previewed.

This establishes the foundation for implementing and testing the transactional behavior of the Travel Management application.

## 9. Technical Information

| Property               | Details                                          |
| ---------------------- | ------------------------------------------------ |
| Application            | Travel Management                                |
| Development Model      | ABAP RESTful Application Programming Model (RAP) |
| Package                | `ZRAP_TRAVEL_3722`                               |
| Root Interface View    | `ZI_RAP_Travel_3722`                             |
| Booking Interface View | `ZI_RAP_Booking_3722`                            |
| Behavior Type          | Managed                                          |
| Draft Support          | Enabled                                          |
| Travel Draft Table     | `ZRAP_DTRAV_3722`                                |
| Booking Draft Table    | `ZRAP_DBOOK_3722`                                |
| Service                | `ZUI_RAP_TRAVEL_3722`                            |
| Service Binding        | `ZUI_RAP_TRAVEL_O4_3722`                         |
| Protocol               | OData V4                                         |

##
