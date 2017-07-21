## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
The app is an alarm clock that aims towards making the lives of people easier by ringing according to the real time traffic data so that you’re never late due to traffic and catch those last few moments of sleep.

#### Audience
This app is targeting all those who commute to their place of work or education using a car and are likely to get stuck in traffic due to peak hour timings of their commute.

#### Experience
As a user, I want to be able to wake up according to whether or not I’ll get stuck in traffic that day. I would want my alarm to be aware of whether there is currently any traffic on my route to work so I’m never late.

[Back to top ^](#)

---

### Technical
Getting travel estimated time from pre-configured destination and dynamic core location starting location.
Configure make-up / eating / getting ready time
Wake up time = desired arrival time - traffic time - prep time

#### Screens
* A splash screen that says welcome
* The initial screen is the list of the set alarms.
* The list can go to the new alarm screen and the edit alarm screen.
* Once they set up a new alarm, a screen that displays their current location and destination along with the alarm set for the time and date. A settings icon that lets them edit and change the information (extra: time left for the alarm to ring to be displayed as well along with a button that lets them know the route on the map).

#### External services
* HERE maps API https://developer.here.com/rest-apis/documentation/traffic/topics/user-guide.html
*  WAZE API
https://www.waze.com/about/dev
*  Google Maps API
https://developers.google.com/places/ios-api/


#### Views, View Controllers, and other Classes
* Views
  * The list of set alarms with edit and add alarm button.
  * On swiping the set alarm to the right, a view that lets them edit the location and time for      that alarm
  * The new alarm that has the option to set a destination with autocomplete from google maps and a map that shows that location.
  * (Optional) The list of alarms, whichever one is on, has a countdown as to how much time till the alarm rings.



  
* View Controllers
  * ListAlarmsViewController
  * ShowAlarmViewController
  * SetLocationViewController
  
* Other Classes
  * Location API: Takes care of the API calls.

#### Data models
* Alarm
* Locations


[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Workflow:
Focus first on building a simple alarm app.

#### Week 1
_planning your app_ 


- [ ] task


- [x] Paper prototype 
- [x] Fetch the data from Google Maps API with hardcoded location and destination.
- [x] Fetch the data from Google Maps API with user input location and destination.
- [x] Fix the dispatch and callback functions.
- [x] Integrate the google maps API autocomplete.
- [x] Get the current location.
- [x] Button to set if the user wants current location as the location or input the location.
- [ ] Finalise the UI design for the SetLocationViewController.


#### Week 2

- [x] Figure out the alarm design and function. 
- [x] Work out the alarm algorithm for ringing.
- [x] Bonus: Make a simple alarm.
- [ ] Core Data to store alarms.

#### Week 3
- [ ] Getting the alarm to ring according to the algorithm.
- [ ] Storing the alarms in a table view.
- [ ] Bonus: alarm countdown.
- [ ] Add the show/alarm view controller (swipe right on the alarm in the list).
- [ ] Connect the edit alarm and the alarm lists.
- [ ] Add the add alarm and delete(edit) alarm functions 
- [ ] Work out the API fetching data in the background when the app is suspended or terminated.

#### Week 4
- [ ] Develop the UI.
- [ ] Check for bugs.
- [ ] Debugging

#### Week 5
_starting the polish_
- [ ] Cleaning the code.
- [ ] More debugging.


#### Week 6
_submitting to the App Store_
- [ ] [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)