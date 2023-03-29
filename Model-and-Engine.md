# Story Map
![Story Map and Engine Architecture](https://user-images.githubusercontent.com/122689291/226206506-1c36c474-3426-425f-8e12-c9c0d5b54944.jpg)

# Engine Architecture
![Story Map and Engine Architecture](https://user-images.githubusercontent.com/122689291/228645937-c609f31b-5f2c-4fa6-aa76-6da3405611ea.jpg)

## Engine Components
#### Client app
Our client app uses the device's camera or gallery to capture or retrieve an image the user would like to analyze. This image is stored in a local folder on the device. In the above diagram, the client app consists of the four components on the left hand side. 
[Code Link]
#### Client API router
Once the image has been captured or retrieved from the gallery, it is sent to the Roboflow API. The response from Roboflow contains a list of objects identified in the image with their corresponding confidence levels and bounding boxes. The client API router unpacks the response and chooses the best object for the image by picking the label with the largest bounding box, since that label most likely corresponds to the machine in the foreground of the image. The client app also crops the image based on the bounding box of the label, and sends the cropped image and label to the server API router.
[Code Link]
#### Roboflow CV Network
The Roboflow CV network is a basic object detection neural network trained on a custom dataset created by RizzLabzz. Our team captured around 2000 images in the gyms around the University of Michigan and performed alterations to the images (mirroring, warping, random noise) to get a total dataset size of 9.6 thousand images. The network analyzes an image uploaded from the client and returns a list of objects found in the image.
[Code Link]
#### Server API Router
The server API router receives a cropped image and machine label from the client. The cropped image is sent to the GCloud Optical Character Recognition Network, which returns a list of text strings found in the image. Since the image received by the network has been cropped to just the machine, any text found in the image is likely text found on the machine itself, or in the background. These strings are sent to the server engine.
[Code Link]
#### Server Engine
The server engine handles dataflow between server components like the API router, GCloud network, and database. The engine picks out gym equipment manufacturer's names from the text returned from the GCloud OCR Network. This manufacturer name is used to deliver more specific instructions to the user. The engine uses the machine label from the client and the manufacturer name to query the database for the proper usage instructions, usage gif, muscle groups targeted, and muscle image. This data is then passed to the server API Router to be sent to the client.
[Code Link]
#### GCloud OCR Network
The GCloud OCR network identifies text strings found in the input image and returns them. This network is a pretrained, ready-to-go network from Google Cloud.
[Code Link]
#### Database
The database is a postgreSQL database with 6 tables, each corresponding to a particular manufacturer. One table is specified "generic" for machines for which a manufacturer name is not found by the GCloud OCR network. Each row in a table corresponds to a machine, with columns for the machine's name, usage instructions, usage gif URL, muscle information, and muscle image URL. These images are stored on the server file system and the URLs are sent to the client to display the images.
[Code Link]

# Engine Architecture
![Story Map and Engine Architecture](https://user-images.githubusercontent.com/122689291/228645937-c609f31b-5f2c-4fa6-aa76-6da3405611ea.jpg)

## Frontend
The user starts by opening up the GymBro app on their phone, where they will be presented with a frontend written in Kotlin. Next, the user will be able to either take a photo of a gym machine in the app or choose an image from their existing photos. Once an image has been selected, it is sent to our Roboflow-hosted CV model (trained using physically obtained images of machines in local gyms), which generates object label predictions, bounding boxes, and confidence levels. GymBro selects the best object label and sends that label to our backend server.

## Backend
GymBro's backend will be written in Python and deployed on a Google Cloud server. Upon receiving an image label, the backend server uses the label to retrieve the relevant machine usage instructions, usage GIF, muscles used, and muscle image. If a machine has been successfully identified, the image will be cropped according to a bounding box to only include the machine in the image. The edited image will be sent back to the backend server, which will forward it to the GCP Text Extraction Network. Google Cloud's Cloud Vision API will be used for optical character recognition (OCR), extracting any text found in the image before sending the information back to the backend. With all the relevant information gathered, the backend then accesses its database to obtain machine instructions to send back to the end user through the Router API. The database's implementation is currently TBD, but it will contain information on all the machines, their associated instructions, images demonstrating the instructions, which muscle groups are targeted, images of said muscle groups, and more.

