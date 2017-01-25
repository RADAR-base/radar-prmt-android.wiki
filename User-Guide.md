# Connecting devices
An overview of how to connect devices can be found here:
* [Empatica E4](https://github.com/RADAR-CNS/RADAR-AndroidApplication/wiki/Connecting-wearable-devices#empatica-e4)
* [Pebble](https://github.com/RADAR-CNS/RADAR-AndroidApplication/wiki/Connecting-wearable-devices#pebble)

# Using the application
An overview of the application user interface can be found here:
* [Interaction fields](https://github.com/RADAR-CNS/RADAR-AndroidApplication/wiki/User-Interface-Explained#interaction-fields)
* [Data fields](https://github.com/RADAR-CNS/RADAR-AndroidApplication/wiki/User-Interface-Explained#data-fields)

# Uploading records to the Kafka server
While connected, the application sends every ten seconds all new records to the Kafka server. When the server disconnects, or the uploading of records fails, the data is cached in the application. If the server reconnects, the application will try to send all the (unsend) cached data.

TODO: how much data can be cached and for how long (by default)?

# Configuration
See the [Readme of this repository](https://github.com/RADAR-CNS/RADAR-AndroidApplication).
