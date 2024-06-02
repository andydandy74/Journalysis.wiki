## Supported file types
The package enables you to process three types of Revit-related files:
* Journals
* KeyboardShortcuts files
* Worksharing logs

## Basic mechanics
* All nodes are coded in Python and are structured in classes ([documented here](Class-&-node-overview)).
* There is one ```Create``` type node for each of the above file types that builds a queriable object from the data contained in the file. (Typical graphs therefore start with creating such an object from a file)
* Any nodes that retrieve object attributes are classified as ```Query``` nodes. 
* Any nodes that call methods defined in the respective object are classified as ```Actions``` nodes (even though those methods usually do not alter the object and simply perform a query of their own).
* All nodes are designed to operate on singletons as well as 1D lists. For anything else use Dynamo's ```List@Level``` functionality.

## Journals
* Constructor: ```Journal.ByPath``` node
### Relevant classes:
* [Journal](Class-&-node-overview#class-journal)
  * [JournalLine](Class-&-node-overview#class-journalline) (and its subclasses)
  * [LoadedAssembly](Class-&-node-overview#class-loadedassembly)
  * [LoadedModel](Class-&-node-overview#class-loadedmodel)
    * [LoadedModelEvent](Class-&-node-overview#class-loadedmodelevent)
  * [RecordedException](Class-&-node-overview#class-recordedexception)
### Journal blocks
* ```Journals``` are structured into blocks. 
* Each block starts with a ```JournalTimeStamp``` (except block 0). 
* Each ```JournalLine``` knows its block. 
### Journal line types
* ```JournalLines``` are further classified into different types.
* Each type is represented by a separate subclass.
* See [JournalLine types](JournalLine-types) for more details.

## KeyboardShortcuts files
* Constructor: ```KeyboardShortcuts.ByPath``` node
### Relevant classes:
* [KeyboardShortcuts](Class-&-node-overview#class-keyboardshortcuts)
  * [KeyboardShortcutCommand](Class-&-node-overview#class-keyboardshortcutcommand)

## Worksharing logs
* Constructor: ```WorksharingLog.ByPath``` node
### Relevant classes:
* [WorksharingLog](Class-&-node-overview#class-worksharinglog)
  * [WorksharingSession](Class-&-node-overview#class-worksharingsession)
    * [WorksharingEvent](Class-&-node-overview#class-worksharingevent)
    * [SyncEvent](Class-&-node-overview#class-syncevent)
    * [LoadedLink](Class-&-node-overview#class-loadedlink)