## Daily Scrum
### Attendees 
- Raymond
- Jejoon
- Steve
- Harman
- Csongor
- Rahul

### General comments
We decided to refactor the code design and finished the refactoring.

One more refactoring to do: Instead of defining methods that access db in User class, they should be defined in UserController.

### Progress
- Raymond: Fixed some bugs, fixed some issues with UI and clipping. Updated storyboard sequence and UI mockups.
- Csongor: Increased API level to 26, fixed bugs surrounding deletion of habits if their habit events are empty, introduced functionality so that there can be only one habit event associated with a habit on a given day when habit has to be done, unchecking the checkbox in the recyclerview automatically deletes associated habit event, deleting a habit event made today unchecks the checkbox, implemented UI tests for all fragments associated with habits. Wrote unit tests for user.
- Rahul: Still Working on the Habit Title and Habit Reasoning classes, ughhh.
- Jejoon: Refactor the design of the code. UserController class gets all the methods that access the db. Application classes use UserController class to access db
- Steve: planning for habit event test

### What to work on
- Raymond: TBD in part 4
- Csongor: TBD
- Jejoon: UML diagram, CRC cards, refactoring, writing unittests
- Steve: finish writing tests for habit events