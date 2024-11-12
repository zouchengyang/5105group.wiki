## Business Travel Emissions 
In the calculation of carbon emission from business travel, we mainly calculate the international flight they are going to take because this is the main part of greenhouse gas emission. At first, we search the internet for the carbon emission factors for flight. Then as what I did before, we choose to use the Google Map encoding API to transfer the name of the airports into their longitude and latitude, so later we can use the Haversine Formula to calculate the distance between different airports.

The default start airport is Singapore Changi Airport. You can enter the target airports and the number of people to each airport to calculate the total greenhouse gas emission for many people’s trips to different destinations at the same time.

In the code, we use Beijing Capital International Airport and Shanghai Pudong International Airport with multiple people as examples to show the calculation of emission.

**Detailed implementation can be found in the `subQ3-3.py`、`business_travel.py` file on GitHub.**