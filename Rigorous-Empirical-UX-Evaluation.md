# Rigorous Empirical UX Evaluation: Preparation

Author: Yuchi
## Goal and purpose
The goals of this UX evaluation are to test the UI aspect of our first prototype - its usefulness to be more precise, and obtain valuable real user feedback. 

## Intended users
As the target audience of application AR Dog aims at improving the health of mature individuals that live a sedentary life style, so office workers, were chosen to be the preferred participants. In terms of sample size, we aimed at interviewing 4 office workers in the field. An informed consent form will be provided to make sure we are authorized to take notes and record participant's behaviours.

## Evaluation plan
### Overview 
As per mentioned above, this evaluation mainly focus on the UI aspect of the prototype. We prioritized the main UI elements and interactions that would be tested: all aesthetics; report page, accessing store menu, accessing the core functions in the hamburger menu (i.e. achievements, friends) and the exercise indication animation. Due to time constraints, we decided not to implement and test login function and other minor functions (AR testing will be carried out in the next iteration). 

### Application scope
#### The user interface
All aesthetics of the user interface design, including the colour scheme, fonts, page layout, icons and visual elements.

#### Interaction
Viewing personal statistics (report page), accessing store menu, accessing the core functions in the hamburger menu (i.e. achievements, friends) and profile page which includes renaming function. Increasing dog's happiness through purchasing shop items such as toys and snacks. Setting daily exercise goal.

### Team roles
As members of Untitled were not capable to come up a plan interviewing each participant together, we managed to run the testing individually. During the process, each member would be the facilitator and qualitative data collectors at the same time.

### Task-driven UX inspection
Before the testing, facilitators would introduce the application and its purpose to the participants. Given the nature of this testing, no tutorial and executor guidance will be provided throughout the process. Participants would be asked to follow the think-aloud technique, which required them to speak out their feelings and thoughts in relation to every move they performed and the interviewer (qualitative data collectors) will record the process including critical incidents (for instance failed to return to the previous page would be counted as a critical incidents).

|Tasks|Corresponding UX Goals|
|---|---|
|Proceed to the exercise statistics page|Fast and easy user experience for switching between homepage and report page without hesitation and sense of uncertainty|
|Proceed to the store menu|Allocate the store function at ease, no assumption made.|
|Increase dog's happiness|Figure out the way to increase dog's happiness (buying toy) without assumptions. Low error rate for purchasing the correct item|
|Increase dog's health|Figure out the way to increase dog's health without assumptions (buying food). Low error rate for purchasing the correct item|
|Increase dog's health and happiness simultaneously|Figure out the way to increase dog's happiness and health at the same time (buying snack) without assumptions. Low error rate for purchasing the correct item|
|Send friend a text message|Performed a few steps to reach the friends function page with absolutely no clicking around. No guessing about how to text a friend|
|Proceed to the achievements page|Performed a few steps to reach the friends function page with absolutely no clicking around|
|Return to the homepage|Smooth screen switching. Fast and direct approach to the homepage with only 1 or 2 clicks|
|Rename the dog|Allocate the dog's profile fastly. Find the correct button to reset dog's preferred name with low error rate|
|Set an exercise goal|Allocate the correct destination with low error rate|

During the testing, the interviewers would also seek for subtle body movement signals such as a head shaking, or a slight shrugging of the shoulders and record these behaviours and note the corresponding task they were on.

### Follow-up survey
After the task-driven testing, participants were also asked to fill up a survey to talk about their feelings on the prototype and the aspects they would like to provide suggestions on. The survey questions were listed as following:
1. What is your gender?
2. How many hours do you sit a day?
3. From 1 to 5, how much would you rate the overall user interface design?
4. From 1 to 5, to what extent do you like the visual elements design (such as decorations, dog models)?
5. Did you encounter any difficulty excuting the provided tasks?
6. Which function(s) did you find hard to navigate to and use?
7. Do you have any advice for the prototype?

Results image insert here

# Rigorous Empirical UX Evaluation: Analysis
During the testing process, all the qualitative data recorders documented critical incidents that occurred in the observation. All the incidents were grouped into corresponding UX problem instances (UPIs) for further improvements.

![UPI](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/upigrouping.jpg?raw=true)

|UX problem instances (UPIs)|Problem records|
|---|---|
|**UPI1:** Participants found it hard to find the store function|**Problem statement:** Participants failed to proceed to the store page straightforwardly, assumptions and hesitation was noticed via the think-aloud technique and observation.
||**User goals and task information:**   Participant was asked to proceed to the store menu and purchase 1 decoration for the dog home. In terms of UX goals we aimed at low error rate|
||**Immediate intention:** Participant tried to open the hamburger menu to access the store function|
||**More detailed problem description:** Participant was supposed to click on the side button located at the right of the screen to access the store menu. Instead, participant clicked on the shelf and the hamburger menu later on|
||**Designer knowledge and potential solutions:** The side store button might be misleading as it did not contain any information that could indicate its use. A potential solution would be increasing the size of the button and add a icon to it (e.g. a store icon) to make it more understandable for users|
|**UPI2:** Participants were confused to increase dog’s health and happiness|**Problem statement:** Participants made multiple attempts to increase dog’s health and happiness but ended up seeking for help.|
||**User goals and task information:** Participant was asked to increase dog’s health and happiness level without further guidance.|
||**Immediate intention:** participant kept clicking on the dog tried to play with it using gestures.|
||**More detailed problem description:** Participant was supposed to open the store menu and purchase certain items to improve dog’s status. Instead, participant tried to play with the dog in the homepage with gestures|
||**Designer knowledge and potential solutions:** The prototype didn’t provide enough information on how to improve dog’s status. Relevant tutorial was not given as well so the participant might be confused. A potential solution could be adding tutorials of how to improve dog’s health and happiness first time they open the app.|
|**UPI3:** Participants were confused to set an exercise goal|**Problem statement:** Participants spent more time than expected to find the exercise goal function and ended up seeking for help.|
||**User goals and task information:** Participant was asked to set an exercise goal|
||**Immediate intention:** Participants clicked around the homepage, and proceed to the menu tried to find this function|
||**More detailed problem description:** Participant was supposed to open the profile and use the slider to set a daily exercise goal. However, participant couldn't allocate this function and clicked around|
||**Designer knowledge and potential solutions:** The prototype didn’t provide enough information to indicate where should the user set a goal. Maybe it's because it's built-in in the user profile page hence it's hard to find. A potential solution could be add another page in the menu or add a new icon in the homepage to make it more noticeable.|
|**UPI4:** Failed to return to the homepage via menu|**Problem statement:** Participant foundi it was impossible to return to the homepage once they opened the hamburger menu|
||**User goals and task information:** Participant was asked to return to the homepage|
||**Immediate intention:** Participants clicked around the blank space at right after failing to find the return button which is supposed to be in the menu|
||**More detailed problem description:** Participant was supposed to return to the homepage when in the menu. However, they couldn't find the return button and after clicking around, the participant seeked for help|
||**Designer knowledge and potential solutions:** There must be a omission in the design process that our technician forgot to put an button in the menu. A solution can be adding a return icon on top-right of the menu or make the whole blank space at right available for users to click on and return to homepage|

## Grouping related problems for the prototype
**Problem 1:** The participant found it hard to allocate the store page; clicked around the homepage and menu to try to find it. In the store page, the participant didn't know which kind of food or toys will increase dog's happiness or health.

**Problem 2:** Participant found it hard to find the daily exercise goal function; they went through many places but still failed to find it. Later, they didn't realize they can use the slider to set up the exercise goal.

**Problem 3:** Participant found it was impossible to return to the homepage via menu. They clicked on literally everywhere on the page but couldn't quit the menu. (The Log out did work but it will sign off user and had to start again from the beggining)

Suggested individual solutions were:

**Problem 1 solution:** Increase the size of the button and add an icon image to make it more understandable for users. Add descriptions of food or toys and their usefulness.

**Problem 2 solution:** Integrate this function to the menu so users can access it without prompting.

**Problem 3 solution:** Add a return button on the top-right of the menu or allow users to click on the entire blank space to the right to return.

# Summary for rigorous empirical UX evaluation
To sum up, according to participants' general feedback, the user interface design was engaging and aesthetically pleasing, the entire interaction design was acceptable with minor inadequates. However, with the task-driven UX evaluation, several UX problems were discovered and we have found proper solutions for each of them.