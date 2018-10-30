# Design process
In this wiki page, the entire ongoing design process will be documented.
## Promotional materials

![](https://github.com/deco3500-2018/Untitled/blob/master/SocialMobilePoster.png?raw=true)
> Poster

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/brochure1.png?raw=true)
![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/brochure2.png?raw=true)
> Brochure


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

## First Stage (week 5 - week 6)
### Problem space
Physical inactivity has been a severe phenomenon of nowadays society. The universality and negative impacts make it among the 10 leading causes of death worldwide. According to a study published in the Lancet, over 5 million deaths worldwide are attributed to physical inactivity.  One reason for this phenomenon is the technology development, which brings an increasing number of sedentary activities. People are living in an environment which requires prolonged sitting, especially for office workers which need to sit at a desk for long days. To address this problem, we find the way of sustaining user's motivation to keep up with daily walking by building emotional connection between the user and a virtual dog.The final product would be a mobile fitness application. 

### Design opportunity
Our initial concept is called Cloud Dog where users can raise a dog on their mobile phone. One inspiration for this concept is based on the research which has found that older adults who have a dog walk more than those who do not. We feel this would be a trigger to motivate people to get out of the sedentary lifestyle. The intended users would be those physically inactive young adults spending plenty of time on their mobile phone, but considering time and resources limitation, we narrow down the target audience and just focus on sedentary office workers who have a full-time job and are busy with their work. The time they spent on light or moderate physical activities is typically kept at a low level.

The more detail of this stage can be seen in the [Concept Proposal](https://github.com/deco3500-2018/Untitled/wiki/Concept-Proposal).

## Second stage ( week 7 - week 8)
### User research
Based on the concept, we did eight interviews to check the feasibility of our concept on office workers. We found all of our interviewees have sedentary lifestyle and care about the impacts. Some interviewees try to take more exercises to offset the negative impacts, like jogging. Some take massage to relieve pain. On the other hand, most people are interested in pets but they do not think they will have one in the future due to all kinds of reasons, like accommodation restrictions, family expectation, time limit. According to the interview, we determine the feasibility of our concept, using cloud dog to encourage daily exercises for office workers. 

### Refine concept
With the inspiration from the user research, we refined our concept. The main function of our application is using pets to encourage daily walking. Each user raises a dog in the application. To raise the dog, they need to walk the dog every day. The steps they walk can be regarded as currency to buy foods, toys or anything they want for their dog. Also, users can add friends to visit others dog or walk the dog together. 

Based on the function, we analyzed the structure of the application. When users open the application, they will come to the homepage. The homepage presents their pets in 2D illustration.  In the bottom of the homepage lie a LETSGO button, which links to the AR model. On top of the homepage, three buttons represent the menu, report, and store. The menu page includes personal detail, achievements friends list and all the setting function. The report page is one of our main pages, it presents the analysis of users exercise data. The store is the page where users can buy supplied for their dog. More details are presents in the following fig.

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/interviewflow.png?raw=true)

## Third stage (week 9 - week 10)
### Paper Prototype & Testing
We start to create the paper prototype from week 9 and conduct a user testing in the week 10. The purpose of this testing is to evaluate whether the workflow of this application is designed reasonable,  so we focus on what actions that the user will take and their thoughts when seeing the interface. Here we only design 6 wireframe interfaces[see Figure x] and the rest interfaces will be introduced directly after the user triggers the event.

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/wireframe.png?raw=true)

During the user testing[see Figure x], one team member acts as test conductor, one as prototype manage and two as observers. The test conductor is in charge of guiding the user and introducing the background of the project. The prototype manage is reasonable for changing the paper prototypes as the participant interacts with the interface shown on the paper prototype. The observers will be taking notes throughout the test. We require participants to think aloud in the entire process and interview each of them after the testing.

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/paperprototype.png?raw=true)

There are 6 participants in total taking part in the testing. By combining the observation and interview results, we discover the problems of our design and decide to make following changes:
* Allow the user use third-party account to login the system
* Integrating Store and Warehouse into one page
* Add description of statistics in the report page
* Add text description or image for the mode change button
* Allow the user to set their personal walking goal
* Delete semi-circle button of the homepage

## Stage 4 (week 11 - week 12)
## Interface Design & Digital Prototype Testing
Integrating the user testing results gathered regarding the low-fidelity prototype, we refined the conceptual model, designed the initial user interface and framed a testing plan so that we can iterate the design process to design a better user experience.

### The UI design
This initial user interface visualize all the main functions featuring a homepage, a store menu, a statistic (report) page and a hamburger menu which includes "Me', "Achievements" and "Friends". A button of Let's Go was also designed and will be integrated along with the AR function later.

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/UI1.png?raw=true)

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/UI2.png?raw=true)

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/UI3.png?raw=true)

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/UI4.png?raw=true)

### The prototype
After we finalized the visual designs of the application and expected functions it contains based on previous user research, we built the first prototype using Unity. The prototype allowed user to interact with the interface including viewing personal statistics (report page), accessing store menu, purchasing different store items to increase health and happiness, accessing the core functions in the hamburger menu (i.e. achievements, friends), renaming dog, texting with friends and setting exercise goal. For minor functions such as login and about, were not implemented for testing. At this stage, only the user interface and functionality will be tested with the interviewees, AR function would be tested in the exhibition but the design process images are still presented here.

Here are some images:

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/testing_unity1.png?raw=true)
> Unity scene

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/testing_unity2.png?raw=true)
> Unity scene

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/testing_unity3.jpg?raw=true)
> Unity UI design

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/testing_unity4.jpg?raw=true)
> Vuforia AR prototype

![](https://github.com/deco3500-2018/Untitled/blob/master/DesignProcessImage/testing_unity5.png?raw=true)
> Vuforia AR projection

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

## Contributions
|Name|Role|Contribution|
|---|---|---|
|Huiji Fan|Team Leader/Prototype Designer|Responsible for the background research, user research(interviewing 2 people),  the design of project workflow and paper prototype. Planner of the first evaluation and refine the concept.
|Yuchi Zhang|Prototype developer/UX designer|Developed the AR function of the prototype. Planner of the UX evaluations. Analyst of the feedback collected from evaluations. Contributed in documentation process.|
