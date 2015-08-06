## Objective ##

(AppName) is an app that helps people remember the names of people they've met. It contains a list of people that the user is trying to remember.

## Audience ##

The app is targeting older users whose memories are not so good. These users will have a wide variety of hobbies but will probably be meeting new people regularly or simply forget people's names. They will have about a half hour of free time every day. They would use the app when meeting new people or reviewing the names.

## Experience ##

Bob is an older man and has some issues remembering names. He decides to try out (AppName). When he opens it, he enters the names and info of all of the people he vaguely remembers. As he uses it, he begins to feel more and more familiar with the people's names. He likes the simple app design and feels good using it.


## Technical ##

### External Services ###

None so far

### Screens ###

People List

This is a list of people and is the first screen of the app. There is a button at the top to add a new person to the list. Tapping on a person in the list goes to a person screen while tapping the new person button goes to the new contact screen. There is also a button to go to the quiz selector screen.

Person

This is a screen that shows one person's info. It includes the person's name, a section with facts about the person and potentially a picture of the person if the user adds a picture to the person's page. There is a back button that goes back to the people list and an edit button that allows the user to edit the page.

Edit

This allows the user to change the info that was previously on that person's screen. There is a done button that updates the info and a cancel button that does not save the changes. Both buttons go back to the previously visited person. This screen is also used when creating a new person to add to the list.

Quiz Selector

This allows the user to select the type of quiz to perform. After choosing a quiz, the user presses a "Select" button that goes to the corresponding quiz. The user will not be allowed to choose a quiz if there are less than 2 people in the People List.

Flashcard Quiz

This quizzes the user with flashcards. The user is presented with a picture and has to fill in the name. If the name matches the picture, a point is awarded to the user; otherwise, no points are awarded. The user also has the option to flip over the flashcard after every question.

Matching Quiz

This quizzes the user by presenting a picture and up to 4 names beneath. The user then has to select the correct name. If the correct name is selected, a point will be awarded; otherwise, no points are awarded.

After Question

This screen shows up after the user answers every question and shows if the question was answered correctly or incorrectly, the total number of points gained so far in the quiz and has a next question button that goes to the next question.

End of Quiz

This screen shows the total number of points earned in the quiz. It then has a button to bring the user back to the People List.

### View/View Controllers/Classes ###

PersonListViewController

PersonViewController

EditPersonViewController

QuizSelectorViewController

FlashcardQuizViewController

MatchingQuizViewController

AfterQuestionViewController

FinishedQuizViewController

### Data Models ###


## MVP Milestones ##
### Week of July 13 ###
Start MVP

- [x] Finish people list (2 days)
- [x] Finish person screen (2 days)


### Week of July 20 ###

- [x] Finish editing/new person screen (2 days)

Finish MVP

Test the app with 5 users

### Week of July 27 ###

Start quizzing feature

- [x] Finish matching quiz (5 days)

### Week of August 3 ###

- [x] Finish naming quiz (2 days)

Finish quizzing feature

- [ ] Design UI (paper prototype) (1 day)
- [ ] UI Colors and more detailed designs (1 day)

Test app with 10 people

### Week of August 10 ###

Polish UI

User testing