# Exercise 5 – Business Service

## Introduction

In this exercise, the Travel Management CDS projection model is exposed as an OData V4 service using ABAP business services.

The service definition specifies the entities exposed by the application, while the service binding connects the definition to the OData V4 UI protocol.

## Exercise 5.1 – Create the Service Definition

The service definition specifies the entities that are exposed through the Travel Management application.

### Steps

1. Open package `ZRAP_TRAVEL_3722` in Eclipse ADT.
2. Navigate to **Core Data Services → Data Definitions**.
3. Right-click `ZC_RAP_TRAVEL_3722` and select **New Service Definition**.
4. Enter the following details:
   - Name: `ZUI_RAP_TRAVEL_3722`
   - Description: `Serv Definition for Travel App`
5. Assign a transport request and select **Finish**.
6. Replace the generated code with the following:

### Source Code

```abap
@EndUserText.label: 'Serv Definition for Travel App'

define service ZUI_RAP_TRAVEL_3722 {
  expose ZC_RAP_Travel_3722 as Travel;
  expose ZC_RAP_Booking_3722 as Booking;
  expose /DMO/I_Agency as Agency;
  expose /DMO/I_Customer as Customer;
  expose /DMO/I_Flight as Flight;
  expose /DMO/I_Carrier as Carrier;
  expose /DMO/I_Connection as Connection;
  expose /DMO/I_Airport as Airport;
  expose I_Currency as Currency;
  expose I_Country as country;
}
```

7. Save using `Ctrl + S`.
8. Activate the service definition using `Ctrl + F3`.

## Exercise 5.2 – Create the Service Binding

The service binding connects the service definition to the required communication protocol.

### Steps

1. In Project Explorer, expand **Business Services → Service Definitions**.
2. Right-click `ZUI_RAP_TRAVEL_3722` and select **New Service Binding**.
3. Enter the following details:
   - Name: `ZUI_RAP_TRAVEL_O4_3722`
   - Description: `OData V4 UI service for SAP Fiori Travel App`
   - Binding Type: `OData V4 - UI`
4. Assign a transport request and select **Finish**.
5. Open the newly created service binding.
6. Activate it using `Ctrl + F3`.
7. Click **Publish** after activation.
8. Wait until the Local Service Endpoint displays `Published`.

### Result

The OData V4 UI service binding is activated and published locally.

![Published Service Binding](images/service-binding.png)

## Exercise 5.3 – Preview the Travel Application

The SAP Fiori elements preview is used to test the published Travel Management service.

### Steps

1. Open `ZUI_RAP_TRAVEL_O4_3722` in Eclipse.
2. Locate the **Entity Set and Association** section.
3. Select the `Travel` entity set.
4. Double-click `Travel`, or right-click and select **Open Fiori elements App Preview**.
5. The Travel application opens in the browser.
6. Sign in using your SAP trial account if requested.
7. Click **Go** to load the travel records.

### Application Features

- **Travel List Report:** Displays available Travel records.
- **Agency Value Help:** Allows filtering using `AgencyID`.
- **Full-Text Search:** Searches travel records.
- **Travel Object Page:** Opens an individual Travel record.
- **Booking Section:** Displays associated Booking records.
- **Booking Navigation:** Allows navigation to Booking details.

### Result

The SAP Fiori elements Travel application successfully opens and displays the Travel records.

![Travel Fiori Application](images/fiori-app.png)

### Troubleshooting

During the preview, the browser initially displayed the following error:

`App could not be opened because the SAP UI5 component of the application could not be loaded.`

Refreshing the browser using `F5` resolved the issue, and the application loaded successfully.

## Result

The Travel Management business service has been created successfully.

- Created and activated the service definition.
- Created and activated the OData V4 UI service binding.
- Published the service locally.
- Opened the SAP Fiori elements Travel application.
- Verified that Travel records could be displayed.

## Technical Information

| Property | Value |
|---|---|
| Application | Travel Management |
| ABAP Package | `ZRAP_TRAVEL_3722` |
| Group ID | `3722` |
| Service Definition | `ZUI_RAP_TRAVEL_3722` |
| Service Binding | `ZUI_RAP_TRAVEL_O4_3722` |
| Binding Type | OData V4 - UI |
| Development Tool | Eclipse ADT |
| Git Branch | `main` |

## Next Exercise

Continue with **Exercise 6 – Business Object Behavior** to implement the behavior and business logic of the Travel and Booking entities.
