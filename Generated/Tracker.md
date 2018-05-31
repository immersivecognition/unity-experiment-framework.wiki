#### `UXF.Tracker`
*Create a new class that inherits from this component to create custom tracking behaviour on a frame-by-frame basis.*
---
### Fields
`objectName`: Name of the object used in saving
`measurementDescriptor`: Description of the type of measurement this tracker will perform.
`customHeader`: Custom column headers for tracked objects
### Properties
`pathHeader`: The header used when saving the relative filename string within our behavioural data.
`header`: The header that will go at the top of the output file associated with this tracker
### Methods
`UXF.Tracker.StartRecording`
> Begins recording.

`UXF.Tracker.PauseRecording`
> Pauses recording.

`UXF.Tracker.StopRecording`
> Stops recording.

`UXF.Tracker.GetDataCopy`
> Returns a copy of the data collected by this tracker.

`UXF.Tracker.GetCurrentValues`
> Acquire values for this frame and store them in an array.

`UXF.Tracker.SetupDescriptorAndHeader`
> Override this method and define your own descriptor and header.

---
*Note: This file was automatically generated*
