# Reloads and Forward Depot

A **forward depot** is a depot close to the delivery area, where goods wait for the driver so that the route starts next to the first stop. For example, a driver who delivers in Marseille no longer needs to drive from the main depot to load: the goods are brought to a Marseille forward depot, and the route starts there. You create the forward depot, choose which vehicles can use it, and set it as the starting point of the team or the vehicle, so that the optimization plans the route from the forward depot.

## Before you begin

* Sign in to **Nomadia Delivery** with a user profile that has access to the **Configuration** tab.
* Have the teams and vehicles that deliver the area set up. For more information, see [Manage Vehicle Fleets](README.md).
* Know the address of the forward depot and its opening times.

## Feature overview

* **Forward depot**: A depot that you add in **Configuration** > **Vehicles & optimization** > **Manage depots**, with its address, its agencies and its opening times.
* **Assign resources**: The vehicles that can use the depot. Leave it empty to let every vehicle use it, or select the vehicles of the area, for example **Truck 1**.
* **Availability**: Set to **Yes** to make the depot available to the vehicles that are assigned to it. With **No**, the optimization doesn't use the depot.
* **Loading durations**: **Fixed loading duration**, **Fixed unloading duration** and **Loading/Unloading duration per unit** add the time spent at the depot to the planned route.
* **Opening days and times**: In the **Planning** tab of the depot, the days and hours when the depot is open, so that the vehicle loads only when the depot is open.
* **Dedicated start address**: A team option that gives the team its own start address instead of the address of the agency.
* **Departure location**: The address where the vehicle starts its route. Set it to the address of the forward depot.
* **First stop at depot** and **Last stop at depot**: Vehicle settings that make the vehicle load at the depot before its first visit, and go back to the depot after its last visit.
* **Reload/unload**: A vehicle setting that allows or forbids the vehicle to reload at the depot during a route.

## Create the forward depot

1. Go to the **Configuration** tab. Under **Vehicles & optimization**, click **Manage depots**.
2. Click **Actions**, and then click **Add**.

![The Actions menu of the Manage depots page](../.gitbook/assets/ForwardDepot_001.jpg)

3. In the **General** tab, enter the **Name** of the depot, for example **Marseille forward depot**.
4. In **Address**, select the country, type the address of the depot, and then select it in the list.
5. In **Agencies**, select the agency of the depot.
6. In **Assign resources**, select the vehicles that load at this depot.
7. Set **Availability** to **Yes**.

![The General tab of a new depot](../.gitbook/assets/ForwardDepot_002.jpg)

8. Scroll down and enter the time needed to load the vehicle in **Fixed loading duration**, for example **00:20:00**. You can also enter a **Fixed unloading duration** and a **Loading/Unloading duration per unit**.

![The loading durations of the depot](../.gitbook/assets/ForwardDepot_003.jpg)

9. Click the **Planning** tab, and enter the **Opening days** and the **Opening times** of the depot.

![The Planning tab of the depot](../.gitbook/assets/ForwardDepot_004.jpg)

10. Click **Add**.

### Result

The forward depot is added to the **Manage depots** list, and its location is shown on the map.

![The forward depot in the Manage depots list](../.gitbook/assets/ForwardDepot_005.jpg)

## Start a team at the forward depot

Use this when all the vehicles of a team start their routes from the forward depot.

1. Go to the **Configuration** tab. Under **Vehicles & optimization**, click **Manage the vehicles**.
2. Click **Actions**, and then click **Add** to create a team. To change an existing team, click its **Edit** icon instead.
3. Enter the **Name** of the team and select its **Agency**.
4. Turn on **Dedicated start address**.

![The Add a team window with Dedicated start address](../.gitbook/assets/ForwardDepot_006.jpg)

5. Click **Add**, or **Save** for an existing team.

### Result

The team has its own start address instead of the address of the agency. Set the start address on the vehicles of the team, as explained below.

## Start a vehicle at the forward depot

1. In **Manage the vehicles**, click the **Open** icon of the team to see its vehicles.
2. Click the **Edit** icon of the vehicle. To create a vehicle, click **Actions**, and then click **Add**.
3. In the **General** tab, click the **Edit** icon of **Departure location**.
4. Select the country, type the address of the forward depot, and then select it in the list.

![The Departure location of a vehicle set to the forward depot](../.gitbook/assets/ForwardDepot_007.jpg)

5. Click the **Loading Unloading** tab.
6. Set **First stop at depot** to **Yes**, so that the vehicle loads at the depot before its first visit.
7. Set **Last stop at depot** to **Yes** if the vehicle must go back to the depot after its last visit.
8. Leave **Reload/unload** at **No** if the vehicle must not reload at the depot during the route.

![The Loading Unloading tab of a vehicle](../.gitbook/assets/ForwardDepot_008.jpg)

9. Click **Add**, or **Save** for an existing vehicle.

### Result

The vehicle starts its route at the forward depot. The **Departure - Address** column of the team shows the address of the forward depot, and the next optimization plans the route from there, with the loading time at the depot before the first visit.

![The vehicle with its departure address at the forward depot](../.gitbook/assets/ForwardDepot_009.jpg)

## Tips

{% hint style="info" %}
**Same address**: Use exactly the same address for the depot and for the **Departure location** of the vehicles, so that the route starts at the depot.
{% endhint %}

{% hint style="info" %}
**Reloads in a simulation**: In a simulation, the **Limits** tab of the optimization settings has a **Maximum number of reloads/unloads** setting. For more information, see [Configure the optimization settings](../simulation/simulation-optimization-settings.md).
{% endhint %}

{% hint style="warning" %}
**Depot not used**: If the optimization doesn't use the forward depot, check that its **Availability** is **Yes**, that the vehicle is in **Assign resources**, and that the depot is open on the day of the route.
{% endhint %}

## Related topics

* [Manage Vehicle Fleets](README.md)
* [Manage Vehicles in a fleet](manage-vehicles-in-a-fleet.md)
* [Driver Lunch Location](driver-lunch-location.md)
* [Planning Constraint Enhancements](../simulation/planning-constraint-enhancements.md)
* [Configure the optimization settings](../simulation/simulation-optimization-settings.md)
