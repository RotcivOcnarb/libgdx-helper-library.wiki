# Introduction

This library is a collection of helper functions that makes programming in LibGDX faster and more visual.

It works based on Tiled to run and design scenes (or States, as they are called here), but it isn't required.

It is highly recommended that you have minimum knowledge of LibGDX before starting to use this library.

# Setting up the project

Simply clone this repository, and import in eclipse as a Gradle project (File > Import > Existing Gradle project).

# Structure

The first thing you can notice is that there are a LOT of classes, but they are simply wrapers of already existing classes that makes thing be written faster (1 line of code instead of 3 billion)

![](https://i.imgur.com/PBQ5QsV.png)

You see that "test" package over there? You can delete it completely, this is just an example and its not supposed to influence the library classes (or you may want to look at it for some example usage of the library)

For now, the only important Class is the ```StateOne``` class inside the states package

It has a few things there, because i am currently still working on the project, and i have made some games to test the functionalities, but the "Empty" class should be something like this:

***


```java

package com.mygdx.game.states;

import java.util.ArrayList;
import com.badlogic.gdx.graphics.g2d.SpriteBatch;
import com.badlogic.gdx.math.Vector2;

public class StateOne extends State{
	
	public StateOne(StateManager manager) {
		super(manager);
	}
	
	public void create() {
		
	}	
	
	public void render(SpriteBatch sb) {
		
	}

	public void update(float delta) {		
	
	}

	public void dispose() {
		
	}

}

```

Now we can work on things.

The first thing you may want to enable is Physics (if you want a physics scene), you can do this on the ```create``` method with: 
```java
enablePhysics(new StateOneListener(this));
```

The parameter passed is a class with ```EmptyContact``` class inherited, and it works like a ```ContactListener```, but with a few upgrades. For now lets put this aside (StateOneListener is already setup to work properly). The thing is for each State you create that has physics enabled, it must be paired with a EmptyContact class that handles collision (it is highly recommended that you keep those classes **SEPARATED** for organization purposes).

You can also set the Gravity with
```java
setGravity(Vector2 gravity);
```

The next thing you may want to do is connect the State with a TiledMap file, and that is also simple! Simply put on the create method: 
```java
setTmxMap(String mapPath, float scale);
```

The map path is relative to the "assets" folder in the project, and the scale is how big do you want the map to be (without needing to scale EVERY single object in the map).

When creating the TiledMap file, ALWAYS put a fixed size map (do not put Infinite map). Or it won't work.

So lets create an empty TiledMap file and put it inside ```assets/maps/test.tmx```, and after that, load into the State

[WORK IN PROGRESS]