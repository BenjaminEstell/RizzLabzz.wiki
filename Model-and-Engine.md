# Story Map
![Story Map and Engine Architecture](https://user-images.githubusercontent.com/122689291/226206506-1c36c474-3426-425f-8e12-c9c0d5b54944.jpg)

# Engine Architecture
![Story Map and Engine Architecture](https://user-images.githubusercontent.com/122689291/228645937-c609f31b-5f2c-4fa6-aa76-6da3405611ea.jpg)

## Engine Components
#### Client App
Our client app uses the device's camera or gallery to capture or retrieve an image the user would like to analyze. This image is stored in a local folder on the device. In the above diagram, the client app consists of the four components on the left hand side. 
[[Code Link](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L50-L456)]
#### Client API Router
Once the image has been captured or retrieved from the gallery, it is sent to the Roboflow API. The response from Roboflow contains a list of objects identified in the image with their corresponding confidence levels and bounding boxes. The client API router unpacks the response and chooses the best object for the image by picking the label with the largest bounding box, since that label most likely corresponds to the machine in the foreground of the image. The client app also crops the image based on the bounding box of the label, and sends the cropped image and label to the server API router.
[[Roboflow API Router](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L274-L302)]
[[Server API Router](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/app/src/main/java/edu/umich/mlyao/gymbrofe/MachineActivity.kt#L31-L46)]
#### Roboflow CV Network
The Roboflow CV network is based on the YOLOv8 architecture and was trained on a custom dataset created by RizzLabzz. Our team captured around 2000 images in the gyms around the University of Michigan and performed alterations to the images (mirroring, warping, random noise) to get a total dataset size of 9.6 thousand images. The network analyzes an image uploaded from the client and returns a list of objects found in the image. The below graphic describes the YOLOv8 network architecture in detail. The basic structure is shown on the top. The network transforms the image into a bounding box and classification uses a feature pyramid network and several convolution layers. During training, the model makes labels and bounding box predictions for objects in the image. These predictions are compared with ground truth, which is provided by our annotated dataset. The model calculates the loss between the predicted objects and ground truth, and regresses backwards through the model to improve the predictions for the next batch. After around 200 epochs, which took around 12 hours to train, our model achieved 94.8% mAP, and 91.8% precision on the validation data set.

![image-16](https://user-images.githubusercontent.com/122689291/231543061-f6e92ae6-1e59-4249-a7b5-7ff1c91bc72c.png)
YOLOv8 Architecture, visualisation made by GitHub user RangeKing

[[Code Link](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L317-L366)]
#### Server API Router
The server API router receives a cropped image and machine label from the client. The cropped image is sent to the GCloud Optical Character Recognition Network, which returns a list of text strings found in the image. Since the image received by the network has been cropped to just the machine, any text found in the image is likely text found on the machine itself, or in the background. These strings are sent to the server engine.
[[Code Link](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/server/app/views.py#L75-L86)]
#### Server Engine
The server engine handles dataflow between server components like the API router, GCloud network, and database. The engine picks out gym equipment manufacturer's names from the text returned from the GCloud OCR Network. This manufacturer name is used to deliver more specific instructions to the user. The engine uses the machine label from the client and the manufacturer name to query the database for the proper usage instructions, usage gif, muscle groups targeted, and muscle image. This data is then passed to the server API Router to be sent to the client.
[[Code Link](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/server/app/views.py#L87-L122)]
#### GCloud OCR Network
The GCloud OCR network identifies text strings found in the input image and returns them. This network uses a Convolutional Neural Network (CNN) to first identify where in the image text is located as well as a language model to determine the specific text of each text object. A graphic below shows the architecture of a general CNN.
![Schematic-diagram-of-a-basic-convolutional-neural-network-CNN-architecture-26 (1)](https://user-images.githubusercontent.com/122689291/231566670-7e76d6b7-b080-414e-8297-f0c50f246f35.png)
CNN Graphic from ResearchGate

One observation we noticed was that the GCloud OCR network consistently recognized the Cybex logo as "SCybex", by identifying the logo as an 'S'. Below, you can see how it would be easy for a neural network to make this mistake. We simply had to account for this by including "SCybex" when searching for a manufacturer name in the detected text list.
![IMG_0558 HEIC](https://user-images.githubusercontent.com/122689291/231567903-3220be00-9351-4a2f-880e-40e50c313935.jpg)

[[Code Link](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/server/app/ocr.py#L1-L20)]
#### Database
The database is a postgreSQL database with 6 tables, each corresponding to a particular manufacturer. One table is specified "generic" for machines for which a manufacturer name is not found by the GCloud OCR network. Each row in a table corresponds to a machine, with columns for the machine's name, usage instructions, usage gif URL, muscle information, and muscle image URL. These images are stored on the server file system and the URLs are sent to the client to display the images. To retrieve machine information, the server opens the table corresponding to the manufacturer label, and selects the row of the machine. It then passes that row of information back to the server, and then on to the client.
###### Database Visual
![API Visual](https://user-images.githubusercontent.com/122689291/228656084-05512c97-8ffb-456b-b851-322b0a0e9b90.jpg)
[[Insert into database](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/server/app/views.py#L41-L67)]
[[Retrieve from database](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/server/app/views.py#L106-L119)]
