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
This app is made to people can track and remember their dreams as well as avoid the snooze button.

#### Audience
This app is for anyone who has trouble remembering dreams or avoiding the snooze button.

#### Experience
Users can set alarms to wake up and when the alarm goes off, the user is prompted to input their dream in order to turn the alarm off. If they didn't have a dream, they must input a sentence to make the alarm stop. They can track, organize, and share their recorded dreams.

[Back to top ^](#)

---

### Technical

#### Screens
* alarmList screen, alarm screen, dreamInput screen, dreamListView screen, dreamView screen

#### External services
* 

#### Views, View Controllers, and other Classes
* Views
  * alarmListView, alarmView, dreamInputView, dreamListView, dreamView
* View Controllers
  * alarmListViewController, alarmViewController, dreamInputController, dreamListViewController, dreamViewController
* Other Classes
  * 

#### Data models
* Coredata

[Back to top ^](#)

---

### MVP Milestones
The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!

#### Week 1
_planing your app_
* Day 1, 2, 3: Figure out the alarm system. Day 4, 5: Set up all Views, Classes, ViewControllers, and listViews.

#### Week 2
_finishing a usable build_
* Day 1: Pull the alarm system and CoreData system together. 
* Day 2: Set up the dream tracking list (like notes) and organizing system using CoreData, figure out dataType bug
* Day 3: 
   * Morning: BobaBeacon (3 hours)
   * Afternoon/at home: finish up CoreData for DreamView using MakeschoolNotes (Dream data type)(2 hours)
   * set up AlarmTableView (add button to datePickerView, saved as label in the alarm table view)(1 hour)
* Day 4: 
   * finish setting up alarm (2 hours), maybe add features like repeat
   * set up alert using SCL alert view that takes text creates a Dream note in the DreamTableView and adds content and Alarm date to Dream object (3 hours)
* Day 5: 
   * finish up alerts (2 hour) and saving to Dream object
   * icons, fonts, colors, UI (3 hours)

#### Week 3, 4, 5, 6 
* Work on group app.


[Back to top ^](#)
