Chapter 10 

   - Fix StateStore issue
   - Add Remainer of device validation flow, ---> SMS confirmation
   - Add remainder of location tracking flow (no Lat/Lon provided path) 
   		Lookup via IP address (IP Quality test)
   - Document all flows
   		Fraud detection
   		Device Auth
   			SMS
   - Add logic to FeatureExtractionService to get location data from Ignite Cache

   - Two ML models, 
   		Delivery time estimation. (feature vector definition)
   		Fraud Dection (feature vector definition)