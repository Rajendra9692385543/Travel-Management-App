# Exercise 4 – Metadata Extensions

## Overview

In this exercise, UI metadata is added to the Travel and Booking CDS projection views created in Exercise 3.

Metadata extensions define how the data model is presented in SAP Fiori elements, including list report columns, object page sections, identification fields, search fields, and header information.

Two metadata extensions are created:

| Metadata Extension    | Description                                    |
| --------------------- | ---------------------------------------------- |
| `ZC_RAP_TRAVEL_3722`  | UI annotations for the Travel projection view  |
| `ZC_RAP_BOOKING_3722` | UI annotations for the Booking projection view |

**Prerequisite:** The Travel and Booking projection views must already exist and be activated.

## Exercise 4.1 – Annotate the Travel Projection View

### Procedure

1. Open package `ZRAP_TRAVEL_3722` in Eclipse ADT.
2. Navigate to **Core Data Services → Data Definitions**.
3. Right-click `ZC_RAP_TRAVEL_3722` and select **New Metadata Extension**.
4. Enter the following details:
   - Name: `ZC_RAP_TRAVEL_3722`
   - Description: `UI Annotations for ZC_RAP_TRAVEL_3722`
5. Assign a transport request and select **Finish**.
6. Replace the generated template with the following source code.

### Source Code

```abap
@Metadata.layer: #CORE
@UI: {
  headerInfo: { typeName: 'Travel',
                typeNamePlural: 'Travels',
                title: { type: #STANDARD, label: 'Travel', value: 'TravelID' } },
  presentationVariant: [{ sortOrder: [{ by: 'TravelID', direction: #DESC }], visualizations: [{type: #AS_LINEITEM}] }]
}

annotate view ZC_RAP_Travel_3722 with
{
  @UI.facet: [ { id:              'Travel',
                 purpose:         #STANDARD,
                 type:            #IDENTIFICATION_REFERENCE,
                 label:           'Travel',
                 position:        10 },
               { id:              'Booking',
                 purpose:         #STANDARD,
                 type:            #LINEITEM_REFERENCE,
                 label:           'Booking',
                 position:        20,
                 targetElement:   '_Booking'} ]

  @UI:{ identification: [{ position: 1, label: 'Travel UUID' }] }
  TravelUUID;

  @UI: { lineItem:       [ { position: 10 } ],
         identification: [ { position: 10 } ],
         selectionField: [ { position: 10 } ] }
  TravelID;

  @UI: { lineItem:       [ { position: 20 } ],
         identification: [ { position: 20 } ],
         selectionField: [ { position: 20 } ] }
  AgencyID;

  @UI: { lineItem:       [ { position: 30 } ],
         identification: [ { position: 30 } ],
         selectionField: [ { position: 30 } ] }
  CustomerID;

  @UI: { lineItem:       [ { position: 40 } ],
         identification: [ { position: 40 } ] }
  BeginDate;

  @UI: { lineItem:       [ { position: 50 } ],
         identification: [ { position: 50 } ] }
  EndDate;

  @UI: { lineItem:       [ { position: 60 } ],
         identification: [ { position: 60 } ] }
  BookingFee;

  @UI: { lineItem:       [ { position: 70 } ],
         identification: [ { position: 70 } ] }
  TotalPrice;

  @UI: { lineItem:       [ { position: 80 } ],
         identification: [ { position: 80 } ] }
  Description;

  @UI: { lineItem:       [ { position: 90 } ],
         identification: [ { position: 90 } ] }
  TravelStatus;

  @UI.hidden: true
  LastChangedAt;

  @UI.hidden: true
  LocalLastChangedAt;

  @UI.selectionField: [{ element: '_Booking.CarrierID', position: 40 }]
  _Booking;
}
```

7. Save the metadata extension using `Ctrl + S`.
8. Activate it using `Ctrl + F3`.

The Travel metadata extension defines the Travel header, presentation order, list report columns, selection fields, and object page facets. The `_Booking` facet displays the associated Booking records as a separate section.

## Exercise 4.2 – Annotate the Booking Projection View

### Procedure

1. Navigate to **Core Data Services → Data Definitions**.
2. Right-click `ZC_RAP_BOOKING_3722` and select **New Metadata Extension**.
3. Enter the following details:
   - Name: `ZC_RAP_BOOKING_3722`
   - Description: `UI Annotations for ZC_RAP_BOOKING_3722`
4. Assign a transport request and select **Finish**.
5. Replace the generated template with the following source code.

### Source Code

```abap
@Metadata.layer: #CORE
@UI: {
  headerInfo: { typeName: 'Booking',
                typeNamePlural: 'Bookings',
                title: { type: #STANDARD, value: 'BookingID' } }
}

annotate view ZC_RAP_Booking_3722 with
{
  @UI.facet: [ { id:            'Booking',
                 purpose:       #STANDARD,
                 type:          #IDENTIFICATION_REFERENCE,
                 label:         'Booking',
                 position:      10 } ]

  @UI: { identification: [ { position: 10, label: 'Booking UUID' } ] }
  BookingUUID;

  @UI.hidden: true
  TravelUUID;

  @UI: { lineItem:       [ { position: 20 } ],
         identification: [ { position: 20 } ] }
  BookingID;

  @UI: { lineItem:       [ { position: 30 } ],
         identification: [ { position: 30 } ] }
  BookingDate;

  @UI: { lineItem:       [ { position: 40 } ],
         identification: [ { position: 40 } ] }
  CustomerID;

  @UI: { lineItem:       [ { position: 50 } ],
         identification: [ { position: 50 } ] }
  CarrierID;

  @UI: { lineItem:       [ { position: 60 } ],
         identification: [ { position: 60 } ] }
  ConnectionID;

  @UI: { lineItem:       [ { position: 70 } ],
         identification: [ { position: 70 } ] }
  FlightDate;

  @UI: { lineItem:       [ { position: 80 } ],
         identification: [ { position: 80 } ] }
  FlightPrice;

  @UI.hidden: true
  LocalLastChangedAt;
}
```

6. Save the metadata extension using `Ctrl + S`.
7. Activate it using `Ctrl + F3`.

The Booking metadata extension defines the Booking header, object page identification section, and list report columns. The technical `TravelUUID` and `LocalLastChangedAt` fields are hidden from the UI.

## Result

The Travel and Booking metadata extensions have been created and activated successfully.

The CDS projection model now contains UI annotations that define how Travel and Booking information is organized and displayed in the SAP Fiori elements application.

## Technical Information

| Property                   | Value                 |
| -------------------------- | --------------------- |
| Application                | Travel Management     |
| ABAP Package               | `ZRAP_TRAVEL_3722`    |
| Group ID                   | `3722`                |
| Travel Metadata Extension  | `ZC_RAP_TRAVEL_3722`  |
| Booking Metadata Extension | `ZC_RAP_BOOKING_3722` |
| Development Tool           | Eclipse ADT           |
| Git Branch                 | `main`                |
