# Exercise 6 – Business Object Behavior Definition

## 1. Objective

The objective of this exercise is to create a managed behavior definition for the Travel Management application using the ABAP RESTful Application Programming Model (RAP).

The behavior definition enables transactional operations on Travel and Booking entities and introduces draft functionality to manage changes before they are saved.

## 2. Create the Behavior Definition

### Step 1: Open the Travel Interface CDS View

1. Open Eclipse ADT.
2. In the **Project Explorer**, expand the package `ZRAP_TRAVEL_3722`.
3. Locate the interface CDS view `ZI_RAP_Travel_3722`.
4. Right-click `ZI_RAP_Travel_3722`.
5. Select **New → Behavior Definition**.
6. Enter the behavior definition details and choose the managed implementation type.
7. Enable draft functionality.
8. Finish the wizard.

The behavior definition is created for the root Travel entity. Since Travel has a composition association with Booking, the Booking behavior can also be defined in the same behavior definition.

### Step 2: Define Travel Behavior

Open the newly created behavior definition and configure the Travel entity with:

- Managed implementation.
- Draft support.
- Create, update, and delete operations.
- Managed UUID numbering.
- Read-only and mandatory field restrictions.
- Lock and ETag handling.
- Mapping between CDS fields and the Travel database table.

Replace the generated Travel behavior section with the following code:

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

### Step 3: Define Booking Behavior

Add the Booking behavior definition below the Travel behavior definition in the same behavior definition object.

Configure Booking as a dependent entity of Travel with update and delete operations, draft support, dependent locking, and database field mapping.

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

## 3. Create Draft Tables

The behavior definition references two draft tables. These tables are used to store temporary changes to Travel and Booking records.

### Step 1: Create the Travel Draft Table

1. In the behavior definition, locate the line:

   `draft table zrap_dtrav_3722`

2. If the draft table does not exist, place the cursor on the table name.
3. Open the Quick Fix options using **Ctrl + 1**.
4. Select the option to create the missing draft table.
5. Confirm the creation of `ZRAP_DTRAV_3722`.

### Step 2: Create the Booking Draft Table

1. Locate the Booking draft table declaration:

   `draft table zrap_dbook_3722`

2. Place the cursor on the table name.
3. Open the Quick Fix options using **Ctrl + 1**.
4. Select the option to create the missing draft table.
5. Confirm the creation of `ZRAP_DBOOK_3722`.

Both draft tables are now available in the package.

## 4. Save and Activate the Objects

1. Save the behavior definition using **Ctrl + S**.
2. Open the Travel draft table and activate it.
3. Open the Booking draft table and activate it.
4. Return to the behavior definition.
5. Activate the behavior definition.
6. Check the **Problems** view for any remaining errors.

## 5. Fiori Application Preview

The Travel Management application was successfully opened using the OData V4 UI service created in Exercise 5.

### Travel List Page

The list report displays the available travel records with search, filtering, and navigation options.

![Travel List Page](images/fiori-travel-list.png)

### Travel Object Details

Selecting a travel record opens its object page. The page displays the travel information and the associated Booking records.

![Travel Object Details](images/fiori-travel-details.png)

## 6. Result

The managed behavior definition for the Travel and Booking entities has been created with draft support.

The Travel and Booking draft tables have also been created. The Travel Management Fiori application was successfully previewed, displaying the travel list and the details of an individual travel record along with its bookings.

The next development step is to implement the behavior implementation classes and continue with the remaining RAP configuration.
