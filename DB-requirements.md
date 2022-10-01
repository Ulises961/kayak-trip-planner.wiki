# Requirements

* A user can create a trip that can be shared among other app members. A member can refuse to be part of a trip
* The app needs the users contact info.
* The user holds a log of hours paddled and average sea difficulty, every log entry must be endorsed by another user. This can be achieved by calculating the 
* The members that take part in the trip are called company.
* A company shares an itinerary, inventory and costs.
* The company is composed of a leader and mates.
  * there must be at least 1 member
  * if the member is composed of only 1 member that member is also the leader
  * if the only leader abandons the company then he or she must name another person in his stead
* An itinerary is composed of at least one day of itinerary
  * on day of itinerary is composed of total miles
  * weather conditions -on hourly basis
  * state of the sea - hourly basis
  * stops
  * points of track
  * date
  * total miles covered
  * total miles expected to be covered
* Inventory is composed of items which can be categorized eg. firs-aid, camping-kits, ecc..

* Weather conditions are composed of
  * wind direction
  * wind speed
  * temperature
  * cloud state
  * rain 
* sea state is composed of 
  * swell
    * direction
    * height
    * period
  * waves 
    * direction
    * height
    * period
* stops are composed of
  * point of track
    * gps position
    * next point only finish point does not have a next point
    * previous point only start point does not have a previous point
  * points of interest
    * category
  * notes
  * images

