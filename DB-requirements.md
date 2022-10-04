# Requirements

* A user can create a trip that can be shared among other app members. A user can refuse to be part of a trip. 
* The app needs the users contact info. The user information that interests the application is mail,phone, name and profile picture,
* The user holds a log of hours paddled and average sea difficulty, every log entry must be endorsed by another user. 
* The members that take part in the trip are called company.
* A company shares an itinerary, inventory and costs of a trip.
* The company is composed of a leader and mates.
  * there must be at least 1 member
  * if the member is composed of only 1 member that member is also the leader
  * if the only leader abandons the company then he or she must name another person in his stead
* An itinerary is composed of at least one day of itinerary
  * can be public or private
    * public: all users can see info about the itinerary
    * private: only the members of the company 
  * on day of itinerary is composed of total miles
  * weather conditions -on hourly basis
  * state of the sea - hourly basis
  * stops
  * has starting point
  * points of track
  * has end point
  * date
  * total miles covered
  * total miles expected to be covered
* Inventory is composed of items which can be categorized eg. firs-aid, camping-kits, ecc..
  an item has name, a flag to inform if it has been checked for a particular trip.

* Weather conditions are composed of
  * wind direction
  * wind speed
  * wind gust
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
  * moon phase to provide information on the height of the tides range
  * hour of high and low tide
* stops are composed of
  * type of stop, eg (short break, overnight stop, lunch stop)
  * point of track
    * gps position
    * next point only finish point does not have a next point
    * previous point only start point does not have a previous point
    * notes
    * points of interest
    * category
    * images


