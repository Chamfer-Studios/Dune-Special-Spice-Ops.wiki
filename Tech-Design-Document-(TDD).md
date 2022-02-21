# Tech design document

**Game**<br>
**Chamfer Studios**<br>
**2/19/2022**<br>
**TDD v0.1**<br>

# Index

- [Tech design document](#tech-design-document)
- [Index](#index)
- [Introduction](#introduction)
- [Technical Goals](#technical-goals)
- [Technical Risks and Alternatives](#technical-risks-and-alternatives)
- [External Tools to Develop](#external-tools-to-develop)
- [Code Style C++ Guidelines](#code-style-c-guidelines)
  - [Just-a-Glance Guideline](#just-a-glance-guideline)
  - [1. Naming Conventions](#1-naming-conventions)
  - [2. Variables](#2-variables)
  - [3. Loops](#3-loops)
  - [4. Conditionals](#4-conditionals)
  - [5. Classes and Structs](#5-classes-and-structs)
  - [6. XML](#6-xml)
  - [7. JSON](#7-json)
  - [8. Files and Directories Naming Conventions](#8-files-and-directories-naming-conventions)
- [Version Control Conventions](#version-control-conventions)
  - [Commits](#commits)
  - [Branches](#branches)
  - [Pull Requests](#pull-requests)
  - [GitHub Issues](#github-issues)
- [Code Reviews](#code-reviews)
- [Performance Budgets](#performance-budgets)
- [Hardware and Software Requirements](#hardware-and-software-requirements)
- [Data Organization](#data-organization)
  - [Data Layout](#data-layout)
  - [Data Sharing](#data-sharing)
    - [Build Delivery Method](#build-delivery-method)
- [Assets](#assets)
  - [General asset specifications](#general-asset-specifications)
    - [Textures/Sprites](#texturessprites)
    - [3D Models](#3d-models)
    - [Videos](#videos)
    - [Audio](#audio)
    - [Scripting](#scripting)
- [External Libraries](#external-libraries)

---

# Introduction

This is the Tech Design Document for Project III Game, a Real-Time Tactics videogame developed by Chamfer Studios.

This document will allow us to easily face the project. It is written in the pre-production phase of the project and its purpose is to state all the technology-related items, such as conventions, technical requirements and resources, that should be considered in the project at hand. It goes over all the software used, the coding guidelines, the milestones timeline and technical goals and risks of the game, among other technical aspects. The length of this document may vary. The TDD will be continuously updated throughout the development process.

It is important to create a TDD at the beginning of the development process so that if, in the future, a complication arises the team knows what steps to follow to solve it. Also, when new members join the team, they have a guide of how the project is being developed. Having this set of “rules” for the project also helps all team members to work in the same direction instead of everyone following its own guidelines and conventions.

The game is developed unique and exclusively for PC. The project will be developed using C#.

# Technical Goals

An idea on what are the goals of the game. If there are any innovative technical aspect that has never been done before or if there is an experimental mechanic, they will be explained in this section.

- 3D view: The game levels will be built with 3D models.
- Multiple characters are controlled individually, each one with unique skills.
- Item system for in-game usage or customization.
- UI system for a successful experience. It will include a minimap.
- Immersive audio system with a general sound and specific game object sounds. Multiple track playing and fx.
- Command Issuing.
- 3D pathfinding
- AI for the enemies. Featuring Finite State Machines

# Technical Risks and Alternatives

The technical risks of a game are all the difficulties and complications that the team may encounter while developing it. Most of these risks should be followed by a solution or alternative. This gives a feeling of control to the team, especially if one of the stated risks with the solution arises.

- Pathfinding in a non-title based game.
- AI implementation, more specifically the vision of the enemies on corners.

# External Tools to Develop

- Coding: Visual Studio 2019.
- Art and design: Maya, Adobe Photoshop 2020, Paint, Substance Suite, Blender, 3Ds Max, Mixamo, Ableton
- Task management: HacknPlan.
- Project sharing and management: Google Drive, Discord.
- Version Controlling: Git/Github

# Code Style C++ Guidelines

## Just-a-Glance Guideline

This table lists some main coding conventions rules the team will follow when developing the project.<br>
More specific questions and extended explanations will be written below.

| Code element     |           Convention           | Example                                                 |
| ---------------- | :----------------------------: | ------------------------------------------------------- |
| Macros           |            ALL_CAPS            | `#define MIN(a,b) (((a)<(b))?(a):(b))`                  |
| Defines          |            ALL_CAPS            | `#define PLATFORM_DESKTOP`                              |
| Constants        |           lowerCase            | `const int maxValue = 8`                                |
| Struct           |           TitleCase            | `struct Texture2D`                                      |
| Struct members   |           lowerCase            | `texture.id`                                            |
| Enum             |           TitleCase            | `TextureFormat`                                         |
| Enum members     |            ALL_CAPS            | `UNCOMPRESSED_R8G8B8`                                   |
| Functions        |  TitleCase or prefixTitleCase  | `InitWindow()`                                          |
| Variables        |           lowerCase            | `screenWidth`                                           |
| Local variables  |           lowerCase            | `playerPosition`                                        |
| Global variables |           lowerCase            | `fullscreen`                                            |
| Operators        |         value1\*value2         | `int product = value*6;`                                |
| Operators        |         value1/value2          | `int division = value/4;`                               |
| Operators        |        value1 + value2         | `int sum = value + 10;`                                 |
| Operators        |        value1 - value2         | `int res = value - 5;`                                  |
| Pointers         |        MyType\* pointer        | `Texture2D* array;`                                     |
| float values     |          always x.xf           | `float value = 10.0f`                                   |
| Ternary Operator | (condition)? result1 : result2 | `printf("Value is 0: %s", (value == 0)? "yes" : "no");` |

The curly braces need to be in Aliman style.

```c
int main(int argc, char *argv[])
{
    ...
    while (x == y)
    {
        something();
        somethingelse();

        if (some_error)
            do_correct(); // In K&R a single-statement block does not have braces.
        else
            continue_as_usual();
    }

    finalthing();
    ...
}
```

When proposing new functions, please try to use a clear naming for function-name and functions-parameters, in case of doubt, open an issue for discussion.

## 1. Naming Conventions

- All names should be written in English.
- Use Get/Set to get or set variables, do not use synonyms.
- Names must never have dual meaning, to ensure all concepts are represented uniquely.

**Variables**: must be in camel case, starting with lower case.

- Single name:

```
speed
```

- Compound name:

```
cameraShake
```

- Temporal variables (only used in a few lines of code) should have short names, whilst long-term variables (used multiple times along the code) can have long names.
- Temporal variable:

```
m
```

- Long-term variable:

```
cameraShake
```

- Generic variables: should have the same name as their type.

```
void SetState(PlayerState* playerState)
```

**Enums**: Must be all uppercase using underscore to separate words and singular.

```
PLAYER_STATE_MACHINE
```

- Enums items: must start with the name of the enum, followed by the name of the item. The name of the item must be in uppercase.

```
STATE_IDLE
```

```
STATE_TURN_RIGHT
```

- If the name of the enum is long and composed, the elements can start with a shortening of the enum, followed by the name of the item. The name of the item must be in uppercase.

```
PSM_IDLE
```

```
PSM_TURN_RIGHT
```

- When creating a variable of the type enum, call it as the enum.

```
PLAYER_STATE playerState;
```

- When referring to an enum item, simply write its name.

```
playerState = PLAYER_STATE_IDLE`
```

**Constants**: Must be all uppercase using underscore to separate words.

- Also applies to define variables

```
MOVEMENT_SPEED
```

**Functions and methods**:

- Must be a short explanation of what the function or method does and must be written in mixed cade starting with uppercase

```
LoadMap()
```

- Keep in mind the object the function or method is referred to is implicit and should be avoided in the function or method.

```
player.GetState();
```

- Names representing a collection of numbers must be in plural

```
int values[];
```

- Bool variables should use a prefix

```
bool isSet, isVisible, isOpen;
```

File content must be kept within 160 columns. If you need more columns split the code into 2 or more lines. Keep it easy to read.

- You can break:
  - After a comma
  - After an operator
    Align the new line with the beginning of the expression on the previous line.

```
for (int table = 0; table < nTables;
     table += tableStep) {
```

```
if ((c1.type == COLLIDER_ARROW && c2.type == COLLIDER_IMP) ||
    (c1.type == COLLIDER_ARROW && c2.type == COLLIDER_IMP))
```

**Includes**:

- Should be grouped by their hierarchical position in the system with low levels files first. Leave an empty line between groups of include statements.

```
#include <iostream>

#include "SDL\include\SDL_rect.h"

#include “map.h”
#include “player.h”
```

**Iterator variables**:

- If the variable is a number, use i, (and j, k for nested loops):

```
for (int i = 0; i < points; ++i)
```

```
for (int j = 0; j < points; ++j)
```

- Else, use the standard naming convention:

```
for (pugi::node animationsNode = node.child(“animation”); animationsNode;
     animationsNode.next_sibling(“animation”))
```

**Number variables**:

- If iterators, increase/decrease them using ++variable/--variable.

```
++i
```

- Else, increase/decrease them using variable++/variable--.

```
speed++
```

**Whitespace**:

- Use space to improve readability. Add space between operators and operands, commas, semicolons, and colons. Add space on the outside of parentheses and brackets.

```
a = (b + c) * d
```

```
while (true)
```

```
doSomething(a, b, c, d)
```

```
for (i = 0; i < 10; i++)
```

- Same applies to functions/methods and initialization of variables

```
App->render->DrawQuad({ 1000, 10, 3, 13 }, 255, 255, 255, 255);
```

```
SDL_Rect rect{ 1, 1, 1, 1 }
```

```
GetProperty("Draw", false)
```

**Parentheses**:

- In compound arithmetic expressions add parentheses, even if they don’t change the order of operations.

```
a = (b * c) + (d / e) - (f % g)
```

- In Boolean expressions, you should add parentheses around sub-expressions.

```
if ((x + (2 * y) > z) || (p < q))
```

**Between Lines**:

- Add one blank line between each logical block of code.

```
Matrix4x4 matrix = new Matrix4x4();

double cosAngle = Math.cos(angle);
double sinAngle = Math.sin(angle);

matrix.setElement(1, 1, cosAngle);
matrix.setElement(1, 2, sinAngle);
matrix.setElement(2, 1, -sinAngle);
matrix.setElement(2, 2, cosAngle);

multiply(matrix);
```

**Comments**:

- Put a descriptive comment before a logical block of code. Use // comments rather than /_ ... _/ comments.

```
// do X
...
```

- In variables comments use // in the same line.

```
int player //Player x coordinate
```

## 2. Variables

- Never use magic numbers!

```
speed = MAX_SPEED
```

```
speed = maxSpeed
```

- If there is more than one variable of the same type, declare them in the same line.

```
int i, j, k, l
```

- After its declaration, always initialize them.
  - Pointers must be initialized with default nullptr (over NULL).

```
char* name = nullptr
```

- Floating numbers must be initialized with default 0.0f.

```
float speed = 0.0f
```

- Integer and unsigned integer numbers must be initialized with default 0.

```
int childs = 0
```

- Booleans must be initialized with true or false.

```
bool isChild = true
```

- Minimize the use of global variables.

**Pointers and references**:

- should have their reference symbol next to the type rather than to the name.

```
char* name = nullptr`
```

**Classes**:

- It is preferred to use private (or protected) variables and access functions instead of public variables, which violate the encapsulation concept (hiding information).

**Structs**:

- It is preferred to use global variables.

## 3. Loops

- do-while loops can be avoided.
- Only use breaks and continue if they give higher readability.

**Infinite loops**:

- Use the while(true) form

```
while (true)
```

## 4. Conditionals

- If: when using ifs avoid the use of operators whenever possible.

```
if (isOpen) {}
```

```
if (!isOpen) {}
```

- The conditional should be put on a separate line.

```
if (isOpen)
	Close()
```

- When working with booleans, put their true form in the if-part and leave the negative one for the else-part.

```
if (isOpen)
	Close()
else
	Open()
```

- If there is only one sentence after the if-else statement, don’t use brackets.

```
if (isOpen)
	Close()
else
	Open()
```

```
if (isHit)
{
	speed--;
	ApplySpeed();
}

if (isHit) {}
else if (!isHit) {}
```

## 5. Classes and Structs

Use a struct when the class is essentially a data structure.

- Class elements must be written in this order

```
Class SomeClass
{
public:
	constructors and destructors

	public functions and methods

private:
	private functions and methods

public:
	public variables

private:
        private variables
};
```

## 6. XML

- Booleans: must be 0 or 1.

<fullscreen value=“0”/>
<fullscreen value=“false”/>

- XML data structure

Animations:

```
<animations>
	<idle speed=“10” loop=“1”>
		<frame x=“1” y=“454” w=“48” h=“48”/>
		<frame x=“50” y=“454” w=“48” h=“48”/>
	</idle>
</animations>
```

Map types:

```
<map type="0">
	<rooms>
		<room type="0" y="0" x="0">
			<doors>
				<door direction="0"/>
				<door direction="1"/>
				<door direction="2"/>
			</doors>
		</room>

		<room type="1" y="0" x="0">
			<doors>
				<door direction="0"/>
			</doors>
		</room>

		<room type="0" y="0" x="0">
			<doors>
				<door direction="0"/>
				<door direction="1"/>
				<door direction="2"/>
				<door direction="3"/>
			</doors>
		</room>
	</rooms>
</map>

```

## 7. JSON

For the JSON files we will format them in the following convention:

- Format JSON files to be human-readable.
- Use a tab for indentation or 4 spaces.
- Use one space after the name-separator (:)
- Follow the formal JSON conventions. Wrap strings in double (not single) quotes. Numbers and other data types without quotes.
- Sample files may have their keys ordered if that makes the file easier to understand. Automatic reformatting tools preserve the order of keys.

```
{
 "Engine": {
   "Authors": "Alejandro Avila & Bosco Barber",
   "Organization": "Ko-Fi Studios",
   "Title": "Ko-Fi Engine",
   "MaxFPS": 60
 },
 "Window": {
   "Width": 1024,
   "Height": 768,
   "Scale": 1,
   "Fullscreen": false,
   "FullscreenDesktop": false,
   "Resizable": true,
   "Borderless": false,
   "Title": "Ko-Fi Engine",
   "Icon": "Assets/Icons/icon.bmp"
 },
 "Renderer3D": {
   "Vsync": true
 },
 "Camera": null,
 "Input": null,
 "Editor": null,
 "SceneManager": null,
 "ModelLoader": null,
 "ViewportFrameBuffer": null
}

```

## 8. Files and Directories Naming Conventions

- Directories are named using `TitleCase` : `Assets/Audio/Music`

- Files are named using `snake_case`: `main_title.png`

_NOTE: Spaces and special characters are avoided in the files/dir naming_

# Version Control Conventions

## Commits

A commit should have changes of the same topic. Even if we have changed multiple files that contain different topics, instead of committing all files, we must group changes into topics and then do the required commits of the needed files.
It is advisable to commit often so that we have more control over what has been committed in case we need to revert changes.
**DO NOT COMMIT HALF-DONE WORK** or work that doesn’t compile. Even though we have a QA member and CD/CI processes, always check that the code compiles.
Good commit messages and bodies are a must, the bodies must be under 80 words.

## Branches

During all the development we will use branches in order to keep the code separated and handle possible conflicts. The branch structure used in the project will be(in order of importance):

- Master Branch: used only for release states of the project.
- Development Branch: Main branch during development all completed features will go here. When the project is ready to be released the development branch content will go to the master branch.
- Feature Branches: Here we can have as many branches as needed. One for each feature we are working on. This is where developers should be working 99% of the time. Each member of the team will code its feature here and then we will merge it with the development branch.

## Pull Requests

We won’t push, merge or rebase directly to the development or master branch. We will need to do so by using a Pull Request. We will have a member of the team with the role of the revisor (Same as QA) who will ensure that the changes work properly and everything is in order before performing the push, merge or rebase.

## GitHub Issues

We will track bugs, problems and any other type of issue using GitHub Issues, we need to be keeping an eye on this section in order to fix the necessary issue as fast as possible.

# Code Reviews

The main goal of code reviews is that the quality of the code is improving over time. When reviewing a code, while it assures that everything is correct, it also helps to understand the code better. In this section, the conventions (or programs) that the team uses to review code are described.

We will have a member of the team

# Performance Budgets

As with money, a game also has performance limitations. These can go from hardware limitations to software. This performance budget is not perfect, since it can change as the game progresses. Its purpose is to give the developers a general idea of what the game may look/be like at the end of the production. It also helps to get a realistic expectation of the final result.

- Game resolution: 1280x720px@60fps, support for windowed mode and fullscreen<br>
- Maximum memory usage must be under 1 GB (RAM)<br>
- Game SAVE/LOAD state to/from external file<br>
- Keyboard/Gamepad inputs supported<br>
- VSync enabled<br>
- Game installer with custom game icon, executable properties (metadata)<br>
- The game must free all the memory when performing the game loop. **NO MEMORY LEAKS!**<br>

The game is expected to work on any computer with the minimum requirements defined down below. There is no needed external software to run the game, just the operative system.

# Hardware and Software Requirements

**UPC CITM Computers**<br>

| Hardware        | Recommended requirements                | Minimum requirements |
| :-------------- | :-------------------------------------- | :------------------- |
| CPU             | Intel Core i7-2720QM @ 2.2GHz ( 8 CPUs) | Intel Core i3        |
| GPU             | nVidia 4200M                            | Integred             |
| Free RAM        | 100 MB                                  | 100 MB               |
| Free disk space | 200 MB                                  | 200 MB               |
| SO              | Windows 10                              | Windows 10           |

# Data Organization

## Data Layout

Here you can find the folder layout that we will be using on our project. However, minimal changes could be made.
**Work In Progress**

## Data Sharing

The data will be shared using mainly GitHub for everything project-related and Google drive for team internal management.

### Build Delivery Method

We will use Github Actions as our Continuous Integration and Continuous Delivery platform. All our builds will appear on the release section on GitHub as well as on our GitHub Pages.

# Assets

## General asset specifications

### Textures/Sprites

- Format: .png
- Size:Between 512p to 1080p

### 3D Models

- Format: .fbx
- Textures: embedded
- Animations: embedded in .fbx or Collada (.dae)

### Videos

- Format: .mp4
- Resolution: 1280×720
- Codec: H.265/HVEC

### Audio

- FX: .wav
- SoundTrack: .mp3

### Scripting

- Format: .cs
- Language: C#

# External Libraries

**To be determined**
