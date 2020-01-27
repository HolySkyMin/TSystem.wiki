# Introduction

This page is to explain how to code your own Basis.

Checking [example Starlight Basis code](https://github.com/thiEFcat/TSystem/blob/master/Assets/Plugins/TSystem/Example%20Project/StarlightBasis.cs) is also recommended to you.

# Step-by-Step

## Inheriting

To code your own basis, first **inherit** ```IngameBasis``` to your Basis class.  
(Don't forget to write ```using TSystem;``` to the namespace declaration!)

**Example:** ```public class YourBasis : IngameBasis {...}```

## Overriding Methods: What Should I Write?

After inheriting ```IngameBasis```, you can override these kind of methods:  
* ```GetNoteTemplate```
* ```GetNoteImage```
* ```CreateNote```
* ```AfterNoteLoading```
* ```AddScore```
* ```AddHoldingScore```

You should know which method does what. Let's go ahead.

### GetNoteTemplate

**Definition:** ```public override GameObject GetNoteTemplate(NoteData data)```

Purpose of this method is **to return a ```GameObject``` type Note template (not instantiated) from the given ```NoteData```.**  

For this, ```IngameBasis``` provides ```noteTemplate``` field, which is an array of ```GameObject```. 

Based on the given data which contains almost every informations of a note, write your code to decide which note template to return.

### GetNoteImage

**Definition:** ```public override Sprite GetNoteImage(NoteData data)```

Purpose of this method is **to return a ```Sprite``` of the note, from the given ```NoteData```.**

For this, ```IngameBasis``` provides two arrays of ```Sprite```, ```noteColorImage``` and ```noteWhiteImage```.  
Also, ```IngameBasis``` has a flag for note coloring (```IsNoteColored```).

Based on the given note data, write your code to decide which sprite to return.

### CreateNote

**Definition:** ```public override void CreateNote(NoteData data)```

Purpose of this method is **to create and add Note object to the game, from the given ```NoteData```.**

```IngameManager``` has ```notes``` field, which is ```List<Note>```. Your objective is to fill ```notes```.  
Based on the given note data, write your code to create and add notes.

It's good to follow such rules while creating notes:

* Valid (Touchable) notes should have positive IDs, while system notes should have negative IDs.
* Apply mirror mode state before instantiating actual note objects.

You should control ```maxReachTime``` field to get proper game end signal, and ```ValidNoteCount``` to get proper combo calculation.

[Example Starlight Basis code](https://github.com/thiEFcat/TSystem/blob/master/Assets/Plugins/TSystem/Example%20Project/StarlightBasis.cs) will ***really really*** help you at this point.

### AfterNoteLoading

**Definition:** ```public override void AfterNoteLoading()```

Purpose of this method is **to call ```CreateTail()``` and/or ```CreateConnector()```, which is the methods of ```Note```.**

```CreateTail()``` creates ```Tail``` object of a note, which is used to connect two Hold or Slide notes.  
```CreateConnector()``` creates ```Connector``` object of a note, which connects two Flick notes.  
You should iterate ```notes``` field of ```IngameBasis``` to call above methods.

You may ask, "Why TSystem does not automatically generate ```Tail``` and ```Connector```?".  
This is because each Basis may have different demands for ```Tail``` and ```Connector```. For example, some Basis may use ```Connector```, while others do not.

### AddScore

**Definition:** ```public override void AddScore(NoteData data, JudgeType result)```

Purpose of this method is **to add score value to ```JudgeBasis``` from the given data.**

```JudgeType``` is an ```Enum``` which has 7 values: ```NotJudged```, ```Miss```, ```Bad```, ```Nice```, ```Great```, ```Perfect``` and ```Fantastic```.

In ```JudgeBasis``` which is field-accessible via ```judge``` at ```IngameBasis```, there are ```score``` and ```percentage``` values. These values will be sent to the result. ```comboCount``` is also provided by ```judge```.

So, you should calculate score and percentage based on the given data with these values.