# Table of Content

- [GameMessage](#gamemessage)
- [Time](#time)
- [SaveGame](#savegame)
- [InputDetection](#inputdetection)
- [MersenneTwisterRandom](#mersennetwisterrandom)

## GameMessage
Contains various helper methods related to displaying messages in-game.

Methods:
- **Broadcast**: Broadcasts a message on the screen.

## Time

Contains various helper methods and events related to the in-game time.

Events:
- **OnMinuteChanged**: Invoked when an in-game minute passes
- **OnHourChanged**: Invoked when an in-game hour passes
- **OnDayChanged**: Invoked when an in-game day passes
- **OnMonthChanged**: Invoked when an in-game month passes
- **OnYearChanged**: Invoked when an in-game year passes
- **OnTimeInitialized**: Invoked once when the time manager is ready to calculate time (on game load/init)

Structs exposed:
- **Time.TimeData**: Contains (year, month, day, hour, minute) properties.

Properties:
- **IsInitialized**: True/False depending if the time manager is ready to calculate time
- **CurrentDateTime**: Returns a TimeData struct with all properties filled in
- **CurrentDate**: Returns a TimeData struct with only (year, month, day) filled in.
- **CurrentDayEnum**: Returns the game's SessionData.WeekDay enum of the current week day
- **CurrentMonthEnum**: Returns the game's SessionData.Month enum of the current month

## SaveGame

Contains various helper methods and events related to the saving and loading the game.

Events:
- **OnBeforeSave**: Invoked before the game is saved
- **OnAfterSave**: Invoked after the game has finished saving
- **OnBeforeLoad**: Invoked before a save is loaded
- **OnAfterLoad**: Invoked after a save is finished loading
- **OnBeforeDelete**: Invoked before a save is deleted
- **OnAfterDelete**: Invoked after a save has been deleted

Methods:
- GetUniqueString(saveFilePath): Returns a unique string (which is the same for the provided path) that can be used to add to your filename.
- GetSavestoreDirectoryPath(assembly): Returns the location path to plugins/YourMod/Savestore where you can store your custom files

## InputDetection

Contains various helper methods and events related to the detecting input from the game.

Events:
- **OnButtonStateChanged**: Invoked when a button is pressed (both down and up states are known)

## MersenneTwisterRandom

Provides a Random implementation of which you can export the full state of the random, and initialize a new random with this state.
This is useful when you need to serialize the random, and later deserialize it into the same random where you want your randomness to remain the same.

It works similar to the .net **Random**, (_Next_, _NextDouble_) methods are available.
> Note: the minValue and maxValue are both always "inclusive".

```csharp
var random = new MersenneTwisterRandom(seed); // if no seed provided uses DateTime.Now.Ticks as seed
var state = random.SaveState(); // Get the save state
random = new MersenneTwisterRandom(state); // Restore a new random with the same state
```