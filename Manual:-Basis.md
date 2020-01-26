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

You should control ```maxReachTime``` field to get proper game end signal.

[Example Starlight Basis code](https://github.com/thiEFcat/TSystem/blob/master/Assets/Plugins/TSystem/Example%20Project/StarlightBasis.cs) will ***really really*** help you at this point.

***To be written***