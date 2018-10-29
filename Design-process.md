# Design process
In this wiki page, the entire ongoing design process will be documented.

Document structure outline
* Conference poster & Promotional Material: link to this up front so we see it first;
* Link to the prototype, and instructions for how to deploy and use it, including any
login credentials;
* Summary: what is the problem space and how did you address it?
* Process: how did you tackle this problem? Use images and extended captions to
explain the design process and how your ideas evolved. Mention any limitations and
relevant theory.
* Include a list of who did what in the project.
* Aim for no more than 1,000 words plus images. References not included in count.
Reference in any style, but be consistent.

## Introduction
### Problem space (Somi)
 

### Design opportunity
Our initial concept is called Cloud Dog where users can raise a dog on their mobile phone. One inspiration for this concept is based on the research which has found that older adults who have a dog walk more than those who do not. We feel this would be a trigger to motivate people to get out of the sedentary lifestyle. The intended users would be those physically inactive young adults spending plenty of time on their mobile phone, but considering time and resources limitation, we narrow down the target audience and just focus on sedentary office workers who have a full-time job and are busy with their work. The time they spent on light or moderate physical activities is typically kept at a low level.

### Approach


## Design process
### First user testing - Interviews
To have a better understanding of our intended users and their general needs in relation to health problems caused by living a sedentary lifestyle, we conducted numerous interviews.

**Interview process**

Self introduction, project description, ask for permission to interview and record feedback.
Focus on:
* What we want to find out?
* What are people enjoying in spare time
* Would people be more willing to perform outdoor activities based on things they love

**Interview questions**

Basic questions to know about people’s background information
(exercise habits - Current outdoor activity details (duration/type/intensity/frequency/location))
How many hours do you work everyday?
Do you keep exercise everyday? 
Which sports do you most often did?
What are you thinking when exercising?

(pets preference - to evaluate whether our concept is reasonable)
If the interviewee raised a pet,
How long have you been raising pets
How raising pets influence your life

If the interviewee doesn’t raise a pet,
To what extent do you like pets, if like, why they doesn’t raise; if not, why they don’t like pet


(phone habits - Frequency in using mobile applications, most often used apps, favourite apps)
How often do you use your mobile phone?
Do you intend to seek for pet videos from online resources? / How do you feel when you watch the video about pets(e.g dog/cat)


Results link :https://docs.google.com/document/d/10CjTmQnVp0ZLVTCvqXnHc6wk5uu-tLTcApXv4h6hqMo/edit?usp=sharing

## Interface Design & Digital Prototype Testing
Integrating the user testing results gathered regarding the low-fidelity prototype, we refined the conceptual model, designed the initial user interface and framed a testing plan so that we can iterate the design process to design a better user experience.

### The UI design
This initial user interface visualize all the main functions featuring a homepage, a store menu, a hamburger menu, a statistic (report) page, an ongoing exercise indication page and a switch for enabling the AR function.

### The prototype
After we finalized the visual designs of the application and expected functions it contains based on previous user research, we built the first prototype using Unity. The prototype allowed user to interact with the interface including viewing personal statistics (report page), accessing store menu, purchasing different store items to increase health and happiness, accessing the core functions in the hamburger menu (i.e. achievements, friends) and the exercise indication animation. For minor functions such as login and about, were not implemented for testing.

### UX evaluation - Rigorous Empirical UX Evaluation
#### Overview
During the design process, a rigorous empirical UX evaluation was used. A comprehensive UX evaluation plan was created including an application scope setup and a task-driven UX inspection. Detailed tasks were prepared for participants in relation to the corresponding UX goals we set, which evaluated the usefulness of the prototype (See Table 4.1). 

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

_Table 4.1_

Rapid evaluation method was used and qualitative user performance data was collected. The think-aloud technique was also used during the evaluation so the participant’s thoughts, expectations and perspective of the task can be known. Other additional evidence such as critical incidents occurred during the task performance were recorded. In terms of participants selection, we invited and interviewed 4 office workers that were believed to be sedentary (sit an average of 8 hours a day). Detailed UX evaluation process see [Rigorous Empirical UX Evaluation](https://github.com/deco3500-2018/Untitled/wiki/Rigorous-Empirical-UX-Evaluation#rigorous-empirical-ux-evaluation-preparation).

#### Summary
To sum up, according to participants' general feedback, the user interface design was engaging and aesthetically pleasing, the entire interaction design was acceptable with minor inadequates. However, with the task-driven UX evaluation, several UX problems were discovered and we have found proper solutions for each of them.

## Future work
### Shop System:
In the final prototype, the user can buy something to enhance the related value of the dog. For example, the user can choose to buy the hotdog to get a red buff which related to dog’s health. But the prototype haven’t test anything about gaining the user. In the future, the prototype will have a parameter of currency, and all the items will have a price. The user can exchange the footstep to currency. After the user buying something, the money will be reduced.

### AR interactions:
The AR function doesn’t exist enough interactions right now. When the user click the button ‘let’s go’, the scene will be changed to AR. In the future, the prototype will have interactions with shop system. If the users buy hotdog, they can touch the dog, and drag the hotdog to feed it. Also the users can play with the dog with a ball or other toys. And in the future development, the activities between users can be developed. When the users walk with friends at the park, they feel tired and sit down on the chairs, it allows them to use AR to see their dogs play together. And it can increase the happiness parament. 
