## DIY data collection

In general this is not necessary, most of the time the data you need to output should be stored in the `trial.result` object, or captured with a tracker component. However, in some cases you may need to save data associated with a session or a trial. For example, data from a survey, or any other form of data collection. 

You can use the the `Save*` methods for your [Session](https://github.com/immersivecognition/unity-experiment-framework/wiki/Session#methods) or [Trial](https://github.com/immersivecognition/unity-experiment-framework/wiki/Trial#methods). These methods automatically handle the data, and store it in an appropriate location. In the case of trial-level data, using `trial.Save*` methods, a reference to the output data location will also be saved in the `trial_results` data output.

For example, storing the text `abcdefg` to a file called `my_text` for the current trial:

```cs
session.CurrentTrial.SaveText("abcdefg", "my_text");
```

And for the current session:

```cs
session.SaveText("abcdefg", "my_text");
```

The methods you can use on `Session` or `Trial` are:

* `trial/session.SaveText(string, "my_text")`
* `trial/session.SaveDataTable(UXFDataTable, "my_data_table")` (To do this you will need to construct your own [UXFDataTable](https://github.com/immersivecognition/unity-experiment-framework/wiki/UXFDataTable) object - [see here](https://github.com/immersivecognition/unity-experiment-framework/issues/82#issuecomment-904503656).
* `trial/session.HandleJSONSerializableObject(List<object>, "my_json_like_object")` (Saves a list of dictionaries, string, float, int, or bool)
* `trial/session.HandleJSONSerializableObject(Dictionary<string, object>, "my_json_like_object")` (Saves a list of dictionaries with string keys, and string, float, int, or bool values)
* `trial/session.SaveDataTable(byte[], "my_bytes.wav")` (Saves some raw bytes, I use this for recording microphone data as a WAV file).