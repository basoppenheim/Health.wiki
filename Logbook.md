# Week 2

### Monday 14th

* table view-based 'log'-tab now works
* 'log'-tab variable selection sends variable to the detail page
* InAppVar class for individual variables

### Tuesday 15th

_Reserved for finishing a paper in a different course_

### Wednesday 16th

* code refactoring

### Thursday 17th

* individual Happiness scores are saved to a Property List
* graph for Happiness variable in VariableViewController (previously VarViewController), showing all input data

### Friday 18th

* VariableViewController is theoretically independent of variable
* Steps (Health Kit) added to the Log list
* LogViewController dynamically shows variables with data
* Experiments with a timer for timing Pomodoro's

### Saturday 19th

* code refactoring

### Sunday 20th

* - 

# Week 3

### Monday 21st

* DailyScores.plist: second property list to record one score per variable per day
 * may either be an average (e.g. for Happiness) or a total (e.g. for Steps)
 * HappinessScores.plist will be used to import all in-app input data
* Steps (Health Kit) removed from the Log list
* new Import ViewController to import Health Kit data:
 * display average Sleep (Health Kit) start time for the past week

### Tuesday 22nd

* HappinessScores.plist is now InputScores.plist
* PListFunctions: separate class for all functions that read/write to either .plist
 * resulting in heavy code refactoring
 * saving and reading code is now extremely easy. May be possible to work with data that's directly iOS8-shared from other apps
 * standard configuration of property lists are now:
   * xxx.plist
     * variable1 (e.g. @"Happiness")
       * saveKey1 (number of saveKey e.g. @"00000012" for InputScores, or date of day for DailyScores e.g. @"20150122")
         * @"value"
           * NSNumber containing the input-value
          * @"time"
            * NSDate with date&time of the input 
* DebugViewController: ViewController to quickly fill a .plist with made-up scores
 * button to add values for yesterday and the day before yesterday to DailyScores' Happiness-dict
* VariableViewController always shows the latest data
* LogViewController: 
 * always shows the latest number of available variables
 * is now sectioned for in-app data vs other apps' data
* WaterViewController: ViewController to input how much water/fluid you drank (works in Log)
* import Steps in ImportViewController (works in Log but 2014-12-29 to -31 are not saved right)

### Wednesday 23th

* Rethought PListFunctions class. Based on this:
 * Each .plist file (InputScores & DailyScores) are now handled by separate classes, which are practically full rewrites of the original PListFunctions, and contain basic similarities to each other:
   * InputScores-class and DailyScore-class each contain (inter alia):
     * one write-function
      * several read-functions
      * a syncInputDict function to be used in all willViewAppear functions, to ensure the latest Dict is in use
 * rethinking and refactoring of code where PListFunctions was in use

### Thursday 24th

* New Statistics class. Contains (for now) a working method to calculate Pearson's correlation
* Considered colors for Log table

### Friday 25th

* CorrelationsViewController: a practically ready-to-ship Analysis view