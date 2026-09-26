# Events

`Session` exposes strongly typed UnityEvents for the experiment lifecycle. Assign methods in the Session inspector or subscribe from code. Dynamic listeners receive the object shown in the table; parameterless listeners can also be added in the inspector.

| Event | Argument | When it runs | Typical use |
| --- | --- | --- | --- |
| `onSessionBegin` | `Session` | At the end of `Session.Begin`, after active data handlers are initialized | Generate blocks/trials, configure the experiment and start the first trial |
| `onBlockBegin` | `Block` | When the first trial in a block begins | Set block-level stimuli or instructions |
| `onTrialBegin` | `Trial` | After trial state, settings and trackers are initialized | Present the stimulus using `trial.settings` |
| `onTrialEnd` | `Trial` | After the trial result is finalized and tracker data is queued | Record feedback or prepare the next trial |
| `onBlockEnd` | `Block` | When the last trial in a block ends | Advance a block counter or show a break |
| `preSessionEnd` | `Session` | During `Session.End`, before final session data is written and handlers are cleaned up | Compute summaries or save final custom data |
| `onSessionEnd` | `Session` | After handlers have completed cleanup and final data writes | Quit or move to a results scene; do not start new data operations |

The normal order for a single-block experiment is:

```text
onSessionBegin
  onBlockBegin
    onTrialBegin → onTrialEnd
    onTrialBegin → onTrialEnd
  onBlockEnd
preSessionEnd
onSessionEnd
```

`Session.Begin` does not create trials. Create blocks before calling `BeginNextTrial` (usually from `onSessionBegin`). `Trial.End` invokes `onTrialEnd` even when the session is ending, so check `session.isEnding` when an end listener should only run during normal trial progression. Use `BeginNextTrialSafe()` when a listener may run after the final trial.

```csharp
using UnityEngine;
using UXF;

public sealed class TrialFlow : MonoBehaviour
{
    [SerializeField] private Session session;
    [SerializeField] private int response;

    public void BuildAndStart(Session startedSession)
    {
        startedSession.CreateBlock(10);
        startedSession.BeginNextTrial();
    }

    public void ShowStimulus(Trial trial)
    {
        Debug.Log($"Trial {trial.number}: {trial.settings.GetString(\"condition\", \"default\")}");
    }

    public void RecordResponseAndAdvance(Trial trial)
    {
        trial.result["response"] = response;
        trial.End();
        session.BeginNextTrialSafe();
    }
}
```

Do not call `Application.Quit` from `preSessionEnd`: queued tracker and handler work may not have finished. `onSessionEnd` is the safe lifecycle event for quitting, and code there should treat the session as read-only.

The diagram below shows how a user would typically integrate UXF into their experiment. Get started by reading some of the articles in the sidebar.

[[/images/diagrams/architecture_drawio.png|Integration of the UXF framework]]
