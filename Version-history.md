- [Journalysis for Dynamo 2.x](#journalysis-for-dynamo-2x)
- [Journalysis for Dynamo 1.x](#journalysis-for-dynamo-1x)

# Journalysis for Dynamo 2.x

## 2.4.0
(not yet released)
- Bugfix: Journal.LoadedAssemblies now working again
- Bugfix: Journal.StartupTime now reports correctly for sessions started by double-clicking a Revit file
- Bugfix: Journal.ByPath now processes JournalDirective lines that contain errors (previously causing the node to fail)
- Bugfix: Journal.ByPath now works more robustly with journals that weren't recorded entirely (i.e. that end in the middle of a line)
- Bugfix: Journal.ByPath now classifies JournalGUIResourceUsage lines correctly again
- Compatibility: Journal.ByPath now classifies JournalSystemInformation lines correctly in Revit 2021+ journals
- Compatibility: Journal.OSVersion now works with Revit 2021+ journals
- Compatibility: Journal.RevitVersion now works with Revit 2022+ journals
- Compatibility: Journal.StartupTime now works with Revit 2022+ journals
- Compatibility: Journal.User now works with Revit 2022+ journals
- Compatibility: JournalCommand.ID now works with Revit 2022+ journals
- Compatibility: JournalComment.Key now works with Revit 2022+ journals
- Compatibility: JournalData.Key now works with Revit 2022+ journals
- Bugfix: KeyboardShortcuts.ByPath now has no issues processing keyboard shortcut files that contain null bytes (contribution by [Deniz Maral](https://github.com/denizmaral))
- Compatibility: WorksharingLog.ByPath now correctly returns WorksharingSession.Central, WorksharingSession.Journal & WorksharingSession.User in Revit 2020+
- Compatibility: WorksharingLog.ByPath now correctly detects Dynamo Version in Revit 2022+
- Bugfix: WorksharingLog.SessionByID now performs correctly again

## 2.3.1
- New node: SyncEvent.WasAborted
- New node: FindSyncEventOverlaps
- Added Revit 2020 compatibility

## 2.3.0
- Migrated from v1.34.0

# Journalysis for Dynamo 1.x

## 1.34.1
- New node: SyncEvent.WasAborted
- New node: FindSyncEventOverlaps

## 1.34.0
- First release