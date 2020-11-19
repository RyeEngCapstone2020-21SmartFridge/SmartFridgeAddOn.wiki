# Major Architecture
The 4 major components of the smart fridge architecture are:
1. Cloud Backend
2. Image Recognition service
3. Image Capture System
4. Ui (App, voice control)
![](https://github.com/RyeEngCapstone2020-21SmartFridge/SmartFridgeAddOn/blob/master/MajorArchitecture.png)

## Data flow
### Image input
1. Capture Image on fridge close based on light sensor(simulated with button press in simulator)
2. Send image to cloud backend image input endpoint (image with timestamp)
3. If image is the latest (if not latest discard image)
4. Save image to db
5. Send image to processing service
6. Perform post processing on returned data to filter relevant results
7. Save post processed data to db
### Content request
1. Request for contents triggered by app or voice (voice is translated through Dialogflow)
2. Request comes into content request endpoint
3. Endpoint attempts to retrieve contents from db
4. If contents exist return contents
5. Otherwise wait short time and check again
6. If still no contents return error (check back later)
7. If it is there return contents
8. Present data based on app or voice 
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
* Lambdas for actions
* EC2 with dynamo Db
* Micro-services implementation
* Language decided on a service by service basis

## Image Recognition service
### Functional Requirements
Recognize contents of image provided
* Single image IN 
* List of contents OUT
### Service provider
Amazon rekognition due to integration with AWS backend.

Saas chosen for ease as well as the pre-trained data sets that would be prohibitively expensive to model given our resources.  Getting a large enough data set to train a deep learning model would be expensive in both time and money.  Saas solutions offer pre-configured and modifiable models that are cloud based and easily used for our small operation.

Rekognition was chosen due to its cost as well as its integrations with AWS (our preferred cloud provider)

As a fall back plan:
1. Other Saas solutions by microsoft and google can be used if Rekognition is not providing adequate results.
2. [OpenCV](https://github.com/opencv/opencv) can be put as a service in the cloud backend(or seperate container) if no Saas solutions are providing results


## Image Capture System
### Functional Requirements
Every time the fridge is closed or every 12h
1. Take image of fridge contents 
2. Send to Cloud Backend
### Service provider
Laptop client that sends image data to cloud backend
* should have live and pre-recorded images
* language should be oop decided by implementer (c# recommended for windows interoperability)
* use windows image capture api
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

### Service provider
For App:
* Implement as a [progressive web app](https://web.dev/progressive-web-apps/)
  *js with angular, html, css

For Voice:
Use Google assistant
* DialogFlow 
* [Resources](https://developers.google.com/assistant)