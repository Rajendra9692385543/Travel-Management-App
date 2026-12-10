# Exercise 3 – CDS Data Model Projection

## Overview

In this exercise, the CDS data model projection is created on top of the Travel and Booking interface views developed in Exercise 2.

The projection layer exposes the required fields, search functionality, value helps, and associations for the Travel Management Application.

Two projection views are created:

| Projection View | Description |
|---|---|
| `ZC_RAP_TRAVEL_3722` | Travel BO Projection View |
| `ZC_RAP_BOOKING_3722` | Booking BO Projection View |

**Prerequisite:** The interface views `ZI_RAP_TRAVEL_3722` and `ZI_RAP_BOOKING_3722` must already be created and activated.

## Exercise 3.1 – Create the Travel Projection View

### Procedure

1. Open package `ZRAP_TRAVEL_3722` in Eclipse ADT.
2. Expand **Core Data Services → Data Definitions**.
3. Right-click `ZI_RAP_TRAVEL_3722` and select **New Data Definition**.
4. Enter the following details:
   - Name: `ZC_RAP_TRAVEL_3722`
   - Description: `Travel BO projection view`
5. Assign a transport request and select **Finish**.
6. Replace the generated template with the following source code.

### Source Code

```abap
@EndUserText.label: 'Travel BO projection view'
@AccessControl.authorizationCheck: #CHECK
@Search.searchable: true
@Metadata.allowExtensions: true

@ObjectModel.semanticKey: ['TravelID']

define root view entity ZC_RAP_Travel_3722
  as projection on ZI_RAP_Travel_3722 as Travel
{
  key TravelUUID,
      @Search.defaultSearchElement: true
      TravelID,
      @Consumption.valueHelpDefinition: [{ entity: { name: '/DMO/I_Agency', element: 'AgencyID'} }]
      @ObjectModel.text.element: ['AgencyName']
      @Search.defaultSearchElement: true
      AgencyID,
      _Agency.Name       as AgencyName,
      @Consumption.valueHelpDefinition: [{ entity: { name: '/DMO/I_Customer', element: 'CustomerID'} }]
      @ObjectModel.text.element: ['CustomerName']
      @Search.defaultSearchElement: true
      CustomerID,
      _Customer.LastName as CustomerName,
      BeginDate,
      EndDate,
      @Semantics.amount.currencyCode: 'CurrencyCode'
      BookingFee,
      @Semantics.amount.currencyCode: 'CurrencyCode'
      TotalPrice,
      @Consumption.valueHelpDefinition: [{ entity: { name: 'I_Currency', element: 'Currency'} }]
      CurrencyCode,
      Description,
      TravelStatus,
      LastChangedAt,
      LocalLastChangedAt,

      /* Associations */
      _Agency,
      _Booking : redirected to composition child ZC_RAP_Booking_3722,
      _Currency,
      _Customer
}
```

7. Save the definition using `Ctrl + S`.
8. Do not activate it yet. The Booking projection view must also be created before activation.

The `_Booking` association is redirected to the Booking projection view using `redirected to composition child`.

## Exercise 3.2 – Create the Booking Projection View

### Procedure

1. In **Data Definitions**, right-click `ZI_RAP_BOOKING_3722`.
2. Select **New Data Definition**.
3. Enter the following details:
   - Name: `ZC_RAP_BOOKING_3722`
   - Description: `Booking BO projection view`
4. Assign a transport request and select **Finish**.
5. Replace the generated template with the following source code.

### Source Code

```abap
@EndUserText.label: 'Booking BO projection view'
@AccessControl.authorizationCheck: #CHECK
@Search.searchable: true
@Metadata.allowExtensions: true

define view entity ZC_RAP_Booking_3722
  as projection on ZI_RAP_Booking_3722 as Booking
{
  key BookingUUID,
      TravelUUID,
      @Search.defaultSearchElement: true
      BookingID,
      BookingDate,
      @Consumption.valueHelpDefinition: [{ entity : {name: '/DMO/I_Customer', element: 'CustomerID'  } }]
      @ObjectModel.text.element: ['CustomerName']
      @Search.defaultSearchElement: true
      CustomerID,
      _Customer.LastName as CustomerName,
      @Consumption.valueHelpDefinition: [{entity: {name: '/DMO/I_Carrier', element: 'AirlineID' }}]
      @ObjectModel.text.element: ['CarrierName']
      CarrierID,
      _Carrier.Name      as CarrierName,
      @Consumption.valueHelpDefinition: [ {entity: {name: '/DMO/I_Flight', element: 'ConnectionID'},
                                           additionalBinding: [ { localElement: 'CarrierID',    element: 'AirlineID' },
                                                                { localElement: 'FlightDate',   element: 'FlightDate',   usage: #RESULT},
                                                                { localElement: 'FlightPrice',  element: 'Price',        usage: #RESULT },
                                                                { localElement: 'CurrencyCode', element: 'CurrencyCode', usage: #RESULT } ] } ]
      ConnectionID,
      FlightDate,
      @Semantics.amount.currencyCode: 'CurrencyCode'
      FlightPrice,
      @Consumption.valueHelpDefinition: [{entity: {name: 'I_Currency', element: 'Currency' }}]
      CurrencyCode,
      LocalLastChangedAt,

      /* Associations */
      _Travel : redirected to parent ZC_RAP_Travel_3722,
      _Customer,
      _Carrier,
      _Connection,
      _Flight
}
```

6. Save the definition using `Ctrl + S`.
7. Do not activate it individually.

The `_Travel` association is redirected to the Travel projection view using `redirected to parent`. This establishes the parent relationship in the projected data model.

## Exercise 3.3 – Activate the CDS Data Model Projection

The Travel and Booking projection views reference each other through their composition and parent associations. Therefore, both views must be activated together for their initial activation.

### Procedure

1. Expand **Core Data Services → Data Definitions** in package `ZRAP_TRAVEL_3722`.
2. Select `ZC_RAP_TRAVEL_3722`.
3. Hold `Ctrl` and select `ZC_RAP_BOOKING_3722`.
4. Right-click the selected definitions.
5. Select **Activate**.

Alternatively, use **Activate All** with `Ctrl + Shift + F3`.

After successful activation, both projection views should appear as active Data Definitions in the package.

## Data Model Relationship

The projection views establish the following relationship:

```text
ZC_RAP_TRAVEL_3722
        |
        | Composition
        v
ZC_RAP_BOOKING_3722
```

- **Travel Projection:** Represents the root entity of the Travel business object.
- **Booking Projection:** Represents the child entity associated with a Travel record.
- **Redirected Associations:** Connect the projection views while preserving their parent-child relationship.

## Result

The Travel and Booking CDS projection views have been created and activated successfully. The projection layer now exposes the required business fields, search annotations, value helps, and redirected associations.

## Technical Information

| Property | Value |
|---|---|
| Application | Travel Management |
| Package | `ZRAP_TRAVEL_3722` |
| Group ID | `3722` |
| Travel Projection | `ZC_RAP_TRAVEL_3722` |
| Booking Projection | `ZC_RAP_BOOKING_3722` |
| Development Tool | Eclipse ADT |
| Git Branch | `main` |
