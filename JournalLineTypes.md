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
## JournalAPIMessage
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