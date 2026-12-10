# Exercise 8 – Determinations

## 1. Objective

In this exercise, we will add determinations to the Travel and Booking entities of the Travel Management application.

Determinations are automatically executed by the RAP framework when specified conditions are fulfilled.

We will implement the following determinations:

**Travel determinations**

- `setInitialStatus` – Sets the status of a newly created Travel record to `Open`.
- `calculateTotalPrice` – Recalculates the total travel price when the booking fee or currency changes.
- `calculateTravelID` – Generates a semantic Travel ID when a new Travel record is saved.

**Booking determinations**

- `calculateBookingID` – Generates a Booking ID for newly created bookings.
- `calculateTotalPrice` – Recalculates the associated Travel's total price when the flight price or currency changes.

## 2. Add Determinations to the Base Behavior Definition

### Step 1: Open the Base Behavior Definition

1. Open your project in Eclipse ADT.
2. Expand your package `ZRAP_TRAVEL_3722` in Project Explorer.
3. Find `ZI_RAP_Travel_3722`.
4. Double-click it to open the behavior definition.

Alternatively, press **Ctrl + Shift + A**, search for `ZI_RAP_Travel_3722`, and open it.

### Step 2: Add Determinations to the Travel Entity

1. Find the `Travel` entity in the behavior definition.
2. Locate the action declarations added in Exercise 7.
3. Immediately below the action declarations, add:

```abap
determination setInitialStatus    on modify { create; }
determination calculateTotalPrice on modify { field BookingFee, CurrencyCode; }
determination calculateTravelID   on save   { create; }
```

These declarations define when each Travel determination should run.

### Step 3: Add Determinations to the Booking Entity

1. Scroll down to the `Booking` entity in the same behavior definition.
2. Find its existing field declarations.
3. Immediately after the field declarations, add:

```abap
determination calculateBookingID  on modify { create; }
determination calculateTotalPrice on modify { field FlightPrice, CurrencyCode; }
```

### Step 4: Save and Activate

1. Press **Ctrl + S** to save the behavior definition.
2. Press **Ctrl + F3** to activate it.
3. Check the Problems view for activation errors.

## 3. Implement the Travel Determinations

### Step 1: Open the Travel Behavior Implementation Class

1. In Project Explorer, find `ZBP_I_RAP_TRAVEL_3722`.
2. Double-click the class.
3. Open the **Local Types** tab.

### Step 2: Replace the Local Types Code

1. Open the workshop source file:

   `EX8_1_CLAS_ZBP_I_RAP_TRAVEL.txt`

2. Copy the complete source code from the workshop file.
3. Return to Eclipse.
4. Open the **Local Types** tab of `ZBP_I_RAP_TRAVEL_3722`.
5. Replace the entire existing code with the copied source code.
6. Find every occurrence of `####`.
7. Replace `####` with your group ID:

   `3722`

The complete implementation is provided below.

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.

    CONSTANTS:
      BEGIN OF travel_status,
        open     TYPE c LENGTH 1 VALUE 'O',
        accepted TYPE c LENGTH 1 VALUE 'A',
        canceled TYPE c LENGTH 1 VALUE 'X',
      END OF travel_status.

    METHODS CalculateTravelID FOR DETERMINE ON SAVE
      IMPORTING keys FOR travel~CalculateTravelID.

    METHODS setInitialStatus FOR DETERMINE ON MODIFY
      IMPORTING keys FOR Travel~setInitialStatus.

    METHODS acceptTravel FOR MODIFY
      IMPORTING keys FOR ACTION Travel~acceptTravel RESULT result.

    METHODS rejectTravel FOR MODIFY
      IMPORTING keys FOR ACTION Travel~rejectTravel RESULT result.

    METHODS get_features FOR FEATURES
      IMPORTING keys REQUEST requested_features FOR Travel RESULT result.

    METHODS recalctotalprice FOR MODIFY
      IMPORTING keys FOR ACTION travel~recalcTotalPrice.

    METHODS calculateTotalPrice FOR DETERMINE ON MODIFY
      IMPORTING keys FOR Travel~calculateTotalPrice.

ENDCLASS.


CLASS lhc_Travel IMPLEMENTATION.

  METHOD CalculateTravelID.

    READ ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        FIELDS ( TravelID ) WITH CORRESPONDING #( keys )
      RESULT DATA(travels).

    DELETE travels WHERE TravelID IS NOT INITIAL.
    CHECK travels IS NOT INITIAL.

    SELECT SINGLE
        FROM zrap_atrav_3722
        FIELDS MAX( travel_id ) AS travelID
        INTO @DATA(max_travelid).

    MODIFY ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        UPDATE
          FROM VALUE #( FOR travel IN travels INDEX INTO i (
            %tky              = travel-%tky
            TravelID          = max_travelid + i
            %control-TravelID = if_abap_behv=>mk-on ) )
      REPORTED DATA(update_reported).

    reported = CORRESPONDING #( DEEP update_reported ).

  ENDMETHOD.


  METHOD setInitialStatus.

    READ ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        FIELDS ( TravelStatus ) WITH CORRESPONDING #( keys )
      RESULT DATA(travels).

    DELETE travels WHERE TravelStatus IS NOT INITIAL.
    CHECK travels IS NOT INITIAL.

    MODIFY ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        UPDATE
          FIELDS ( TravelStatus )
          WITH VALUE #( FOR travel IN travels
            ( %tky         = travel-%tky
              TravelStatus = travel_status-open ) )
      REPORTED DATA(update_reported).

    reported = CORRESPONDING #( DEEP update_reported ).

  ENDMETHOD.


  METHOD acceptTravel.

    MODIFY ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        UPDATE
          FIELDS ( TravelStatus )
          WITH VALUE #( FOR key IN keys
            ( %tky         = key-%tky
              TravelStatus = travel_status-accepted ) )
      FAILED failed
      REPORTED reported.

    READ ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(travels).

    result = VALUE #( FOR travel IN travels
      ( %tky   = travel-%tky
        %param = travel ) ).

  ENDMETHOD.


  METHOD rejectTravel.

    MODIFY ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        UPDATE
          FIELDS ( TravelStatus )
          WITH VALUE #( FOR key IN keys
            ( %tky         = key-%tky
              TravelStatus = travel_status-canceled ) )
      FAILED failed
      REPORTED reported.

    READ ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(travels).

    result = VALUE #( FOR travel IN travels
      ( %tky   = travel-%tky
        %param = travel ) ).

  ENDMETHOD.


  METHOD get_features.

    READ ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        FIELDS ( TravelStatus ) WITH CORRESPONDING #( keys )
      RESULT DATA(travels)
      FAILED failed.

    result =
      VALUE #(
        FOR travel IN travels
          LET is_accepted = COND #(
                WHEN travel-TravelStatus = travel_status-accepted
                THEN if_abap_behv=>fc-o-disabled
                ELSE if_abap_behv=>fc-o-enabled )
              is_rejected = COND #(
                WHEN travel-TravelStatus = travel_status-canceled
                THEN if_abap_behv=>fc-o-disabled
                ELSE if_abap_behv=>fc-o-enabled )
          IN
            ( %tky                 = travel-%tky
              %action-acceptTravel = is_accepted
              %action-rejectTravel = is_rejected
            ) ).

  ENDMETHOD.


  METHOD recalctotalprice.

    TYPES: BEGIN OF ty_amount_per_currencycode,
             amount        TYPE /dmo/total_price,
             currency_code TYPE /dmo/currency_code,
           END OF ty_amount_per_currencycode.

    DATA amount_per_currencycode
      TYPE STANDARD TABLE OF ty_amount_per_currencycode.

    READ ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        FIELDS ( BookingFee CurrencyCode )
        WITH CORRESPONDING #( keys )
      RESULT DATA(travels).

    DELETE travels WHERE CurrencyCode IS INITIAL.

    LOOP AT travels ASSIGNING FIELD-SYMBOL(<travel>).

      amount_per_currencycode = VALUE #(
        ( amount        = <travel>-BookingFee
          currency_code = <travel>-CurrencyCode ) ).

      READ ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
        ENTITY Travel BY \_Booking
          FIELDS ( FlightPrice CurrencyCode )
        WITH VALUE #( ( %tky = <travel>-%tky ) )
        RESULT DATA(bookings).

      LOOP AT bookings INTO DATA(booking)
        WHERE CurrencyCode IS NOT INITIAL.

        COLLECT VALUE ty_amount_per_currencycode(
          amount        = booking-FlightPrice
          currency_code = booking-CurrencyCode
        ) INTO amount_per_currencycode.

      ENDLOOP.

      CLEAR <travel>-TotalPrice.

      LOOP AT amount_per_currencycode
        INTO DATA(single_amount_per_currencycode).

        IF single_amount_per_currencycode-currency_code =
           <travel>-CurrencyCode.

          <travel>-TotalPrice +=
            single_amount_per_currencycode-amount.

        ELSE.

          /dmo/cl_flight_amdp=>convert_currency(
            EXPORTING
              iv_amount               = single_amount_per_currencycode-amount
              iv_currency_code_source = single_amount_per_currencycode-currency_code
              iv_currency_code_target = <travel>-CurrencyCode
              iv_exchange_rate_date   = cl_abap_context_info=>get_system_date( )
            IMPORTING
              ev_amount               = DATA(total_booking_price_per_curr)
          ).

          <travel>-TotalPrice += total_booking_price_per_curr.

        ENDIF.

      ENDLOOP.

    ENDLOOP.

    MODIFY ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        UPDATE FIELDS ( TotalPrice )
        WITH CORRESPONDING #( travels ).

  ENDMETHOD.


  METHOD calculateTotalPrice.

    MODIFY ENTITIES OF zi_rap_travel_3722 IN LOCAL MODE
      ENTITY Travel
        EXECUTE recalcTotalPrice
        FROM CORRESPONDING #( keys )
      REPORTED DATA(execute_reported).

    reported = CORRESPONDING #( DEEP execute_reported ).

  ENDMETHOD.

ENDCLASS.
```

### Step 3: Understand the Travel Determinations

The Travel implementation contains three determinations:

- **setInitialStatus:** Sets the status of a newly created Travel record to `Open`.
- **calculateTotalPrice:** Calls the internal action `recalcTotalPrice` from Exercise 7 to update the total price.
- **calculateTravelID:** Generates a semantic Travel ID when a new Travel record is saved.

The Travel UUID remains the technical key generated by the RAP framework. Travel ID is an additional readable identifier. This example does not guarantee gap-free or unique Travel IDs.

The class also retains the action methods from Exercise 7, including `acceptTravel`, `rejectTravel`, `get_features`, and `recalctotalprice`.

### Step 4: Save and Activate

1. Press **Ctrl + S**.
2. Press **Ctrl + F3**.
3. Check the Problems view.
4. Make sure the class activates without errors.

## 4. Implement the Booking Determinations

### Step 1: Open the Booking Behavior Implementation Class

1. In Project Explorer, find `ZBP_I_RAP_BOOKING_3722`.
2. Double-click the class.
3. Open the **Local Types** tab.

### Step 2: Replace the Local Types Code

1. Open the workshop source file:

   `EX8_1_CLAS_ZBP_I_RAP_BOOKING.txt`

2. Copy the complete source code.
3. Return to Eclipse.
4. Open the **Local Types** tab of `ZBP_I_RAP_BOOKING_3722`.
5. Replace the entire existing code with the copied code.
6. Replace every occurrence of `####` with `3722`.

The complete implementation is provided below.

```abap
CLASS lhc_Booking DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.

    METHODS calculateBookingID FOR DETERMINE ON MODIFY
      IMPORTING keys FOR Booking~CalculateBookingID.

    METHODS calculateTotalPrice FOR DETERMINE ON MODIFY
      IMPORTING keys FOR Booking~calculateTotalPrice.

ENDCLASS.


CLASS lhc_Booking IMPLEMENTATION.

  METHOD calculateBookingID.

    DATA max_bookingid TYPE /dmo/booking_id.
    DATA update TYPE TABLE FOR UPDATE ZI_RAP_Travel_3722\Booking.

    READ ENTITIES OF ZI_RAP_Travel_3722 IN LOCAL MODE
      ENTITY Booking BY \_Travel
        FIELDS ( TravelUUID )
        WITH CORRESPONDING #( keys )
      RESULT DATA(travels).

    LOOP AT travels INTO DATA(travel).

      READ ENTITIES OF ZI_RAP_Travel_3722 IN LOCAL MODE
        ENTITY Travel BY \_Booking
          FIELDS ( BookingID )
          WITH VALUE #( ( %tky = travel-%tky ) )
        RESULT DATA(bookings).

      max_bookingid = '0000'.

      LOOP AT bookings INTO DATA(booking).
        IF booking-BookingID > max_bookingid.
          max_bookingid = booking-BookingID.
        ENDIF.
      ENDLOOP.

      LOOP AT bookings INTO booking
        WHERE BookingID IS INITIAL.

        max_bookingid += 10.

        APPEND VALUE #(
          %tky      = booking-%tky
          BookingID = max_bookingid
        ) TO update.

      ENDLOOP.

    ENDLOOP.

    MODIFY ENTITIES OF ZI_RAP_Travel_3722 IN LOCAL MODE
      ENTITY Booking
        UPDATE FIELDS ( BookingID )
        WITH update
      REPORTED DATA(update_reported).

    reported = CORRESPONDING #( DEEP update_reported ).

  ENDMETHOD.


  METHOD calculateTotalPrice.

    READ ENTITIES OF ZI_RAP_Travel_3722 IN LOCAL MODE
      ENTITY Booking BY \_Travel
        FIELDS ( TravelUUID )
        WITH CORRESPONDING #( keys )
      RESULT DATA(travels)
      FAILED DATA(read_failed).

    MODIFY ENTITIES OF ZI_RAP_Travel_3722 IN LOCAL MODE
      ENTITY Travel
        EXECUTE recalcTotalPrice
        FROM CORRESPONDING #( travels )
      REPORTED DATA(execute_reported).

    reported = CORRESPONDING #( DEEP execute_reported ).

  ENDMETHOD.

ENDCLASS.
```

### Step 3: Understand the Booking Determinations

The Booking implementation contains two determinations:

- **calculateBookingID:** Generates a Booking ID for newly created bookings that do not yet have an ID. It reads the associated Travel and its existing bookings, then assigns IDs in increments of 10.
- **calculateTotalPrice:** Calls the internal `recalcTotalPrice` action on the associated Travel whenever `FlightPrice` or `CurrencyCode` changes.

### Step 4: Save and Activate

1. Press **Ctrl + S**.
2. Press **Ctrl + F3**.
3. Check the Problems view.
4. Make sure the class activates without errors.

## 5. Preview the Travel Management Application

Determinations do not need to be added to the behavior definition projection or UI metadata. The RAP framework executes them automatically when their trigger conditions are fulfilled.

### Step 1: Open the Service Binding

1. Find `ZUI_RAP_TRAVEL_O4_3722` in Project Explorer.
2. Double-click it to open the service binding.
3. Make sure the service is activated and published.
4. Open the **Travel** entity set preview.

If the Fiori application is already open in your browser, press **F5** to reload it.

### Step 2: Create a New Travel Record

1. On the Travel list page, click **Create**.
2. Enter the required Travel details.
3. Check the Travel Status field.

The status should automatically be set to `Open`.

### Step 3: Save the Travel Record

1. Enter the required details.
2. Save the new Travel record.
3. Check whether a Travel ID is generated.
4. Check the Total Price field.

The Travel ID and Total Price should be calculated automatically when their respective determination triggers are fulfilled.

### Step 4: Test the Booking Determinations

1. Open the Travel record you created.
2. Navigate to its Booking section.
3. Add a new Booking.
4. Enter the required booking details, including Flight Price and Currency Code.
5. Save the Booking.
6. Check whether a Booking ID is generated.
7. Check whether the Travel Total Price is recalculated.

### Step 5: Verify the Results

Confirm that:

- A new Travel receives the default status `Open`.
- A Travel ID is generated when the Travel is saved.
- A new Booking receives a Booking ID.
- The Travel Total Price is recalculated when the relevant price or currency fields change.

## 6. Result

In this exercise, determinations were added to both the Travel and Booking entities.

The Travel determinations set the initial status, generate a semantic Travel ID, and calculate the total price.

The Booking determinations generate Booking IDs and trigger recalculation of the associated Travel's total price.

These operations are handled automatically by the RAP framework when their defined trigger conditions are fulfilled.

## 7. Next Exercise

Continue with **Exercise 9 – Validations**, where validation logic will be added to check business data before it is saved.
