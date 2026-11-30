# Unified Multi-Day Route View

**The unified multi-day route view** shows each overnight route as one continuous row in the Gantt view. Until now, a route that spans several days appeared as a separate row for each day, scattered between the other routes, and planners had to put the route back together by hand. With the **Merge multi-day routes** toggle, you see the full duration of each overnight route and its rest periods at a glance, which reduces planning errors.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the **Simulation** page or the **Missions** page.
* Have routes that span more than one day, for example routes planned with overnight stays. For more information, see [Simulation](../simulation/simulation.md).

## Feature overview

* **Merge multi-day routes**: The toggle in the Gantt toolbar of the **Simulation** page and of the **Missions** page. It is off by default, and your choice is saved between sessions.
* **One continuous row**: When the toggle is on, each overnight route becomes one row that spans the calendar day columns side by side. Every visit, start marker and end marker stays at its correct position.
* **Overnight bridge**: The rest period between two days is shown as a hatched bar with a bed icon, drawn to true time scale. Hover over it to see the exact end time of one day and start time of the next day.
* **Date range and day count**: Multi-day rows show their full date range and a badge with the number of days, so that they stand out from same-day routes.
* **Day details**: Click the chevron of a multi-day route to expand one sub-row per day, with the day number, the weekday, the date, the working hours and the number of visits. Same-day routes have no chevron.
* **Simulation and Missions pages**: The same toggle and the same unified view are available in both Gantt views, so you can check overnight continuity without going back to the simulation.

## Show multi-day routes as one row

1. Go to the **Simulation** page, or to the **Missions** page.
2. In the routes panel, click the **Gantt** view.

![The Gantt view of the routes panel](../.gitbook/assets/UnifiedMultiDayRoute_001.jpg)

3. In the Gantt toolbar, turn on **Merge multi-day routes**.

### Result

Each overnight route is shown as one continuous row across the day columns, with its date range, a day count badge, and a hatched overnight bridge for each rest period. Same-day routes don't change. The toggle stays on the next time you open the Gantt view.

## View the details of each day

1. Hover over an overnight bridge to see when the previous day ends and when the next day starts.
2. Click the chevron of a multi-day route.

### Result

One sub-row opens for each day of the route, with the day number, the weekday, the date, the working hours and the number of visits. Click the chevron again to close the sub-rows.

## Tips

{% hint style="info" %}
**Check the rest periods**: Because the overnight bridge is drawn to true time scale, a short bridge shows at a glance that a rest period may be too short.
{% endhint %}

{% hint style="info" %}
**Turn it off to compare days**: Turn off **Merge multi-day routes** to go back to one row per day, for example to compare all the routes of a single day.
{% endhint %}

{% hint style="warning" %}
**Availability**: If you don't see the **Merge multi-day routes** toggle in the Gantt toolbar, the feature isn't available on your environment yet.
{% endhint %}

## Related topics

* [Gantt View](../ganttview.md)
* [Routes](README.md)
* [Simulation](../simulation/simulation.md)
* [View route details](../simulation/simulation-details.md)
