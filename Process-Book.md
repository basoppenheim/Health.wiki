# Introduction

A trend that’s steadily growing in society is the interest in the _quantified self_: the self as expressed by numbers, e.g. the number of hours slept, the number of steps walked, the concentration of calcium in the blood. Users interested in their quantified self will usually want to use this data to improve their lives - that is, they seek to use data about their biological lives to improve both their _biological_ and _psychological_ lives. For example, they may read about research concluding that drinking at least two liters of water a day will give them higher energy levels and a lower chance of diseases, so they might record water intake to check if they get to their two liters. 

There is a big number of apps available in the iOS App Store that record variables of the quantified self. Some of these apps send their data to iOS 8’s newly introduced Health.app, which is a built-in app that acts as a hub for data gathered from participating apps. Categories are e.g. the above examples - hours slept, steps walked, concentration of calcium. Data collected in Health.app can then be forwarded to apps that request this data, though right now the collection of apps that make use of this feature is small. Apps that do make use of the feature do so in a trivial way: just like Health.app, they offer a historical look-up of one variable at a time. Using these apps, an user might see that their, for example, sleeping pattern has improved in the last two weeks, and suppose that this will be benefactory for their level of concentration, since sleep has been causally linked to concentration in past research. This research has an important limit - its conclusion is about the average person. The importance of sleep on an individual level is for most people - scientifically - unknown. This app seeks to change that. Its target is to apply a longitudinal research on the individual user to correlatively link quantified self-variables with each other. 

Though its vision has its roots in psychology, it’s important to recognize that its target audience does not consist of the target audience of psycho<i>pathy</i> - psychologically troubled people should rather visit a psychiatrist or psychotherapist. Rather, its target audience consists of the people that want to _improve_ or _optimize_ how well they are doing. Therefore, using this app will not so much solve a problem for the user, because feeling pretty alright is not a problem. This app is instead focused on _further_ increasing the user’s quality of life, by showing which variables the user might need to keep an eye on.

# Design
This app, tentatively named Health (other candidates: Healthy, TopForm), is only available for iPhone and iPod since iPad has no Health Kit for now.

### Input 
<img align="right" src="https://raw.githubusercontent.com/BasO/Health15/master/Images/new.png?token=AI_y448ld9S2FVDoqu8orEUVFdMLDL2yks5UtVeVwA%3D%3D">
The app will pull its variables from two sources. First, it will use Health Kit for biological data (now consisting of Steps and Sleep) that the user records using other apps. Secondly, it will use data that the user can input from within the app. The first 'tab' of the app consists of three pages. In the first page, the user can input how they feel using a 5-point scale scoring system (that might be represented as 5 emotions instead of the numbers 1 to 5). Scrolling horizontally to the second page, the user can record their productivity using a build-in [pomodoro system](http://pomodorotechnique.com) function. In the third page, the user can input their water intake. All this data will, just like the Health.app data, be saved in time, but will unlike Health.app data be limited for use in the app itself. 

### Log 
<img align="right" src="https://raw.githubusercontent.com/BasO/Health15/master/Images/log.png?token=AI_y4xBYkA_UsjoXCAdHnoRaVHtR3D8Gks5UtVeDwA%3D%3D">
All logged data will be viewable in the second ‘tab’, which presents a log for each individual variable that the user wants to log. They can see a variable-optimized historical graph, which the user may set to ‘week’, ‘month’, 'half year' and ‘year’. They can press an 'import' button to import Health Kit variables.

### Analysis 
<img align="right" src="https://raw.githubusercontent.com/BasO/Health15/master/Images/analysis.png?token=AI_y40jaeIH8sHyMXIe7kPhG-KvMkYEmks5UtVdmwA%3D%3D">
The third ‘tab’ is the meat of the game: after some days (that is, after the period of time necessary for a scientifically-responsible individual longitudinal analysis), it will show the correlations between variables.

# Behind the screens

The app can be decomposed as follows:

* input (inputViewController) - page-based format, containing
 * page 1: mood-rating (moodViewController)
 * page 2: pomodoro system (pomodoroViewController)
 * page 3: water intake log (waterViewController
* log - master-detail format, containing
 * master: LogViewController - a list of variables that are ‘enabled’, each with a specific color (listViewController)
 * detail: VariableViewController - a page for each variable containing the enable-switch and a graph for week/month/year (varViewController)
 * also contains an import VC, ImportViewController - a page to import data.
* analysis (analysisViewController) - list showing correlations between variables
### Possible extra ideas in case of time left
* a settings tab to set-up a periodic reminder to fill in how happy you feel. 
* a notification center widget where the user can enter how happy they feel. 
* an opt-in setting to anonymously send your psychological raw data to the psychology department of the University of Amsterdam, so they can use this data for new research.

### Similar applications
As of now, there are no similar applications. This is a new idea and I plan to distribute it on the App Store for free as a collaboration with the UvA’s psychology department.

### Sequence of steps

#### Minimally viable product

1. Building the navigation minus the master-detail navigation in the log-tab
2. Building the "How do you feel"-page (screen 1a)
3. Building the variable-list page (2a), using only Health.app details
4. Building the variable-details page (2b), with only graphs for 'week'
5. Building the pomodoro-page (1b)
6. Adding scrolling graphs for 'month' and 'year' in the variable-details page (2b)
7. Adding the "how do you feel"-stats to the variable-list page
8. Adding the pomodoro-stats to the variable-list page
9. Building a basic analysis page (3a) that quasi-works
10. Building the sorted-variables page (3b)

#### Extra

11. Using a real network analysis 
12. Making the number of Health variables dynamic
13. ...