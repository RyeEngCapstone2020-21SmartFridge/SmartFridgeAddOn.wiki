# Major Architecture
The 4 major components of the smart fridge architecture are:
1. Cloud Backend
2. Image Recognition service
3. Image Capture System
4. Ui (App, voice control)
![](https://github.com/RyeEngCapstone2020-21SmartFridge/SmartFridgeAddOn/blob/master/MajorArchitecture.png)

## Cloud Backend
### Functional Requirements
Needs to:
* take data from device
* store for app retrieval
* send for tagging
* have endpoints for data retrieval
  * for app and voice
* possibly needs middle-ware between internal and external services to support functionality 
### Service provider
AWS due to team experience and rich feature set to cost ratio.

## Image Recognition service
### Functional Requirements
Recognize contents of image provided
* Single image IN 
* List of contents OUT
### Service provider
Amazon rekognition due to integration with AWS backend.

## Image Capture System
### Functional Requirements
Every time the fridge is closed or every 12h
1. Take image of fridge contents 
2. Send to Cloud Backend
## UI
### Functional Requirements
Has 2 sub components:
1. App
2. Voice control

For App:

* Access what is in my fridge (list)
  * Have sort options
* Is X in my fridge (search)
  * Sub group list
* Get latest image from the fridge
* Hardware configuration options
  * mock ip assignment
  * assign to home

For Voice:

* Access what is in my fridge (list)
* Is X in my fridge (search)
  * Sub group list

Not mvp:
* Recipe configurator for app subset in voice
  * create recipe
  * check if this recipe can be made or ingredients needed
  * Suggest a recipe based on ingredients (List from fewest then alpha) 
  * Favorites at top all the time