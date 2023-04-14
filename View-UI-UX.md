## UIUX Design
![Untitled drawing (5)](https://user-images.githubusercontent.com/122689291/226001995-40a62f24-ce7b-4049-81a8-bf510fe11382.jpg)

In the home screen (first picture), there are three notable features: a home button at the top, a shutter button at the bottom, and an image gallery button at the bottom right. Successfully taking a photo will lead to an "Analyzing" view (second picture). When the image gallery button is pressed, the user is brought to a screen similar to the one in the third picture, and after successfully selecting an image to upload, they are also led to the "Analyzing view". After the backend server has identified the machine, it will send back information on the machine in the form of a scrollable card view that appears from the bottom portion of the screen (fourth picture). This card view includes the machine's name, its usage instructions, as well as the muscle groups that are targeted by the exercise (fifth picture). Users can exit the card view by pressing the "x" button at its top left or swiping down from the top of the card view to remove it. At any point, the user can also press the home button at the top of the screen to return to the home screen.

## UIUX Flow Map
![Untitled drawing (1)](https://user-images.githubusercontent.com/122689291/226001723-b20540c1-10db-48dd-ad27-d8fe8a36f4ab.jpg)

In the flow map above, arrows indicate user flow across GymBro. Upon opening GymBro, the user is presented with an open camera where they can either press the shutter button to capture an image of a gym machine or press the gallery icon in the lower right corner to upload an image from their camera roll. If the user chooses to capture a new image on the spot, the UI will narrow the gulf of evaluation by letting the user know that the image was successfully captured and is being analyzed (as shown in the "analyzing" screen). On the other hand, if the user chooses to upload a pre-captured image from their gallery, they will be presented with their photos, along with the option to choose to upload an image from another app. Upon selecting an image, the user will then be brought to the previously mentioned “analyzing” screen. After the image is processed, GymBro will identify the piece of equipment captured by the user, which will be reflected in the UI in the form of a split screen including an scrollable machine card displaying the instructions for using the equipment, the muscles it targets, as well as the returned image with a bounding box surrounding the equipment. From this page, the user may choose to return to the home screen, being the open camera, by pressing the GymBro icon at the top of the page, or the user may choose to scroll down, adapting the UI to present the full informational page along with similar machines. The user may then choose to scroll the machine card back down where they will be returned to the split screen.

## Home Screen
GymBro opens to viewfinder.
GymBro button returns users to home to analyze another machine. This button was made more prominent because of poor performance on our usability tests.
Shutter button captures image and begins analyzing.
Gallery icon allows users to upload an image from the gallery.

![Untitled drawing (2)](https://user-images.githubusercontent.com/122689291/226001801-2d807c17-be53-4eb7-a589-46cd0e0fcbdd.jpg)

GitHub Links: ([MainActivity](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt))
* [onCreate](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L61-L118)
* [takePhoto](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L120-L191)
* [startCamera](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L198-L230)
* [pickMedia](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L78-L114)

In MainActivity, the GymBro home screen is created via the onCreate function. When imageCaptureButton is clicked, the takePhoto function is called. The takePhoto function allows an image to captured and saved so it can be processed and analyzed for backend API calls. Similarly, when a visual media is picked from a camera gallery, pickMedia is executed, a photo picker that allows users to choose only images is launched, and the image is saved so it can be analyzed. 

## Image Processing
Analyzing view displayed while server processes image.
Automatically moves to next view when data returns from server.

![Untitled drawing (3)](https://user-images.githubusercontent.com/122689291/226001882-da0b5a9a-e1ec-4dfb-8dba-9979fdd9cd0c.jpg)

GitHub Links: ([Analyzing](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L187-L190))
* [analyze](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L268-L395)

In MainActivity, after an image has been taken or selected, its URI is converted to the corresponding path and sent to the analyze function. In this analyze function, an HTTP request is made to Roboflow, which crops the image to the machine's bounding box and returns with a label. The label is then sent to the getMachine function discussed below.

## Displayed Information and Machine Card
Machine information is scrollable, allowing users to see more or less of the machine card and return home to analyze another machine.
GymBro button and “x” button return users to home to analyze another machine. This button was added because of poor user performance on usability test task #2. (0% success rate) 
Similar machines links to machine info of similar machines.

![Untitled drawing (4)](https://user-images.githubusercontent.com/122689291/226001955-13dd1eb1-476b-4f37-9856-80d62c1f2750.jpg)

GitHub Links: [MainActivity](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt), [Machine](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/Machine.kt) and [MachineActivity](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MachineActivity.kt) 
* [getMachine (in MachineActivity)](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MachineActivity.kt#L24-L70)
* [populateCard (in MainActivity)](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L407-L440)
* [machine_card.xml](https://github.com/BenjaminEstell/RizzLabzz/blob/main/app/src/main/res/layout/machine_card.xml)

After the image is analyzed and a label for the machine is returned, getMachine is called. In the getMachine function, a POST request is sent to the database and upon receiving a response in the form of a JSONArray (stored in variable machineData), the machine object, which is defined in Machine.kt, is updated with its corresponding string attributes. The getMachine returns that machine object, which is used to populate the scrollable machine card after populateCard is called. Lastly, the populateCard function modifies the text of machine_card.xml based on the machine object. 
