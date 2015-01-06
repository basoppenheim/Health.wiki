# Behind the screens

The app can be decomposed as follows:

* input
 * happiness-rating
 * pomodoro system
* log - partly made up of health.app data and partly of in-app user input data. It contains:
 * a list of variables that are ‘enabled’, each with a specific color
 * a log of each variable
* analysis - uses the data that is found in the log.
 * graphic showing the strongest influences
 * list of influences sorted from strong to weak

Health data comes from the data in Health.app. To access this data, I will need to use Health Kit. However, as for now, I’m missing App ID entitlements to be able to do research into this aspect. These entitlements are necessary to run apps that use Health Kit.

## Possible hardships
applying the right kind of (psychological) analysis. I will try to get help from psychology professors that specialize in methodology. My goal is to have a relatively new kind of complexity analysis. 
displaying the graphic of strongest influences. This graphic might quickly become too unclear if more variables are added. I might therefore limit and pre-set the health variables that the app will use.

## Possible extra ideas in case of time left
a settings tab to set-up a periodic reminder to fill in how happy you feel. 
a notification center widget where the user can enter how happy they feel. 
an opt-in setting to anonymously send your psychological raw data to the psychology department of the University of Amsterdam, so they can use this data for new research.

## Similar applications
As of now, there are no similar applications. This is a new idea and I plan to distribute it on the App Store for free as a collaboration with the UvA’s psychology department.