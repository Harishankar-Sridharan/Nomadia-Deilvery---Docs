# Geofence Distance Check and Hourly Congestion

Two settings make your field data more reliable. The **geofence distance check** compares the position of the driver when they validate a delivery with the delivery address, and sends an alert when the two are too far apart. For example, a stop validated two streets away from the address, or with a bad GPS position, is reported to the planner. **Hourly congestion** times each route for the hour when it runs: with variable speeds, a road at 8 AM is not driven at the same speed as the same road at midnight.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the **Configuration** tab.
* For the geofence distance check, the drivers must use the **Nomadia Delivery** mobile app, with geolocation tracking turned on.
* For hourly congestion, you need the **Premium** edition of **Nomadia Delivery**.

## Feature overview

* **Check the proximity of the deliverer to the delivery point**: A setting of the mobile app. When it is on, the app records the GPS position of the driver when they validate a delivery, and compares it with the geocoded point of the delivery address.
* **Tracking**: The geolocation setting of the mobile app. It must stay on for the proximity check to work.
* **Validation too far from the address**: An alert that is triggered when the distance between the validation position and the delivery address is greater than the threshold. The threshold is in kilometers.
* **Target profiles**: The user profiles that receive the alert.
* **Agency escalation**: Also sends the alert to the agency.
* **Variable speeds according to the time**: A setting of the means of transportation. When it is on, the day is split into time frames, and each time frame uses a speed profile.
* **Speed profiles**: **Off-peak hours**, **Standard hours**, **Rush hours**, **Rush hours in city** and **Traffic jams**. Each profile has its own speeds.
* **Speed pattern**: The time frames of a day with their speed profiles. **Default profile** is the pattern given by Nomadia. Duplicate it to create your own pattern.
* **Variable speed based on time**: A setting of the simulation optimization settings that turns variable speeds on or off for one optimization only.

## Turn on the geofence distance check

1. Go to the **Configuration** tab. Under **Fulfillment and client experience**, click **Configure the mobile app**.
2. In the **Geolocalization** block, check that **Tracking** is **Enabled**.

![The Tracking setting of the Geolocalization block](.gitbook/assets/GeofenceCongestion_001.jpg)

3. In the **Fulfillment** block, turn on **Check the proximity of the deliverer to the delivery point**.

![The Check the proximity of the deliverer to the delivery point setting](.gitbook/assets/GeofenceCongestion_002.jpg)

### Result

When a driver validates a delivery, the mobile app records the position of the driver and compares it with the delivery address.

## Set the alert threshold

1. Go to the **Configuration** tab. Under **Route**, click **Alert threshold management**.
2. If the **Validation too far from the address** alert is not in the list, click **Add alert**. Type **too far** in the search box, select **Validation too far from the address**, and then click **Save**.

![The Create Alert window with the Validation too far from the address alert](.gitbook/assets/GeofenceCongestion_003.jpg)

3. In the **Validation too far from the address** alert, enter the **Threshold** in kilometers, for example **0.5** for city deliveries.
4. In **Condition**, select **>**.
5. In **Target profiles**, select the user profiles that receive the alert.
6. Turn on **Agency escalation** if the agency must also receive the alert.

![The Validation too far from the address alert](.gitbook/assets/GeofenceCongestion_004.jpg)

### Result

When a driver validates a delivery farther from the address than the threshold, the selected profiles receive the **Validation too far from the address** alert. For more information about alerts, see [Alert Management](alertmanagement.md).

## Turn on hourly congestion

1. Go to the **Configuration** tab. Under **Vehicles & optimization**, click **Means of transportation**.
2. In **Means of transportation**, select the vehicle type, for example **Car**.
3. Turn on **Variable speeds according to the time**. The **Speed profiles based on time** list appears.
4. In the **Active speed pattern** column, select the pattern that the routes use, for example **Default profile**.
5. Click **Save**.

![Variable speeds according to the time turned on for a means of transportation](.gitbook/assets/GeofenceCongestion_005.jpg)

### Result

Each route of this vehicle type is timed from its own start time, with the speeds of the time frames that it drives through.

## View or change a speed pattern

1. In the **Speed profiles based on time** list, click the eye icon of a pattern to see its time frames.
2. Click a time frame to see its **Profile**, its start time in **From** and its end time in **To**.

![The time frames of the Default profile speed pattern](.gitbook/assets/GeofenceCongestion_006.jpg)

3. To change the hours, go back to the list and click the **Duplicate** icon of the pattern.
4. Enter a **Profile name**.
5. Click a time frame, and then select its speed profile in the **Profile** list. To shift the hours, click between two time frames.

![The Profile list of a duplicated speed pattern](.gitbook/assets/GeofenceCongestion_007.jpg)

6. Click **Save profile**.

### Result

The new pattern is added to the list. Select it in the **Active speed pattern** column to use it, and then click **Save**.

## Change the setting for one optimization

1. In a simulation, open the **Optimization settings** window. For more information, see [Configure the optimization settings](simulation/simulation-optimization-settings.md).
2. Click the **Vehicle** tab.
3. In the **Speed** section, set **Variable speed based on time** for this optimization.

![The Speed section of the Vehicle tab of the Optimization settings window](.gitbook/assets/GeofenceCongestion_008.jpg)

4. Click **Save**, or click **Optimize all** to start the optimization.

### Result

The optimization uses or ignores the variable speeds, without changing the setting of the means of transportation.

## Tips

{% hint style="info" %}
**Choose a tight threshold**: A threshold of 100 km is very loose and almost never triggers the alert. Around 0.5 km suits city deliveries.
{% endhint %}

{% hint style="warning" %}
**Keep tracking on**: The proximity check needs the GPS position of the driver. If **Tracking** is off in the **Geolocalization** block, the app can't compare the positions.
{% endhint %}

{% hint style="info" %}
**Historical speeds, not live traffic**: The speed profiles are typical speeds for each time of the day. The planned travel times can differ from live traffic shown by map apps.
{% endhint %}

## Related topics

* [Alert Management](alertmanagement.md)
* [Configure the optimization settings](simulation/simulation-optimization-settings.md)
* [Manage Vehicle Fleets](manage-vehicle-fleets/README.md)
* [Reloads and Forward Depot](manage-vehicle-fleets/reloads-and-forward-depot.md)
