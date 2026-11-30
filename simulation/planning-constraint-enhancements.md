# Planning Constraint Enhancements

**Planning constraint enhancements** give you finer control over how the optimization plans routes, so that the results match how your drivers and night tours really work. Resources and teams can start at their first visit, each mission can be planned to end before the closing time of the customer, the optimization profile can override that setting for a whole run, and opening hours and booked slots that cross midnight are kept as one window.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the **Configuration** tab, the **Missions** page and the **Simulation** page.
* Have resources (vehicles) and teams set up. For more information, see [Manage Vehicle Fleets](../manage-vehicle-fleets/README.md).
* Know how to launch an optimization. For more information, see [Optimize deliveries](simulation-deliveries-optimize.md).

## Feature overview

* **Start at first visit**: An option of the resource, also available at team level. When it's on, the route starts at the first visit instead of the start address, so drivers who travel from home straight to their first customer are planned without an unnecessary leg from the depot. The planned distance and the first visit time are calculated from the first visit.
* **End visit before closing time**: A setting of each mission, set to **Yes** by default. The planned visit, including its service time, then finishes before the customer or the pick-up point closes, not after. Set it to **No** to let the visit run past the closing time.
* **Optimization profile override**: When you launch an optimization, the **End visit before closing time** option of the optimization profile can override the mission setting for the whole run:
  * **Yes** forces every mission in the run to end before the closing time.
  * **No** lets every mission run past the closing time.
  * **Empty - use mission setting** respects the setting of each mission.
* **Opening hours across midnight**: Opening hours that touch midnight, for example Monday 18:00 to 23:59 and Tuesday 00:00 to 06:00, are sent to the planning engine as one merged window, Monday 18:00 to 30:00. The mission can then be served on a night tour that spans two days.
* **Booked slots across midnight**: Booked delivery slots that cross midnight, for example Monday 22:00 to Tuesday 02:00, are sent as a single window from 22:00 to 26:00, so night slots are honored.

## Start routes at the first visit

1. Go to the **Configuration** tab. Under **Vehicles & optimization**, click **Manage the vehicles**.
2. Click the **Edit** icon of the fleet or the resource.

![The start and arrival settings of a fleet](../.gitbook/assets/PlanningConstraints_001.jpg)

3. Turn on **Start at first visit**. You can also turn it on for a team.
4. Click **Save**.

### Result

The next optimization starts the route at the first visit. The leg from the start address to the first visit is no longer planned, and the planned distance and the first visit time change to match.

## Set the closing time rule of a mission

1. Go to the **Missions** page and click the **Edit** icon of the mission.
2. Click **Opening hours** to check the opening hours of the customer or the pick-up point.

![The opening hours of a mission](../.gitbook/assets/PlanningConstraints_003.jpg)

3. Set **End visit before closing time** to **Yes** or **No**.
4. Click **Save**.

### Result

With **Yes**, the visit and its service time are planned to finish before the closing time, for example a 30-minute visit ends at 11:50 for a closing time of 12:00. With **No**, the visit can end after the closing time, for example at 12:15.

## Override the closing time rule for an optimization

1. Go to the **Simulation** page and click **Optimize**.
2. In **Launch optimization**, check the **Optimization profile**. The other optimization options of your account are in **Configuration** > **Vehicles & optimization** > **Calculation options**.

![The Calculation options page](../.gitbook/assets/PlanningConstraints_002.jpg)

3. Under **End visit before closing time**, click **Yes**, **No** or **Empty - use mission setting**.
4. Click **Launch**.

### Result

The **Missions in this run** list shows, for each mission, its own setting and the setting applied in the run: **profile override** when you chose **Yes** or **No**, or **from mission** when you left the option empty.

## Plan night opening hours and night slots

1. Enter the opening hours of the mission as usual, for example **Monday 18:00 - 23:59** and **Tuesday 00:00 - 06:00**, or book a delivery slot that crosses midnight, for example **Monday 22:00 - Tuesday 02:00**.
2. Launch the optimization.

### Result

The opening hours are sent to the planning engine as one window, **Monday 18:00 - 30:00**, and the booked slot as one window, **22:00 - 26:00**. The mission can be planned on a night tour that spans the two days, inside its opening hours or its booked slot.

## Tips

{% hint style="info" %}
**Drivers who start from home**: Turn on **Start at first visit** at team level when all the drivers of a team travel from home to their first customer, instead of turning it on for each resource.
{% endhint %}

{% hint style="info" %}
**Keep the mission setting by default**: Leave the optimization profile option empty for daily runs, so that each mission's own **End visit before closing time** setting is respected. Use **Yes** or **No** only for a specific run.
{% endhint %}

{% hint style="warning" %}
**Availability**: If you don't see **Start at first visit** or **End visit before closing time**, the feature isn't available on your environment yet.
{% endhint %}

## Related topics

* [Configure the optimization settings](simulation-optimization-settings.md)
* [Optimize deliveries](simulation-deliveries-optimize.md)
* [Manage Vehicle Fleets](../manage-vehicle-fleets/README.md)
* [Driver Lunch Location](../manage-vehicle-fleets/driver-lunch-location.md)
* [Booking slots](../11-9-appointment-booking-portal/booking-slots/README.md)
