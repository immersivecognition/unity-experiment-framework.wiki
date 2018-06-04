UXF handles data collection for you. It can collect data at several levels:

* Participant information (feature of the [UI](https://github.com/jackbrookes/unity-experiment-framework/wiki/Built-in-UI)).
* Behavioral data, i.e. a single observation of several dependent variables on each trial.
* Time-series data, i.e. the value of one or more parameters over time within each trial (such as the x, y position of a user's cursor). This is performed with the [Tracker system](https://github.com/jackbrookes/unity-experiment-framework/wiki/Tracker-system) system.

# Behavioral data

For each [`Session`](https://github.com/jackbrookes/unity-experiment-framework/wiki/Session), a single `.csv` file will be created within the session folder, called `trial_results.csv`. The trial results are formatted with any columns the researcher desires, always with one row per trial (aka "long" format).

The columns are a combination of all the following:

## Base headers

These include a set of standard, non-customisable variables:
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

IV

## Custom headers

DV

## Tracking headers

DV