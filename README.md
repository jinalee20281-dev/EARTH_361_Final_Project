# EARTH_361_Final_Project

**Data**  
Stations:  
San Francisco - 9414290  
Boston - 8443970  
Pensacola - 8729840  

**Tides/Water Levels**  
On NOAA, this is called "Water Levels", and it describes the verified hourly height water level data for the specific station.  
Data: MSL (mean sea level)  
Units: metric (meters)  
Time zone: GMT  
Years: 2023 and 2025  
Interval: 1 hour  

I chose the settings above for the data due to a few reasons. With MSL, we can easily interpret numbers; for example +0.8 m means 0.8 m above average seas level, and vice versa. Furthermore, since we're using harmonic model, our constant term should be small by using MSL. I chose the units and time zone to be constant as meters and GMT to avoid local time shifts (such as daylight savings). Finally, I chose the years 2023 and 2025 to make the model using the 2025 data and compare it using the 2023 data. The 2024 data was excluded due to the San Francisco verified data from January to July being significantly affected by storm activity. 

The variables in the file include Date, Time, predicted (ft), Preliminary (Ft), and Verified (ft).

NOAA Harmonic Constituents -- https://tidesandcurrents.noaa.gov/stations.html?type=Harmonic+Constituents