## Class Journal
| Python Method / Property | Corresponding Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | Journal.ByString | Journal |
| BlockCount | Journal.BlockCount | Integer |
| Branch | Journal.RevitBranch | String |
| Build | Journal.RevitBuild | String |
| GetLinesByBlock() | Journal.GetLinesByBlock | JournalLine[]..[] |
| GetLinesByBlocks() | Journal.GetLinesByBlock | JournalLine[]..[] |
| GetLinesByType() | Journal.GetLinesByType | JournalLine[]..[] |
| GetLinesByTypes() | Journal.GetLinesByType | JournalLine[]..[] |
| IsInPlaybackMode | Journal.IsInPlaybackMode | Boolean |
| LineCount | Journal.LineCount | Integer |
| Lines | Journal.Lines | JournalLine[]..[] |
| Path | Journal.Path | String |
| PlaybackInterrupted | Journal.PlaybackInterrupted | Boolean |
| ProcessingTime | Journal.ProcessingTime | TimeSpan |
| SessionTermintedProperly | SessionTermintedProperly | Boolean |
| SessionTime | Journal.SessionTime | TimeSpan |
| StartupTime | Journal.StartupTime | TimeSpan |
| User | Journal.User | String |
| Version | Journal.RevitVersion | Integer |

## Class JournalLine
| Python Method / Property | Corresponding Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | - |
| Block | JournalLine.Block | Integer |
| Number | JournalLine.Number | Integer |
| RawText | Journal.RawText | String |
| Type | Journal.Type | String |

### Subclass AddinEvent
| Python Method / Property | Corresponding Dynamo Node | Data Type |
| --- | --- | --- |
| \_\_init\_\_() | - | - |
| MessageText | JournalAddinEvent.Text | String |