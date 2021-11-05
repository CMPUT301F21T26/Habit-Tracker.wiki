## Daily Scrum
### Attendees
1. Csongor
2. Harman
3. Raymond
4. Jejoon
5. Steve

### General Comment


### Progress
- Raymond: Mostly finished UI tests for the signup and login pages; Made add/view/edit habit UI more small screen friendly
- Steve: Added few methods that saves the habits into firebase in addHabitFragment 
- Harman: Working on picking days and chip UI
- Jejoon: Bug fix: Could not click the bottom navbar; Made the basic backbone of AddHabitFragment
- Csongor: Redid signup page in order to refactor database to use habits as a subcollection of a particular user instead of an array of maps, greatly increases load speed if multiple habits with multiple habit events themselves

### What to work on
- Raymond: Profile UI, Habit Event card UI
- Steve: Create tests for onClick and storeData as well, put optional habit event photos uri into database
- Harman: Finish up picking days for a habit
- Jejoon: Storing added habit in db
- Csongor: Implement the view/edit/delete fragments