# Exercise 1 – Database Tables and Demo Data

## 1. Objective

The objective of this step is to create two database tables to store travel and booking information and develop a helper class to populate both tables with sample data.

The data model consists of two transactional tables:

- Travel
- Booking

The implementation reuses master and reference data from the ABAP Flight Reference Scenario (`/DMO/`), including Agency, Customer and Flight data.

## 2. Development Objects

| Object Type    | Object Name                   | Description                           |
| -------------- | ----------------------------- | ------------------------------------- |
| Database Table | `ZRAP_ATRAV_3722`             | Travel data                           |
| Database Table | `ZRAP_ABOOK_3722`             | Booking data                          |
| ABAP Class     | `ZCL_GENERATE_DEMO_DATA_3722` | Generate travel and booking demo data |

## 3. Create the Travel Database Table

**Object Name:** `ZRAP_ATRAV_3722`

**Description:** Travel data

### Implementation Steps

1. Open Eclipse with ABAP Development Tools.
2. Navigate to package `ZRAP_TRAVEL_3722`.
3. Right-click the package and select **New → Other ABAP Repository Object**.
4. Search for `Database Table` and select it.
5. Enter `ZRAP_ATRAV_3722` as the name.
6. Enter `Travel data` as the description.
7. Assign a transport request and select Finish.
8. Replace the default source code with the following definition.
9. Save and activate the table.

### ABAP Source Code

```abap
@EndUserText.label : 'Travel data'
@AbapCatalog.enhancementCategory : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #C
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zrap_atrav_3722 {

  key client            : mandt not null;
  key travel_uuid       : sysuuid_x16 not null;
  travel_id             : /dmo/travel_id;
  agency_id             : /dmo/agency_id;
  customer_id           : /dmo/customer_id;
  begin_date            : /dmo/begin_date;
  end_date              : /dmo/end_date;

  @Semantics.amount.currencyCode : 'zrap_atrav_3722.currency_code'
  booking_fee           : /dmo/booking_fee;

  @Semantics.amount.currencyCode : 'zrap_atrav_3722.currency_code'
  total_price           : /dmo/total_price;

  currency_code         : /dmo/currency_code;
  description           : /dmo/description;
  overall_status        : /dmo/overall_status;
  created_by            : syuname;
  created_at            : timestampl;
  last_changed_by       : syuname;
  last_changed_at       : timestampl;
  local_last_changed_at : timestampl;
}
```

### Important Fields

| Field            | Purpose                          |
| ---------------- | -------------------------------- |
| `CLIENT`         | Client identification            |
| `TRAVEL_UUID`    | Technical key (16-byte UUID)     |
| `TRAVEL_ID`      | Human-readable travel identifier |
| `AGENCY_ID`      | Agency reference                 |
| `CUSTOMER_ID`    | Customer reference               |
| `BEGIN_DATE`     | Travel start date                |
| `END_DATE`       | Travel end date                  |
| `BOOKING_FEE`    | Booking fee                      |
| `TOTAL_PRICE`    | Total travel price               |
| `CURRENCY_CODE`  | Currency reference               |
| `OVERALL_STATUS` | Overall travel status            |

**Technical Notes:**

- The table uses `CLIENT` and `TRAVEL_UUID` as its composite key.
- UUID provides a unique technical identifier.
- The `@Semantics.amount.currencyCode` annotation connects the amount fields with `CURRENCY_CODE`.
- Administrative fields track record creation and modification.

## 4. Create the Booking Database Table

**Object Name:** `ZRAP_ABOOK_3722`

**Description:** Booking data

### Implementation Steps

1. Navigate to the **Database Tables** folder inside the package.
2. Right-click and select **New Database Table**.
3. Enter `ZRAP_ABOOK_3722` as the name.
4. Enter `Booking data` as the description.
5. Assign a transport request and select Finish.
6. Replace the default source code with the following definition.
7. Save and activate the table.

### ABAP Source Code

```abap
@EndUserText.label : 'Booking data'
@AbapCatalog.enhancementCategory : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #C
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zrap_abook_3722 {

  key client            : mandt not null;
  key booking_uuid      : sysuuid_x16 not null;
  travel_uuid           : sysuuid_x16 not null;
  booking_id            : /dmo/booking_id;
  booking_date          : /dmo/booking_date;
  customer_id           : /dmo/customer_id;
  carrier_id            : /dmo/carrier_id;
  connection_id         : /dmo/connection_id;
  flight_date           : /dmo/flight_date;

  @Semantics.amount.currencyCode : 'zrap_abook_3722.currency_code'
  flight_price          : /dmo/flight_price;

  currency_code         : /dmo/currency_code;
  created_by            : syuname;
  last_changed_by       : syuname;
  local_last_changed_at : timestampl;
}
```

### Important Fields

| Field           | Purpose                           |
| --------------- | --------------------------------- |
| `CLIENT`        | Client identification             |
| `BOOKING_UUID`  | Technical key (16-byte UUID)      |
| `TRAVEL_UUID`   | Associated travel identifier      |
| `BOOKING_ID`    | Human-readable booking identifier |
| `BOOKING_DATE`  | Booking date                      |
| `CUSTOMER_ID`   | Customer reference                |
| `CARRIER_ID`    | Airline carrier                   |
| `CONNECTION_ID` | Flight connection                 |
| `FLIGHT_DATE`   | Flight date                       |
| `FLIGHT_PRICE`  | Flight price                      |
| `CURRENCY_CODE` | Currency reference                |

**Technical Notes:**

- The table uses `CLIENT` and `BOOKING_UUID` as its composite key.
- `TRAVEL_UUID` associates a booking with its corresponding travel record.
- `@Semantics.amount.currencyCode` specifies the currency reference for `FLIGHT_PRICE`.
- Administrative fields are included to track record creation and changes.

## 5. Create the Demo Data Generator Class

**Object Name:** `ZCL_GENERATE_DEMO_DATA_3722`

**Description:** Generate travel and booking demo data

### Implementation Steps

1. Right-click package `ZRAP_TRAVEL_3722`.
2. Select **New → ABAP Class**.
3. Enter `ZCL_GENERATE_DEMO_DATA_3722` as the class name.
4. Enter `Generate travel and booking demo data` as the description.
5. Assign a transport request and select Finish.
6. Replace the default class implementation with the following code.
7. Save and activate the class.

### ABAP Source Code

```abap
CLASS zcl_generate_demo_data_3722 DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC.

  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.

  PROTECTED SECTION.
  PRIVATE SECTION.

ENDCLASS.


CLASS zcl_generate_demo_data_3722 IMPLEMENTATION.

  METHOD if_oo_adt_classrun~main.

    " Delete existing entries in the database tables
    DELETE FROM zrap_atrav_3722.
    DELETE FROM zrap_abook_3722.

    " Insert travel demo data
    INSERT zrap_atrav_3722 FROM (
      SELECT
        FROM /dmo/travel
        FIELDS
          uuid( )       AS travel_uuid,
          travel_id     AS travel_id,
          agency_id     AS agency_id,
          customer_id   AS customer_id,
          begin_date    AS begin_date,
          end_date      AS end_date,
          booking_fee   AS booking_fee,
          total_price   AS total_price,
          currency_code AS currency_code,
          description   AS description,
          CASE status
            WHEN 'B' THEN 'A' " Accepted
            WHEN 'X' THEN 'X' " Cancelled
            ELSE 'O'          " Open
          END           AS overall_status,
          createdby     AS created_by,
          createdat     AS created_at,
          lastchangedby AS last_changed_by,
          lastchangedat AS last_changed_at,
          lastchangedat AS local_last_changed_at
        ORDER BY travel_id UP TO 200 ROWS
    ).

    COMMIT WORK.

    " Insert booking demo data
    INSERT zrap_abook_3722 FROM (
      SELECT
        FROM /dmo/booking AS booking
        JOIN zrap_atrav_3722 AS z
          ON booking~travel_id = z~travel_id
        FIELDS
          uuid( )                 AS booking_uuid,
          z~travel_uuid           AS travel_uuid,
          booking~booking_id      AS booking_id,
          booking~booking_date    AS booking_date,
          booking~customer_id     AS customer_id,
          booking~carrier_id      AS carrier_id,
          booking~connection_id   AS connection_id,
          booking~flight_date     AS flight_date,
          booking~flight_price    AS flight_price,
          booking~currency_code   AS currency_code,
          z~created_by            AS created_by,
          z~last_changed_by       AS last_changed_by,
          z~last_changed_at       AS local_last_changed_at
    ).

    COMMIT WORK.

    out->write( 'Travel and booking demo data inserted.' ).

  ENDMETHOD.

ENDCLASS.
```

**Important:** The generator deletes existing entries from both custom tables before inserting sample data. Run it only when you intend to refresh the demo data.

**Source-code note:** The workshop listing contains a likely typo in the final booking field alias (`local_last_changed_by`). The code above uses `local_last_changed_at`, matching the actual table field. Verify the activation result in ADT.

### Explanation of the Class

- `IF_OO_ADT_CLASSRUN` allows the class to run as an executable console application.
- `DELETE FROM` removes previously inserted demo records.
- `/DMO/TRAVEL` supplies sample travel records.
- `UUID( )` generates unique technical identifiers.
- `CASE` converts the source travel status into the custom overall status.
- `/DMO/BOOKING` supplies sample booking records.
- The JOIN connects booking records to their corresponding travel records.
- `COMMIT WORK` saves the inserted data.
- `out->write` displays the execution result.

## 6. Execute and Verify Demo Data

### Run the Helper Class

1. Open `ZCL_GENERATE_DEMO_DATA_3722` in Eclipse.
2. Press **F9** to run the class as a console application.
3. Check the console output for:

```text
Travel and booking demo data inserted.
```

### Preview the Travel Table

1. Navigate to the **Database Tables** folder.
2. Select `ZRAP_ATRAV_3722`.
3. Press **F8** to preview the table contents.
4. Verify that travel records are available.

### Preview the Booking Table

1. Select `ZRAP_ABOOK_3722`.
2. Press **F8**.
3. Verify that booking records are available.

### Verification Checklist

- [ ] Travel table created and activated.
- [ ] Booking table created and activated.
- [ ] Demo data generator class created and activated.
- [ ] Class executed successfully using F9.
- [ ] Travel records verified using F8.
- [ ] Booking records verified using F8.

## 7. Expected Result

After completing this implementation:

- Two transactional database tables are created.
- Travel and booking data structures are available.
- The helper class generates sample data using the `/DMO/` reference scenario.
- Booking records are associated with their corresponding travel records.
- Both database tables can be previewed in Eclipse.

The database layer is now ready for the next development stage: **Core Data Services (CDS) Data Modeling**.
