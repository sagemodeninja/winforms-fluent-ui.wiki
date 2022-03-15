### Definition
Progress Ring is a control that visualizes the progress of an operation.\
It takes a shape of a ring that closes its arc based on the completeness of an operation.

![image](https://user-images.githubusercontent.com/65901995/158396972-e9e2192e-0c51-42c0-aefa-615e806bf3c6.png)

### Visual Representations
This control has two visual representations:
<table>
<tr>
<td>Indeterminate</td>
<td>Shows that a task is ongoing, but blocks user interaction.</td>
</tr>
<tr>
<td>Determinate</td>
<td>Shows how much progress has been made on a known amount of work.</td>
</tr>
</table>

Switch between representations by setting this control's `IsIndeterminate` property to either true or false.
```csharp 
var progressRing = new ProgressRing();
progressRing.IsIndeterminate = true;
```

### Progress
Use the `MaxValue` and `Value` property of this control to represent progress.

```csharp 
var progressRing = new ProgressRing();
progressRing.IsIndeterminate = false;
progressRing.MaxValue = 100;
progressRing.Value = 75;
```
![image](https://user-images.githubusercontent.com/65901995/158401785-c0a045f1-c2bc-42db-a3c9-cbe52c5bf724.png)
