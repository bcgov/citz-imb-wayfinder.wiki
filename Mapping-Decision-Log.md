# Offline Mapping Decision Log

## Methods of displaying offline map data:

- _Leaflet_
- _MapLibre GL JS_
- _OpenLayers_

### Chosen Method: Leaflet

 We chose to use leaflet as our mapping component primarily due to being open-source, appropriate for our needs, and easy to integrate. The library has been used by other members of the CITZ development team before, and thus they were able to provide us with support when needed. In addition, Leaflet integrates well with react through a library called "react-leaflet", allowing us to work within a familiar environment. There is also significant community support.

 As to why we didn't choose the other methods:

- MapLibre GL JS is a fork of Mapbox GL JS, a formerly open-source library that now has significant usage restrictions. On occasion, the MapLibre GJ JS package utilizes styling or API keys from Mapbox. Wishing to implement an entirely open-source solution, we declined to use it.
- OpenLayers seemed like a reasonable alternative to leaflet, and we briefly explored its usage potential. While we found many similarities in usage between this and leaflet, we ultimately chose leaflet due to colleagues having experience working with it, and we hoped to leverage that experience to attain faster development.

## Methods of storing map data:

- _IndexedDB_
- _PouchDB_
- _Service-Worker Cache_
- _localStorage_

### Chosen Method: Service-Worker Cache

Leveraging the **Service-Worker Cache** best aligns with our projected timelines and ability. It allows us to save the map tile .png files directly to the browser/device, while retaining the same directory structure leaflet needs to readily display map tiles.

 As to why we didn't choose the other methods:

- IndexedDB allows persistent storage of data through an in-browser database. However, it requires that images be either stored as base64 strings, or blob files. Also, displaying the map tiles through IndexedDB required more effort to align with leaflet's display format.
- PouchDB operates much the same as IndexedDB, just with greater ease-of-use. It also has similar limitations.
- localStorage PWA allowances are around 5mb, which is simply not enough for any map tile serving, and we instead use it for state variables.