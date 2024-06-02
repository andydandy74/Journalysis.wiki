- <a href="#class-journal">Class Journal</a>
   - <a href="#helpers">Helpers</a>
   - <a href="#class-journalline">Class JournalLine</a>
      - <a href="#subclass-journaladdinevent">Subclass JournalAddinEvent</a>
      - <a href="#subclass-journalapimessage">Subclass JournalAPIMessage</a>
      - <a href="#subclass-journalbasicfileinfo">Subclass JournalBasicFileInfo</a>
      - <a href="#subclass-journalcommand">Subclass JournalCommand</a>
      - <a href="#subclass-journalcomment">Subclass JournalComment</a>
      - <a href="#subclass-journaldata">Subclass JournalData</a>
      - <a href="#subclass-journaldirective">Subclass JournalDirective</a>
      - <a href="#subclass-journalguiresourceusage">Subclass JournalGUIResourceUsage</a>
      - <a href="#subclass-journalkeyboardevent">Subclass JournalKeyboardEvent</a>
      - <a href="#subclass-journalmemorymetrics">Subclass JournalMemoryMetrics</a>
      - <a href="#subclass-journalmisccommand">Subclass JournalMiscCommand</a>
      - <a href="#subclass-journalmouseevent">Subclass JournalMouseEvent</a>
      - <a href="#subclass-journalsysteminformation">Subclass JournalSystemInformation</a>
      - <a href="#subclass-journaltimestamp">Subclass JournalTimeStamp</a>
      - <a href="#subclass-journaluievent">Subclass JournalUIEvent</a>
      - <a href="#subclass-journalworksharingevent">Subclass JournalWorksharingEvent</a>
   - <a href="#class-loadedassembly">Class LoadedAssembly</a>
   - <a href="#class-loadedmodel">Class LoadedModel</a>
      - <a href="#class-loadedmodelevent">Class LoadedModelEvent</a>
   - <a href="#class-recordedexception">Class RecordedException</a>
   - <a href="#paths">Paths</a>
- <a href="#class-keyboardshortcuts">Class KeyboardShortcuts</a>
   - <a href="#class-keyboardshortcutcommand">Class KeyboardShortcutCommand</a>
   - <a href="#paths-1">Paths</a>
- <a href="#class-worksharinglog">Class WorksharingLog</a>
   - <a href="#helpers-1">Helpers</a>
   - <a href="#class-worksharingsession">Class WorksharingSession</a>
      - <a href="#class-loadedlink">Class LoadedLink</a>
      - <a href="#class-syncevent">Class SyncEvent</a>
      - <a href="#class-worksharingevent">Class WorksharingEvent</a>

## Class Journal
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | Journal.ByPath | <a href="#class-journal">Journal</a> |
| ContainsAPIErrors() | Journal.ContainsAPIErrors | Boolean |
| ContainsExceptions() | Journal.ContainsExceptions | Boolean |
| GetDate() | Journal.Date | DateTime |
| GetDateTimeByBlock() | Journal.DateTimeByBlock | DateTime |
| GetDateTimeByBlocks() | Journal.DateTimeByBlock | DateTime[] |
| GetExceptions() | Journal.Exceptions | <a href="#class-recordedexception">RecordedException[]</a> |
| GetFirstLines() | Journal.FirstLines | <a href="#class-journalline">JournalLine[]</a> |
| GetLastLines() | Journal.LastLines | <a href="#class-journalline">JournalLine[]</a> |
| GetLinesByBlock() | Journal.LinesByBlock | <a href="#class-journalline">JournalLine[]</a> |
| GetLinesByBlocks() | Journal.LinesByBlock | <a href="#class-journalline">JournalLine[]</a> |
| GetLinesByDateTime() | Journal.LinesByDateTime | <a href="#class-journalline">JournalLine[]</a> |
| GetLinesByType() | Journal.LinesByType | <a href="#class-journalline">JournalLine[]</a> |
| GetLinesByTypeAndProperty() | Journal.LinesByTypeAndProperty | <a href="#class-journalline">JournalLine[]</a> |
| GetLinesByTypes() | Journal.LinesByType | <a href="#class-journalline">JournalLine[]</a> |
| GetLoadedAssemblies() | Journal.LoadedAssemblies | <a href="#class-loadedassembly">LoadedAssembly[]</a> |
| GetMaxRAMPeak() | Journal.MaxRAMPeak | Integer |
| GetMaxVMPeak() | Journal.MaxRAMPeak | Integer |
| GetMinRAMAvailable() | Journal.MinRAMAvailable | Integer |
| GetMinVMAvailable() | Journal.MinVMAvailable | Integer |
| GetSessionTime() | Journal.SessionTime | TimeSpan |
| GetStartupTime() | Journal.StartupTime | TimeSpan |
| IsInPlaybackMode() | Journal.IsInPlaybackMode | Boolean |
| StripComments() | Journal.StripComments | String |
| WasPlaybackInterrupted() | Journal.PlaybackInterrupted | Boolean |
| WasSessionTerminatedProperly() | Journal.SessionTerminatedProperly | Boolean |
| BlockCount | Journal.BlockCount | Integer |
| Branch | Journal.RevitBranch | String |
| Build | Journal.RevitBuild | String |
| LineCount | Journal.LineCount | Integer |
| Lines | Journal.Lines | <a href="#class-journalline">JournalLine[]</a> |
| Machine | Journal.Machine | String |
| OSVersion | Journal.OSVersion | String |
| Path | Journal.Path | String |
| ProcessingTime | Journal.ProcessingTime | TimeSpan |
| User | Journal.User | String |
| Version | Journal.RevitVersion | Integer |
| - | Journal.LoadedModels | <a href="#class-loadedmodel">LoadedModel[]</a> |

### Helpers
| Dynamo Node | Data Type |
| --- | --- |
| Helpers.AllJournalAPIMessageTypes | String[] |
| Helpers.AllJournalCommandTypes | String[] |
| Helpers.AllJournalLineTypes | String[] |
| Helpers.AllJournalMouseEventTypes | String[] |
| Helpers.AllJournalTimeStampTypes | String[] |
| Helpers.AllJournalUIEventTypes | String[] |
| Helpers.AllLoadedModelEventTypes | String[] |

### Class JournalLine
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | <a href="#class-journalline">JournalLine</a> |
| AllNext() | JournalLine.AllNext | <a href="#class-journalline">JournalLine[]</a> |
| AllNextOfType() | JournalLine.AllNextOfType | <a href="#class-journalline">JournalLine[]</a> |
| AllNextOfTypeAndProperty() | JournalLine.AllNextOfTypeAndProperty | <a href="#class-journalline">JournalLine[]</a> |
| AllPrevious() | JournalLine.AllPrevious | <a href="#class-journalline">JournalLine[]</a> |
| AllPreviousOfType() | JournalLine.AllPreviousOfType | <a href="#class-journalline">JournalLine[]</a> |
| AllPreviousOfTypeAndProperty() | JournalLine.AllPreviousOfTypeAndProperty | <a href="#class-journalline">JournalLine[]</a> |
| GetDateTimeOfBlock() | JournalLine.GetDateTimeOfBlock | DateTime |
| Next() | JournalLine.Next | <a href="#class-journalline">JournalLine</a> |
| NextOfType() | JournalLine.NextOfType | <a href="#class-journalline">JournalLine</a> |
| NextOfTypeAndProperty() | JournalLine.NextOfTypeAndProperty | <a href="#class-journalline">JournalLine</a> |
| Previous() | JournalLine.Previous | <a href="#class-journalline">JournalLine</a> |
| PreviousOfType() | JournalLine.PreviousOfType | <a href="#class-journalline">JournalLine</a> |
| PreviousOfTypeAndProperty() | JournalLine.PreviousOfTypeAndProperty | <a href="#class-journalline">JournalLine</a> |
| Block | JournalLine.Block | Integer |
| Journal | - | <a href="#class-journal">Journal</a> |
| Number | JournalLine.Number | Integer |
| RawText | Journal.RawText | String |
| Type | Journal.Type | String |

#### Subclass JournalAddinEvent
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| MessageText | JournalAddinEvent.Text | String |

#### Subclass JournalAPIMessage
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property |  Dynamo Node | Data Type |
| --- | --- | --- |
| IsError | JournalAPIMessage.IsError | Boolean |
| MessageText | JournalAPIMessage.Text | String |
| MessageType | JournalAPIMessage.Type | String |

#### Subclass JournalBasicFileInfo
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property |  Dynamo Node | Data Type |
| --- | --- | --- |
| CentralModelPath | JournalBasicFileInfo.CentralModelPath | String |
| FileName | JournalBasicFileInfo.FileName | String |
| LastSavePath | JournalBasicFileInfo.LastSavePath | String |
| Locale | JournalBasicFileInfo.Locale | String |
| Worksharing | JournalBasicFileInfo.Worksharing | String |

#### Subclass JournalCommand
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| CommandDescription | JournalCommand.Description | String |
| CommandID | JournalCommand.ID | String |
| CommandType | JournalCommand.Type | String |

#### Subclass JournalComment
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

No specific methods or properties

#### Subclass JournalData
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| Key | JournalData.Key | String |
| Values | JournalData.Values | String[] |

#### Subclass JournalDirective
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| Key | JournalDirective.Key | String |
| Values | JournalDirective.Values | String[] |

#### Subclass JournalGUIResourceUsage
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| Available | JournalGUIResourceUsage.Available | Integer |
| Used | JournalGUIResourceUsage.Used | Integer |
| User | JournalGUIResourceUsage.Used | Integer |

#### Subclass JournalKeyboardEvent
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| Key | JournalKeyboardEvent.Key | String |

#### Subclass JournalMemoryMetrics
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| RAMAvailable | JournalMemoryMetrics.RAMAvailable | Integer |
| RAMPeak | JournalMemoryMetrics.RAMPeak | Integer |
| RAMUsed | JournalMemoryMetrics.RAMUsed | Integer |
| VMAvailable | JournalMemoryMetrics.VMAvailable | Integer |
| VMPeak | JournalMemoryMetrics.VMPeak | Integer |
| VMUsed | JournalMemoryMetrics.VMUsed | Integer |

#### Subclass JournalMiscCommand
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

No specific methods or properties

#### Subclass JournalMouseEvent
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| Data | JournalMouseEvent.Data | Integer[] |
| MouseEventType | JournalMouseEvent.Type | String |

#### Subclass JournalSystemInformation
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| ItemNumber | JournalSystemInformation.Item | Integer |
| Key | JournalSystemInformation.Key | String |
| SystemInformationType | JournalSystemInformation.Type | String |
| Value | JournalSystemInformation.Value | String |

#### Subclass JournalTimeStamp
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| DateTime | JournalTimeStamp.DateTime | DateTime |
| DebugInfoType | JournalTimeStamp.DebugInfoType | String |
| Description | JournalTimeStamp.Description | String |
| TimeStampType | JournalTimeStamp.Type | String |

#### Subclass JournalUIEvent
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| Data | JournalUIEvent.Data | String[] |
| UIEventType | JournalUIEvent.Type | String |

#### Subclass JournalWorksharingEvent
_(Inherits from <a href="#class-journalline">JournalLine</a>)_

| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| DateTime | JournalWorksharingEvent.DateTime | DateTime |
| SessionID | JournalWorksharingEvent.SessionID | String |
| Text | JournalWorksharingEvent.Text | String |

### Class LoadedAssembly
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | <a href="#class-loadedassembly">LoadedAssembly</a> |
| Class | LoadedAssembly.Class | String |
| Events | LoadedAssembly.Events | <a href="#class-journalline">JournalLine[]</a> |
| FileName | LoadedAssembly.FileName | String |
| GUID | LoadedAssembly.GUID | String |
| Name | LoadedAssembly.Name | String |
| Path | LoadedAssembly.Path | String |
| Vendor | LoadedAssembly.Vendor | String |

### Class LoadedModel
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | <a href="#class-loadedmodel">LoadedModel</a> |
| GetVersion() | LoadedModel.Version | String |
| GetVersionHistory() | LoadedModel.VersionHistory | String[] |
| NormalizePath() | - | String |
| Events | LoadedModel.Events | <a href="#class-loadedmodelevent">LoadedModelEvent[]</a> |
| Journal | - | <a href="#class-journal">Journal</a> |
| Path | LoadedModel.Path | String |

#### Class LoadedModelEvent
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | <a href="#class-loadedmodelevent">LoadedModelEvent</a> |
| DateTime | LoadedModelEvent.DateTime | DateTime |
| JournalLine | LoadedModelEvent.JournalLine | <a href="#class-journalline">JournalLine</a> |
| Type | LoadedModelEvent.Type | String |

#### Class RecordedException
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | <a href="#class-recordedexception">RecordedException</a> |
| AppGUID | RecordedException.AppGUID | String |
| AppName | RecordedException.AppName | String |
| Event | RecordedException.Event | String |
| JournalLine | LoadedModelEvent.JournalLine | <a href="#class-journalline">JournalLine</a> |
| Message | RecordedException.Message | String |
| StackTrace | RecordedException.StackTrace | String |
| Type | RecordedException.Type | String |

### Paths
| Dynamo Node | Data Type |
| --- | --- |
| Paths.AllJournalDirectories | String[] |
| Paths.JournalDirectoryByVersion | String |

## Class KeyboardShortcuts
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | KeyboardShortcuts.ByPath | <a href="#class-keyboardshortcuts">KeyboardShortcuts</a> |
| GetCommandbyId() | KeyboardShortcuts.CommandByID | <a href="#class-keyboardshortcutcommand">KeyboardShortcutCommand</a> |
| GetCommandsWithShortcuts() | KeyboardShortcuts.CommandsWithShortcuts | <a href="#class-keyboardshortcutcommand">KeyboardShortcutCommand[]</a> |
| CommandCount| KeyboardShortcuts.CommandCount | Integer |
| CommandCountWithShortcuts| KeyboardShortcuts.CommandCountWithShortcuts | Integer |
| Commands | KeyboardShortcuts.Commands | <a href="#class-keyboardshortcutcommand">KeyboardShortcutCommand[]</a> |

### Class KeyboardShortcutCommand
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | <a href="#class-keyboardshortcutcommand">KeyboardShortcutCommand</a> |
| HasPaths | KeyboardShortCommand.HasPaths | Boolean |
| HasShortcuts | KeyboardShortCommand.HasShortcuts | Boolean |
| ID | KeyboardShortCommand.ID | String |
| Name | KeyboardShortCommand.Name | String |
| Paths | KeyboardShortCommand.Paths | String[] |
| Shortcuts | KeyboardShortCommand.Shortcuts | String[] |

### Paths
| Dynamo Node | Data Type |
| --- | --- |
| Paths.AllKeyboardShortcutFiles | String[] |
| Paths.KeyboardShortcutsFileByVersion | String |

## Class WorksharingLog
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | WorksharingLog.ByString | <a href="#class-worksharinglog">WorksharingLog</a> |
| AllSessionsUseSameBuild() | WorksharingLog.AllSessionsUseSameBuild | Boolean |
| GetSessionByID() | WorksharingLog.SessionByID | <a href="#class-worksharingsession">WorksharingSession</a> |
| ProcessingTime | WorksharingLog.ProcessingTime | TimeSpan |
| SessionCount | WorksharingLog.SessionCount | Integer |
| Sessions | WorksharingLog.Sessions | <a href="#class-worksharingsession">WorksharingSession[]</a> |
| Version | WorksharingLog.Version | String |

### Helpers
| Dynamo Node | Data Type |
| --- | --- |
| Helpers.FindSyncEventOverlaps | SyncEvents[] |

### Class WorksharingSession
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | <a href="#class-worksharingsession">WorksharingSession</a> |
| GetLoadDuration() | WorksharingSession.LoadDuration | TimeSpan |
| GetLoadedLinks() | WorksharingSession.LoadedLinks | <a href="#class-loadedlink">LoadedLink[]</a> |
| GetSessionType() | WorksharingSession.Type | String |
| GetSyncEvents() | WorksharingSession.SyncEvents | <a href="#class-syncevent">SyncEvent[]</a> |
| HasLoadedWithLinks() | WorksharingSession.HasLoadedWithLinks | Boolean |
| WasTerminatedProperly() | WorksharingSession.WasTerminatedProperly | Boolean |
| Central | WorksharingSession.Central | String |
| Date | WorksharingSession.Date | DateTime |
| Duration | WorksharingSession.Duration | TimeSpan |
| End | WorksharingSession.End | DateTime |
| Events | WorksharingSession.Events | <a href="#class-worksharingevent">WorksharingEvent[]</a> |
| HostAddress | WorksharingSession.HostAddress | String |
| HostName | WorksharingSession.HostName | String |
| ID | WorksharingSession.ID | String |
| Journal | WorksharingSession.Journal | String |
| RevitBuild | WorksharingSession.Build | String |
| RevitVersion | WorksharingSession.Version | String |
| ServerAddress | WorksharingSession.ServerAddress | String |
| ServerName | WorksharingSession.ServerName | String |
| Start | WorksharingSession.Start | DateTime |
| User | WorksharingSession.User | String |

#### Class LoadedLink
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | <a href="#class-loadedlink">LoadedLink</a> |
| FileName | LoadedLink.FileName | String |
| FullPath | LoadedLink.FullPath | String |
| LoadDuration | LoadedLink.LoadDuration | TimeSpan |
| LoadEnd | LoadedLink.LoadEnd | DateTime |
| LoadStart | LoadedLink.LoadStart | DateTime |

#### Class SyncEvent
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | <a href="#class-syncevent">SyncEvent</a> |
| Duration | SyncEvent.Duration | TimeSpan |
| End | SyncEvent.End | DateTime |
| ReloadLatestCount | SyncEvent.ReloadLatestCount | Integer |
| Start | SyncEvent.Start | DateTime |
| WasAborted | SyncEvent.WasAborted | Boolean |

#### Class WorksharingEvent
| Python Method / Property | Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | <a href="#class-worksharingevent">WorksharingEvent</a> |
| DateTime | WorksharingEvent.DateTime | DateTime |
| Text | WorksharingEvent.Text | String |