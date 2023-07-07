# Routing Engine Decision Log

## Methods of displaying routing data:

- _OpenSourceRoutingMachine Server_
- _Mapbox Directions API_
- _Google Directions API_

### Chosen Method: None
Unfortunately, given our project timelines, we were not able to implement in-app location routing. Our ideal strategy going forward would be to create an internal OpenStreetRoutingMachine server with appropriate resource capacity to be able to store the master-routing file, as well as return HTTP requests containing the individualized route data from "user" to "location". That solution is ideal because it doesn't require an external subscription/ Unfortunately, initializing our own OSRM server and integrating it is likely outside of our timeline. It is readily possible, though.

As to why we didn't choose the other methods:
both Google Directions and Mapbox Directions require an API key, and signing up for their services. They both offer limited free tiers, but without provisioning a specific budget in advance, it seems wiser to use an internal solution and available resources. Also, having an internal server to provide the data would assist in retaining that specific analytic data, rather than just exporting the request to mapbox/google.

#### Note: The routing data must be served from outside of the device, as the size of the file (.stxxl) is typically at least 5gb.


