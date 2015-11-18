Since v2.6 of the official car2go Android and iOS App you can now deep-link from any third party App into the Apps with the details of a specific vehicle selected. Here the structure for deep-linking:

- Android: [http|https]://car2go.com/vehicle/$VIN?location=$LOCATION_ID
- iOS: car2go://vehicle/$VIN?location=$LOCATION_ID

where
- $LOCATION_ID - The numeric identifier of the LocationID (e.g. 3 for Hamburg)
- $VIN - The vehicle identification number of the car