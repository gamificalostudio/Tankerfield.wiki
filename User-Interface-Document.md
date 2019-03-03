## Introduction
This UI Document contains all Tankerfield project user interface. All the information necessary for its creation is written and ordered from the technical, design and artistic point of view. All information will be accompanied by flowcharts and wireframes for better understanding and visualization.. This document  is open to minor modifications during development, these modifications will be filtered by the UI manager who will approve and include them.

## General Specifications
>  **General UI Flow**
![](https://raw.githubusercontent.com/gamificalostudio/Tankerfield/master/docs/ui_document/general.jpeg)
>
The previous diagram shows the global flow between all menus, splash screens, etc and how to navigate between them. Scenes like the pause menu are only accessible in-game.

### UI Element Types
All UI elements are identified with a number (id) and a letter (type) in the wireframes. The types are:
* **(p) Panel**,  its main function is to contain other UI elements
* **(s) Slider**,  when you move its thumb change its variable that goes from 0 to 1
* **(b) Button**, responds to click ups and makes the assigned action
* **(i) Image**,  is a simple texture render
* **(l) Label**, is a text render 
* **(t) Table**, like drive, has columns and rows
* **(tp) Text Panel**, a panel that contains a text  
* **(it) Input Text**, the users can write on it
* **(g) Group**, groups several elements

## Menus Performance
### 1. Main Menu
