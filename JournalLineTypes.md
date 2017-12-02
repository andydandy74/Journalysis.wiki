In order to better evaluate journals files, I have classified the journal data into several ```JournalLineTypes``` which share some common characteristics that are described below:
## JournalAddinEvent
Addins can [store information](http://www.revitapidocs.com/2017/bb189da3-216c-3c59-dff4-cdd63c27d4f1.htm) in a Revit journal, e.g. for future journal playback.

A typical [```JournalAddinEvent```](Class-&-Node-Overview#subclass-journaladdinevent) looks like this:
```
Jrn.AddInEvent "AddInJournaling" , "WpfWindow(_this,Dynamo).WpfButton(0,RunButton).Click()"
```
(This sample line gets recorded when you press the ```Run``` button in Dynamo...)

The ```JournalAddinEvent.Text``` node extracts the relevant portion of such a line, in this example that would be:
```
WpfWindow(_this,Dynamo).WpfButton(0,RunButton).Click()
```
### Use cases
* Identifying when or how often a given addin performed a given action

## JournalAPIMessage
[```JournalAPIMessages```](Class-&-Node-Overview#subclass-journalapimessage) record two types of events: errors and successes.

The ```JournalAPIMessage.Type``` node returns either ```Error``` or ```Success``` and can therefore be used for filtering. 

The ```Journal.ContainsAPIErrors``` node can be used for identifying journals that contain API errors.
### Errors
A typical error looks like this:
```
 ' 3:< API_ERROR {  System.NullReferenceException exception(Object reference not set to an instance of an object.) was thrown from a handler of ViewActivating event. The API event handler was registered by application External Tool (84fae6b4-97fd-4db4-923c-684790d6fe87). Changes made by this handler are going to be discarded. }
```
The ```JournalAPIMessage.Text``` node extracts the relevant portion of such a line, in this example that would be:
```
System.NullReferenceException exception(Object reference not set to an instance of an object.) was thrown from a handler of ViewActivating event. The API event handler was registered by application External Tool (84fae6b4-97fd-4db4-923c-684790d6fe87). Changes made by this handler are going to be discarded.
```
### Success
Successes are usually only recorded during startup and shutdown of Revit. 

Typical successes during startup:
* Registering an external service or server
* Loading an addin
* Registering an event subscription by an addin
* Creating ribbon buttons
* Replacing built-in commands with custom implementations

Typical successes during shutdown:
* Unregistering an event subscription by an addin
* Restoring built-in command implementations

A typical success looks like this:
```
' 0:< API_SUCCESS { Added pushbutton Id: 6404, name: , text: Dynamo 1.3, class: Dynamo.Applications.DynamoRevit, assembly: C:\Program Files\Dynamo\Dynamo Revit\1.3\Revit_2016\DynamoRevitDS.dll } 
```
The ```JournalAPIMessage.Text``` node extracts the relevant portion of such a line, in this example that would be:
```
Added pushbutton Id: 6404, name: , text: Dynamo 1.3, class: Dynamo.Applications.DynamoRevit, assembly: C:\Program Files\Dynamo\Dynamo Revit\1.3\Revit_2016\DynamoRevitDS.dll
```
(This sample line gets recorded when the Dynamo 1.3 button is added to the Revit ribbon.)

### Use cases
* Identify journals that contain API errors
* Extract a list of loaded assemblies (i.e. DLLs)
* Identify which addins subscribe to which Revit events

## JournalCommand
## JournalComment
## JournalData
## JournalDirective
## JournalGUIResourceUsage
## JournalKeyboardEvent
## JournalMemoryMetrics
## JournalMiscCommand
## JournalMouseEvent
## JournalTimeStamp
## JournalUIEvent