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
The app is a traffic alarm that works with realtime traffic data to calculate the exact moment the user should start getting ready according to the traffic that day.

#### Audience
This app is targeting all those who commute to their destination using a car and are likely to get stuck in traffic due to peak hour timings of their commute or other reasons.

#### Experience
As a user, I want to be notified at the exact moment I have to start getting ready according to the traffic that day so I am never late.

[Back to top ^](#)

---

### Technical
Getting travel estimated time from pre-configured destination and dynamic core location starting location.
Configure make-up / eating / getting ready time
Wake up time = desired arrival time - traffic time - prep time

#### Screens
* List of alarms.
* Set initial alarm.
* Set other information.
* Set location.
* Location search view
* Traffic Data
* Edit alarm 
* Night View 

#### External services
* Google Distance Matrix API
  * https://developers.google.com/maps/documentation/distance-matrix/


#### Views, View Controllers, and other Classes
* Views
  * ListAlarmsTableViewCell 

* View Controllers
  * SetAlarmViewController
  * SetOtherInformationViewController
  * LocationSettingsViewController
  * TrafficDataViewController
  * NightModeViewController
  * SearchViewController
  * ListAlarmsTableViewController

  
* Other Classes
  * Helper Classes
    * TimeCalculationHelper
    * CoreDataHelper
    * DateFormatterHelper
    * InternetConnectionHelper
    * PortraitModeHelper
    * NotificationHelper
  * Services
    * LocationService

* Podfile
   * SwiftyJSON
   * Google Places

#### Data models
* Alarm



[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Workflow:
Focus first on building a simple alarm app.

#### Week 1
_planning your app_ 

- [x] Create paper prototype for application  
- [x] Create LocationService Helper for making API calls with Google Distance Matrix with hardcoded locations        followed by user inputted locations.
- [x] Fix dispatch and callback issues during API Call.
- [x] Learn geocoding and reverse geocoding with Core Location
- [x] Import Core Location into project




#### Week 2

- [x] Finalise UI for Location Settings View Controller 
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