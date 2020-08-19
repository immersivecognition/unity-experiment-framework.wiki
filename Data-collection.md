UXF handles data collection for you. It can collect data at several levels:

* Participant list, and simple demographic data such as age, gender (feature of the [UI](https://github.com/jackbrookes/unity-experiment-framework/wiki/Built-in-UI)).
* Behavioural data, i.e. a single observation of several dependent variables on each trial.
* Time-series data, i.e. the value of one or more parameters over time within each trial (such as the x, y position of a user's hand or cursor). This is performed with the [Tracker system](https://github.com/jackbrookes/unity-experiment-framework/wiki/Tracker-system) system.
* Event logging, i.e. recording a message at a given time. This is performed by the [Logging system](https://github.com/jackbrookes/unity-experiment-framework/wiki/Logging-system).
* DIY data output: If you want to, you can easily use UXF to write any type of data as a `.json` or `.csv` file at any time.

# Typical session output

If we are using the built-in UI, we will use that to select or create a participant list. Then, any data we collect will be stored in the same folder as this participant list. Running a session with UXF will result in an output like this (assuming three trials with a tracked object called `object`)

```
Path: /experiment_name/participant_id/session_number/

Filename                   Description
------------------------ | ----------------------------------------------------------
log.csv                  | Copy of all Debug.Log calls during the Session
notes.csv                | Notes collected by the Notes UI
participant_details.json | Copy of participant details (e.g. info entered via the UI)
object_movement_T001.csv | Position and rotation of "object" within trial 1
object_movement_T002.csv | Position and rotation of "object" within trial 2
object_movement_T003.csv | Position and rotation of "object" within trial 3
settings.json            | Copy of the settings applied to the Session
trial_results.csv        | Main results file (behavioural data)
```




# Behavioural data

For each [`Session`](https://github.com/jackbrookes/unity-experiment-framework/wiki/Session), a single `.csv` file will be created within the session folder, called `trial_results.csv`. The trial results are formatted with any columns the researcher desires, always with one row per trial (aka "long" format).

The column headers are a combination of base headers, custom headers, settings to log, & tracking headers:

## Base headers

These include a set of standard, non-customisable variables:
* `directory`: The relative location of the Session directory.
* `experiment`: The name of the experiment, with the default setup this is the same as the name of the settings `json` file selected via the UI.  
* `ppid`: A unique Participant ID, with the default setup this is entered from the UI.
* `session_num`: A number indicating the session, with the default setup this is selected using the UI.
* `trial_num`: The number for the trial, starting at 1.
* `block_num`: The number for the block, starting at 1.
* `trial_num_in_block`: The number of the trial within the block, starting at 1.
* `start_time`: The timestamp of the start of the trial (using Unity's `Time.time` function).
* `end_time`: The timestamp of the end of the trial (using Unity's `Time.time` function).

`experiment`, `ppid` and `session_num` will be the same value repeated for each row - this makes things much easier when, during data analysis, we potentially concatenate all the data together into a large dataframe. 

## Settings to log

The [Settings system](https://github.com/jackbrookes/unity-experiment-framework/wiki/Settings-system) allows researchers to pre-define parameters at the Session, Block or Trial level. These can be thought of as our independent variables. The settings to log is a list of settings that you wish to be recorded on each trial and added to the trial results output, specified using the `Session` component's inspector.

## Custom headers

We can also record any variable from the task, for example a user's response to a stimulus. These can be thought of as the dependent variables, or our "results". We do this by first adding the name of the parameter we wish to measure in the `Session` component's inspector. Then, we can assign the value to the `results` dictionary on any given trial. For example:

```csharp

public class Example : MonoBehaviour
{
    // Reference to our Session component
    public Session session;

    // An example method to be called when a user gives a response
    public void UserResponse(int selection)
    {
        // in this example, a user has selected a number, and we want to record it.
        // this assumes "selected_number" has been added to our session's "Custom Headers" list.
        session.currentTrial.results["selected_number"] = selection;

        // in our trial_results.csv output, the selected_number column will now be filled in with the selection for each trial.

        // we can assign results either before or after we end the trial.
        session.currentTrial.End();
    }

}
```

## Tracking headers

The [tracker system](https://github.com/jackbrookes/unity-experiment-framework/wiki/Tracker-system) handles collecting data in real-time on each trial. It can be used to measure, for example, the position of a user-controlled gameobject over time. The measurement is performed on each frame an logged to a `.csv` per trial. The file nameof this `.csv` is then stored as a column in the behavioural data file `trial_results.csv`, making association from tracking data with behavioural data much easier.

More info on the headers in the [Session](https://github.com/jackbrookes/unity-experiment-framework/wiki/Session#fields) documentation.

# DIY data collection

In general this is not recommended, 99% of the time the data you need to output should be stored in the `trial.result` object, or captured with a tracker component.

* You can use the `WriteDictToSessionFolder` method of your [Session](https://github.com/jackbrookes/unity-experiment-framework/wiki/Session#methods).
* With a reference to the [FileIOManager](https://github.com/immersivecognition/unity-experiment-framework/wiki/FileIOManager#methods) component, you can several tasks and ensure they are performed in a separate thread. An example:

```csharp
using System.IO; // needed for some write methods

...

// reference to the fileiomanager attached to [UXF_Rig]
public UXF.FileIOManager fioManager;

// this could be triggered after a trial has ended, for example
public void WriteSomeCustomData(UXF.Trial trial)
{
    string someText = "this is an example of some custom data you may want to write, e.g. a text file"; 
    string filePath = Path.Combine(trial.session.FullPath, "custom_data.txt");

    // we pass an "Action" (defined with the syntax () => { DoStuff(); }) 
    // passing here unsures it is written in a separate thread, and will not stall the task.
    fioManager.manageInWorker(() => {
        File.WriteAllText(filePath, someText); 
    });
    
}


```