# Exercise 2 – Create CDS Interface Views

## Objective

Create the Travel and Booking interface CDS views for the Travel Management Application. These views define the data model and relationships between Travel and Booking entities.

## Development Environment

- **IDE:** Eclipse with ABAP Development Tools (ADT)
- **ABAP Package:** `ZRAP_TRAVEL_3722`
- **Group ID:** `3722`
- **Repository:** [Travel-Management-App](https://github.com/Rajendra9692385543/Travel-Management-App)

## Step 1: Create the Travel Interface CDS View

1. Open Eclipse and navigate to the ABAP Project Explorer.
2. Expand package `ZRAP_TRAVEL_3722`.
3. Right-click the package and select **New → Other ABAP Repository Object**.
4. Search for **Data Definition** and select it.
5. Enter the following details:
   - Name: `ZI_RAP_TRAVEL_3722`
   - Description: `Travel BO view`
6. Select the appropriate transport request and finish the creation.
7. Replace the generated template with the following code:

```abap
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Travel BO view'

define root view entity ZI_RAP_Travel_3722
  as select from zrap_atrav_3722 as Travel

  composition [0..*] of ZI_RAP_Booking_3722 as _Booking

  association [0..1] to /DMO/I_Agency as _Agency
    on $projection.AgencyID = _Agency.AgencyID

  association [0..1] to /DMO/I_Customer as _Customer
    on $projection.CustomerID = _Customer.CustomerID

  association [0..1] to I_Currency as _Currency
    on $projection.CurrencyCode = _Currency.Currency

{
  key travel_uuid           as TravelUUID,
      travel_id             as TravelID,
      agency_id             as AgencyID,
      customer_id           as CustomerID,
      begin_date            as BeginDate,
      end_date              as EndDate,
      @Semantics.amount.currencyCode: 'CurrencyCode'
      booking_fee           as BookingFee,
      @Semantics.amount.currencyCode: 'CurrencyCode'
      total_price           as TotalPrice,
      currency_code         as CurrencyCode,
      description           as Description,
      overall_status        as TravelStatus,
      @Semantics.user.createdBy: true
      created_by            as CreatedBy,
      @Semantics.systemDateTime.createdAt: true
      created_at             as CreatedAt,
      @Semantics.user.lastChangedBy: true
      last_changed_by       as LastChangedBy,
      @Semantics.systemDateTime.lastChangedAt: true
      last_changed_at       as LastChangedAt,
      @Semantics.systemDateTime.localInstanceLastChangedAt: true
      local_last_changed_at as LocalLastChangedAt,
      _Booking,
      _Agency,
      _Customer,
      _Currency
}
```

8. Save the CDS view.

## Step 2: Create the Booking Interface CDS View

1. Right-click package `ZRAP_TRAVEL_3722`.
2. Select **New → Other ABAP Repository Object**.
3. Search for **Data Definition** and select it.
4. Enter the following details:
   - Name: `ZI_RAP_BOOKING_3722`
   - Description: `Booking BO view`
5. Select the appropriate transport request and finish the creation.
6. Replace the generated template with the following code:

```abap
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Booking BO view'

define view entity ZI_RAP_Booking_3722
  as select from zrap_abook_3722 as Booking

  association to parent ZI_RAP_Travel_3722 as _Travel
    on $projection.TravelUUID = _Travel.TravelUUID

  association [0..1] to /DMO/I_Customer as _Customer
    on $projection.CustomerID = _Customer.CustomerID

  association [0..1] to /DMO/I_Carrier as _Carrier
    on $projection.CarrierID = _Carrier.CarrierID

  association [0..1] to /DMO/I_Connection as _Connection
    on  $projection.CarrierID   = _Connection.CarrierID
    and $projection.ConnectionID = _Connection.ConnectionID

  association [0..1] to /DMO/I_Flight as _Flight
    on  $projection.CarrierID    = _Flight.AirlineID
    and $projection.ConnectionID = _Flight.ConnectionID
    and $projection.FlightDate   = _Flight.FlightDate

  association [0..1] to I_Currency as _Currency
    on $projection.CurrencyCode = _Currency.Currency
{
  key booking_uuid           as BookingUUID,
      travel_uuid            as TravelUUID,
      booking_id             as BookingID,
      booking_date           as BookingDate,
      customer_id            as CustomerID,
      carrier_id             as CarrierID,
      connection_id          as ConnectionID,
      flight_date            as FlightDate,
      @Semantics.amount.currencyCode: 'CurrencyCode'
      flight_price           as FlightPrice,
      currency_code          as CurrencyCode,
      @Semantics.user.createdBy: true
      created_by             as CreatedBy,
      @Semantics.user.lastChangedBy: true
      last_changed_by        as LastChangedBy,
      @Semantics.systemDateTime.localInstanceLastChangedAt: true
      local_last_changed_at  as LocalLastChangedAt,
      _Travel,
      _Customer,
      _Carrier,
      _Connection,
      _Flight,
      _Currency
}
```

7. Save the CDS view.

## Step 3: Activate Both CDS Views

The Travel view contains a composition referencing the Booking view, while the Booking view has a parent association referencing the Travel view. Therefore, both views depend on each other.

1. Open the package in Project Explorer.
2. Locate `ZI_RAP_TRAVEL_3722` and `ZI_RAP_BOOKING_3722` under **Data Definitions**.
3. Select both CDS views using `Ctrl` + click.
4. Right-click the selected objects.
5. Select **Activate**.

Alternatively, use mass activation with `Ctrl + Shift + F3` when both views are open and ready for activation.

## Step 4: Verify the CDS Views

1. Expand the package `ZRAP_TRAVEL_3722`.
2. Open **Core Data Services → Data Definitions**.
3. Confirm that both `ZI_RAP_TRAVEL_3722` and `ZI_RAP_BOOKING_3722` are available.
4. Open each CDS view and verify that it is activated successfully.
5. Check that the Travel view contains the `_Booking` composition and the Booking view contains the `_Travel` parent association.

## Result

The Travel and Booking interface CDS views have been created and activated successfully. The data model now contains the relationship between Travel and Booking entities, along with the required associations to agency, customer, carrier, connection, flight, and currency data.

## Project Information

| Property | Value |
|---|---|
| Application | Travel Management |
| ABAP Package | `ZRAP_TRAVEL_3722` |
| Group ID | `3722` |
| Repository | Travel-Management-App |
| Branch | `main` |
