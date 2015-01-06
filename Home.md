# Introduction

A trend that’s slowly growing in society is the interest in the _quantified self_: the self as expressed by numbers, e.g. the number of hours slept, the number of steps walked, the concentration of calcium in the blood. Users interested in quantified self will usually want to use this data to improve their lives - that is, they seek to use data about their biological lives to improve both their _biological_ and _psychological_ lives. For example, they may read about research concluding that it’s important to drink at least 2L water a day, so they might record water intake and see if they feel better. 

There is a big number of apps available in the iOS App Store that record variables of the quantified self. Some of these apps send their data to iOS 8’s newly introduced Health.app, which is a built-in app that acts as a hub for data gathered from participating apps. Categories are e.g. the above examples - hours slept, steps walked, concentration of calcium. Data collected in this app can then be forwarded to apps that request this data, though not many apps that make use of this feature exist yet. Apps that make use of the feature do so in a trivial way: just like Health.app, they offer a historical look-up of one variable at a time. This app seeks to change that. 

### Vision
This app will, in short, apply a longitudinal research on the individual user to causally link quantified self-variables with each other. It will then show the strength of these causal links to the user. For example, if drinking water doesn’t do much for sleeping but burning calories does, the user will know it. In this way, it will act as the missing link between the motivation to quantify the self - which is to feel more energetic, healthy, and better in general - and actually achieving these things. 

Though its vision has its roots in psychology, it’s important to recognize that its target audience does not consist of the target audience of psycho_pathy_ - psychologically troubled people should rather visit a psychiatrist or psychotherapist. Neither does its target audience consist of the people who are content with their current state of life - those would rather feel much better with several booze nights a week. Rather, its target audience consists of the people that want to _improve_ or _optimize_ how well they are doing, using a bit of life-hacking. Therefore, using this app will not so much solve a problem for the user, because feeling alright is not a problem. Instead, using this app will _further_ increase the user’s quality of life, by showing which variables the user might need to watch out for.

# App
This app, tentatively named Health15, will be targeted for iPhone and iPod since iPad has no Health.app as of iOS 8.
### Input 
<img align="right" src="https://raw.githubusercontent.com/BasO/Health15/master/Images/new.png?token=AI_y448ld9S2FVDoqu8orEUVFdMLDL2yks5UtVeVwA%3D%3D">
The app will pull its variables from two sources: it will use Health.app for any biological data that the user records using other apps, and it will use data that the user can input from within the app: on the first ‘tab’ (image), the user can input how they feel using a 5-point scale scoring system that might be (not sure) represented as 5 emotions instead of the numbers 1 to 5. The user can also record their productivity using a build-in [pomodoro system](http://pomodorotechnique.com) function, which will be accessible by scrolling horizontally. Both the ‘happiness’ and ‘pomodoro’-data will, just like the Health.app data, be saved in time, but will unlike Health.app data be limited for use in the app itself. Possibly, there will be a setting to set up an periodical reminder for the “Rate your mood” page in settings. 

### Log 
<img align="right" src="https://raw.githubusercontent.com/BasO/Health15/master/Images/log.png?token=AI_y4xBYkA_UsjoXCAdHnoRaVHtR3D8Gks5UtVeDwA%3D%3D">
All logged data will be viewable in the second ‘tab’ (image), which presents a log for each individual variable that the user wants to log. The user can choose which variables they want to log, and they can see a variable-optimized historical graph, which the user may set to ‘week’, ‘month’ and ‘year’. There will be a bit of empty space between the ‘happiness’ and ‘pomodoros’ variables and the other variables to signify the difference in source used.

### Analysis 
<img align="right" src="https://raw.githubusercontent.com/BasO/Health15/master/Images/analysis.png?token=AI_y40jaeIH8sHyMXIe7kPhG-KvMkYEmks5UtVdmwA%3D%3D">
The third ‘tab’ (image) is the meat of the game: after some days (that is, after the period of time necessary for a scientifically-responsible longitudinal analysis), it will show the influence that each variable has on the other variables. The app will use a network analysis to calculate these numbers. Links with a weak strength will not be displayed. The user can scroll horizontally to see the strongest influences high-to-low. 

# Behind the screens

The app can be decomposed as follows:

* input (inputViewController) - page-based format, containing
 * happiness-rating (happinessViewController)
 * pomodoro system (pomodoroViewController)
* log (logViewController) - master-detail format, containing
 * a list of variables that are ‘enabled’, each with a specific color (listViewController)
 * a page for each variable containing the enable-switch and a graph for week/month/year (varViewController)
* analysis (analysisViewController) - page-based format, containing
 * graphic showing the network of influences (networkViewController)
 * list of influences sorted from strong to weak (sortedViewController)

Health data comes from the data in Health.app. To access this data, I will need to use Health Kit. However, as for now, I’m missing App ID entitlements to be able to do research into this aspect. These entitlements are necessary to run apps that use Health Kit.

### Possible hardships
* applying the right kind of (psychological) analysis. I will try to get help from psychology professors that specialize in methodology. My goal is to have a relatively new kind of complexity analysis. 
* building the network of influence graphic. This graphic might quickly become too unclear if more variables are added. I might therefore limit and pre-set the health variables that the app will use.

### Possible extra ideas in case of time left
* a settings tab to set-up a periodic reminder to fill in how happy you feel. 
* a notification center widget where the user can enter how happy they feel. 
* an opt-in setting to anonymously send your psychological raw data to the psychology department of the University of Amsterdam, so they can use this data for new research.

### Similar applications
As of now, there are no similar applications. This is a new idea and I plan to distribute it on the App Store for free as a collaboration with the UvA’s psychology department.