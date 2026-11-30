# Shuttle Mission Management

**Shuttle missions** are missions that travel on a route only to be transferred from one agency to another, for example from a transporter hub to a subcontractor agency. They aren't delivered on that route. Until now, shuttle missions were invisible to the back office while in transit, and they were missing from the route documents. With **shuttle mission management**, you can follow a shuttle mission from the load scan to the automatic agency transfer and the printed documents.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the **Missions** page and to the route editor.
* Have a route that carries missions to transfer to another agency, for example a subcontractor agency. For more information, see [Subcontractor Management](../10-8-subcontractor-management/README.md).
* Make sure that drivers use the **Load scan** and **Unload scan** of the mobile app.

## Feature overview

* **Shuttle flag in the load scan**: During the load scan in the mobile app, the driver can turn on **Shuttle mission** for a mission. The mission is then marked **Transfer only - not delivered on this route**.
* **Shuttle link in the route editor**: Dispatchers can add or remove a shuttle link directly from the route editor in the back office.
* **Route summary**: The route summary counts delivery missions and shuttle missions separately, for example **18 delivery missions + 3 shuttle missions**. The **Type** column shows **Delivery** or **Shuttle** for each mission.
* **History**: Every shuttle flag, conversion or removal is logged in the mission history and in the route history, with the route, the user, the origin (**Mobile** or **Back office**) and the timestamp.
* **One unload scan**: At the end of the day, at the subcontractor agency, the driver unloads shuttle missions and undelivered missions in a single scan session. The **unload agency** is recorded for each mission.
* **Automatic agency transfer**: Once the unload scan is done, the owning agency of each unloaded mission switches automatically from the transporter agency to the subcontractor agency.
* **Route documents**: Route sheets, loading sheets and eCMR documents include a dedicated **Shuttle missions** table, with the mission ID, the barcode, the recipient, the address, the parcels, the weight, and the origin and destination agencies.

## Flag a mission as a shuttle in the mobile app

1. In the mobile app, open the route and start the **Load scan**.
2. Scan the mission.
3. Turn on **Shuttle mission** for that mission.

### Result

The mission is marked **Shuttle**. It travels on the route but isn't delivered on it, and the change is logged with the origin **Mobile**.

## Add or remove a shuttle link in the route editor

1. Go to the **Missions** page.
2. In the routes panel, open the route in the route editor.

![The routes panel of the Missions page](../.gitbook/assets/ShuttleMissions_001.jpg)

3. In the list of missions of the route, click the **More** icon (**...**) of the mission, and then add or remove the shuttle link.
4. Click **Save**.

### Result

The **Type** of the mission changes to **Shuttle** or back to **Delivery**, and the route summary shows the new number of delivery missions and shuttle missions. The change is logged with the origin **Back office**.

## View the shuttle history

1. Open the mission history to see the shuttle events of a mission, for example **Shuttle link added** or **Loaded**.
2. Open the route history to see every shuttle event of the route, for example **Flagged as shuttle**, **Converted to shuttle** or **Shuttle removed**.

### Result

Each event shows the mission, the user, the origin (**Mobile** or **Back office**) and the date and time.

## Unload shuttle missions at the subcontractor agency

1. At the end of the day, at the subcontractor agency, the driver opens the **Unload scan** in the mobile app. The **Unload agency** is shown at the top of the screen.
2. The driver scans the missions listed under **Shuttle missions** and **Undelivered missions**.
3. The driver taps **Finish unload**.

### Result

All the scanned missions are unloaded in one session, and the unload agency is recorded for each one. The owning agency of each mission switches automatically from the transporter agency to the subcontractor agency, so that everyone sees where the mission really is.

## Print the shuttle missions on route documents

1. Go to the **Configuration** tab. Under **Documents**, click **Document templates**.
2. Check the templates used as **Route sheet template** and **Consignment note template** (eCMR).

![The route sheet and consignment note templates](../.gitbook/assets/ShuttleMissions_002.jpg)

3. Print the route sheet, the loading sheet or the eCMR of the route from the route editor.

### Result

The document includes a **Shuttle missions** table after the delivery missions, with the mission ID, the barcode, the recipient, the address, the parcels, the weight, and the origin and destination agencies.

## Tips

{% hint style="info" %}
**Check the route summary**: The separate counts of delivery missions and shuttle missions show at a glance how many missions the driver must deliver and how many only travel on the route.
{% endhint %}

{% hint style="info" %}
**Unload in one go**: Shuttle missions and undelivered missions are unloaded in the same scan session, so the driver doesn't need two separate steps at the subcontractor agency.
{% endhint %}

{% hint style="warning" %}
**Availability**: If you don't see the **Shuttle mission** option in the load scan or the shuttle link in the route editor, the feature isn't available on your environment yet.
{% endhint %}

## Related topics

* [Route Editor](../routeeditor.md)
* [Routes](README.md)
* [Subcontractor Management](../10-8-subcontractor-management/README.md)
* [Manage Document Templates](../manage-document-templates/README.md)
* [Route Custom Fields](route-custom-fields.md)
