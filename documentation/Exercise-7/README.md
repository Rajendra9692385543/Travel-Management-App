# Exercise 7 – Actions

## 1. Objective

In this exercise, we will add two actions to the Travel Management application:

- **Accept Travel** – Changes the travel status to accepted.
- **Reject Travel** – Changes the travel status to rejected.

These actions will appear as buttons in the Fiori application.

We will also implement feature control, which automatically enables or disables these buttons depending on the current travel status.

An additional internal action, `recalcTotalPrice`, will be created to calculate the total travel price.

## 2. Add Actions to the Base Behavior Definition

### Step 1: Open the Behavior Definition

1. Open your project in Eclipse ADT.
2. In **Project Explorer**, expand your package `ZRAP_TRAVEL_3722`.
3. Find the behavior definition `ZI_RAP_Travel_3722`.
4. Double-click it to open the source code.

If you cannot find it, press **Ctrl + Shift + A**, type `ZI_RAP_Travel_3722`, and open the object.

### Step 2: Add the Action Declarations

1. Find the Travel entity in the behavior definition.
2. Locate the existing `field` declarations.
3. Go to the line immediately after the last `field` statement.
4. Paste these three lines:

```abap
action ( features : instance ) acceptTravel result [1] $self;
action ( features : instance ) rejectTravel result [1] $self;
internal action recalcTotalPrice;
```

These lines declare the three actions in the Travel business object.

### Step 3: Save and Activate

1. Press **Ctrl + S** to save.
2. Press **Ctrl + F3** to activate.
3. You may see Quick Fix markers because the action methods have not yet been implemented. This is expected at this stage.

## 3. Generate and Implement the Action Methods

### Step 1: Generate the Missing Methods

1. Keep the behavior definition open.

2. Click one of the Quick Fix markers beside the newly added actions.

3. Press **Ctrl + 1** to open the Quick Fix menu.

4. Select:

   **Add all 3 missing methods of entity zi_rap_travel_3722 in local handler class zbp_i_rap_travel_3722->lhc_travel**

5. Eclipse will automatically generate the method declarations in the behavior implementation class.

### Step 2: Open the Implementation Class

1. In Project Explorer, locate `ZBP_I_RAP_TRAVEL_3722`.
2. Double-click it.
3. Open the **Local Types** tab.
4. Find the local handler class named `lhc_travel`.

### Step 3: Replace the Existing Code

1. Open the workshop source file:

   `EX7_1_CLAS_ZBP_I_RAP_TRAVEL.txt`

2. Copy the complete source code from that file.

3. Return to the **Local Types** tab in Eclipse.

4. Replace the entire existing code with the copied code.

5. Find every occurrence of `####`.

6. Replace `####` with your group ID:

   `3722`

The implementation contains four methods:

- `acceptTravel` – Changes the travel status to accepted.
- `rejectTravel` – Changes the travel status to rejected.
- `get_features` – Controls which actions are enabled or disabled.
- `recalcTotalPrice` – Calculates the total travel price using the booking prices and booking fee.

### Step 4: Save and Activate the Class

1. Press **Ctrl + S**.
2. Press **Ctrl + F3**.
3. Check the Problems view.
4. Make sure there are no activation errors.

## 4. Expose Actions in the Behavior Definition Projection

The actions must be exposed in the projection so that the Fiori application can use them.

### Step 1: Open the Projection

1. Go to Project Explorer.
2. Find `ZC_RAP_Travel_3722`.
3. Double-click it to open the behavior definition projection.

### Step 2: Add the Two Actions

1. Find this existing statement inside the Travel entity:

```abap
use association _Booking;
```

2. Immediately below it, paste:

```abap
use action acceptTravel;
use action rejectTravel;
```

Do not add `recalcTotalPrice` here because it is an internal action.

### Step 3: Save and Activate

1. Press **Ctrl + S**.
2. Press **Ctrl + F3**.
3. Check that the projection activates successfully.

## 5. Display Action Buttons in the Fiori Application

Now we need to tell Fiori where to display the Accept Travel and Reject Travel buttons.

### Step 1: Open the Metadata Extension

1. In Project Explorer, find `ZC_RAP_TRAVEL_3722`.
2. Open the metadata extension (DDLX), not the behavior definition projection.
3. Find the annotations for the `TravelStatus` field.

### Step 2: Add Actions to the Travel List Page

1. Find the `@UI.lineItem` annotation.
2. Look for the commented-out action entries for Accept Travel and Reject Travel.
3. Remove the comment markers so that both actions become active.

Use these definitions:

```abap
{ type: #FOR_ACTION,
  dataAction: 'acceptTravel',
  label: 'Accept Travel' },

{ type: #FOR_ACTION,
  dataAction: 'rejectTravel',
  label: 'Reject Travel' }
```

### Step 3: Add Actions to the Travel Object Page

1. Find the `@UI.identification` annotation for `TravelStatus`.
2. Locate the commented-out action entries.
3. Uncomment both Accept Travel and Reject Travel entries.
4. Make sure both actions are included in the annotation.

For the FAST TRACK version, replace the existing `@UI.lineItem` and `@UI.identification` blocks with the complete code from the workshop instructions.

### Step 4: Save and Activate

1. Press **Ctrl + S**.
2. Press **Ctrl + F3**.
3. Check for activation errors.

## 6. Preview the Fiori Application

### Step 1: Open the Service Binding

1. Find `ZUI_RAP_TRAVEL_O4_3722` in Project Explorer.
2. Double-click to open the service binding.
3. Make sure it is activated and published.
4. Open the **Travel** entity set preview.

If the Fiori application is already open in your browser, press **F5** to refresh it.

### Step 2: Check the Travel List Page

1. Wait for the Travel records to load.
2. Look for the **Accept Travel** and **Reject Travel** buttons.
3. Confirm that both actions are displayed.

### Step 3: Check the Travel Object Page

1. Click any Travel record.
2. Open its details page.
3. Check whether the two action buttons are displayed there as well.

### Step 4: Test the Actions

1. Select a Travel record.
2. Click **Accept Travel**.
3. Check whether its Travel Status changes.
4. Try the **Reject Travel** action on another suitable record.
5. Observe how the buttons become enabled or disabled depending on the current Travel Status.

The availability of the buttons is controlled by the `get_features` method.

**Note:** In the SAP trial environment, changes may take some time to appear. If the updated buttons are not visible, refresh the browser using F5. If necessary, perform a hard reload.

## 7. Result

In this exercise, the Accept Travel and Reject Travel actions were added to the Travel business object.

The action methods were implemented using EML, and instance-specific feature control was added to manage button availability based on Travel Status.

Both actions were exposed through the behavior definition projection and displayed in the Fiori application using UI annotations.

The internal `recalcTotalPrice` action was also implemented for use in the next exercise.

##
