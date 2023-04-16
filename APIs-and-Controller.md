# API
## Get Machine Information
Sends machine label to server and returns machine usage instructions and muscle groups targeted with corresponding images.
### Implementation: [[Link to source code](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/server/app/views.py#L75-L122)]
### Endpoint: *POST/machine/* label
Image label passed in the URL above
### Request Parameters
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| label | URL | string | machine label |
| image | Multipart Form | JPG | cropped machine image |

The Get Machine Information API takes a cropped image of a gym machine and uses a GCloud Optical Character Recognition network to identify the machine's manufacturer label. The server uses the manufacturer, as well as the machine label passed in the API URL to retrieve the machine's usage instructions, usage GIF, muscle groups targeted, and muscle image from the database. This information is returned to the client in the JSON object as defined below.

### Returns
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| machine-info| JSON | String | Machine label, machine usage instructions, and machine gif URL |

### Response Codes
| Code | Description |
|------|----------|
| 200 | Success |
| 400 | Invalid parameters |
| 404 | Invalid request type |
| 500 | Server error |

### JSON Example
```
{
	"machine-info": [
		"chest-press",
		"Select the desired resistance on the weight stack and insert the pin.
Adjust the seat so that the handles are a couple inches away from your chest.
Sit down on the machine and grip the handles horizontally.
Take a deep breath and push your hands away from your chest, extending your elbows. 
As you lock out your elbows, exhale to complete the repetition.
Bring your hands back to resting position and repeat for the desired number of repetitions.",
		"https://34.73.169.40/media/1680908354.620703.gif",
		"The chest press isolates the chest, and slightly activates the shoulders and triceps. 
Other variations of the chest press, the decline chest press and incline chest press, activate the lower and upper chest respectively. ",
		"https://34.73.169.40/media/1680908354.6219807.jpeg"
	]
}
```
The above JSON returns a list of information about the machine. The first element is the machine's label, which is identical to the label passed in the API URL. The second element is a string of machine usage instructions. This string gives user's brand-specific instructions on how to use the machine. The third element is a URL for a GIF demonstrating the proper usage of the machine. This GIF is hosted on the GymBro server and can be accessed via the URL by the client. The fourth element is a string of text that describes the muscles targeted by the machine. This string gives users specific information that can be useful in planning movements and sets relating to the machine. The fifth and final element is a URL for an image highlighting the muscles targeted by the machine. This image complements the above text and gives the users another representation of the information.

![API Visual](https://user-images.githubusercontent.com/71560627/226142246-1b3a70e4-aebf-4f3b-970d-19f6415329aa.png)

This visual shows the entire process of displaying information from an image of a gym machine. The captured image is handled by the client app and sent to the Roboflow API, which runs the image through an object detection network trained on our custom dataset. The model infers object predictions from the image and returns labels, bounding boxes, and confidence levels. The client selects the label with the largest bounding box, which should correspond to the machine in the foreground of the image (the machine the user intended to analyze). The client crops the image to this size and sends that cropped image along with the image label to the server. The server returns with relevant machine information from the database.

## Post Machine Information
Sends machine instructions, muscle information, machine images (gifs), and muscle images to be stored in the database and sever file system.
### Implementation: [[Link to source code]](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/server/app/views.py#L14-L67)
### Endpoint: *POST/machine/instructions*
### Request Parameters
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| table | JSON | String | table to insert info into |
| machine-type| JSON | String | Machine type |
| machine-instructions| JSON | String | Paragraph of instructions |
| machine-gif| Image | GIF | Gif showing proper machine use |
| muscles| JSON | String | Paragraph of information on muscles targeted by the machine |
| muscle-image | Image | JPG | Image of muscle groups targeted |

The Post Machine Information API is used to populate the database and server file system with the relevant machine information. We used Insomnia to make these requests and populate the database with instructions, muscle descriptions, gifs, and images which were adapted from muscleandstrength.com and fitnessprogrammer.com.
### Returns
Nothing
### Response Codes
| Code | Description |
|------|----------|
| 200 | Success |
| 400 | Invalid parameters |
| 404 | Invalid request type |
| 500 | Server error |

![API Visual (2)](https://user-images.githubusercontent.com/71560627/226142345-fe421c39-8e6a-43a8-a066-a4ad4556b338.png)

The above visual shows the flow of data from the client to the server. The text strings are stored directly in the database, while the images and gifs are stored in the server file system, and their URLs are stored in the database.

# Third-Party APIs
#### Roboflow Object Detection Inference
##### https://docs.roboflow.com/inference/hosted-api
Sends captured image or uploaded image to Roboflow Object Detection Network and returns detected object labels, bounding boxes, and confidence levels.
### Implementation: [[Call to Roboflow's API](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/app/src/main/java/edu/umich/mlyao/gymbrofe/MainActivity.kt#L274-L314)]
### Request Parameters
| Key   | Type | Description |
|-------|------|-------------|
| image | JPG | machine image |

The Roboflow Hosted Inference API is used to detect objects, in our case gym machines, in an image. Roboflow accepts an image as input, plus our model's Roboflow API key, which is used for verification. After processing the image, Roboflow returns all objects found in the image with confidence above a threshold set by the client. Each object returned contains an x coordinate, y coordinate, width, height, class, and confidence. The x and y coordinates locate the upper left corner of the bounding box, while the width and height values define the rest of the bounding box. The class is the label of the object, in our case, the label of the machine. The confidence , 0-1, returns the confidence level for the predicted object. Roboflow also returns the original image's width and height for reference.
 
### Returns (For each object detected)
| Key   | Type | Description |
|-------|------|-------------|
| x | int | x coordinate of bounding box |
| y | int | y coordinate of bounding box |
| width | int | width of bounding box |
| height | int | height of bounding box |
| class | string | machine label |
| confidence | decimal | confidence level of label |

### JSON Example
```
{
    "predictions": [
        {
            "x": 189.5,
            "y": 100,
            "width": 163,
            "height": 186,
            "class": "torso-rotation-machine",
            "confidence": 0.544
        }
    ],
    "image":
        {"width": 2048,
        "height": 1371
        }
}
```

![API Visual (1)](https://user-images.githubusercontent.com/122689291/228658489-92ce7767-ea76-4e83-9997-91a5f1187b5e.jpg)

The visual outlays the data flow for the Roboflow Hosted Inference API. The client sends the image to Roboflow, and Roboflow returns a list of objects detected. The API is hosted by Roboflow, but the model is specific to GymBro and GymBro's custom dataset.

#### Google Cloud’s Optical Character Recognition 
##### https://cloud.google.com/vision/docs/ocr
Sends cropped image to GCloud and returns detected text.
### Implementation: [[Call to GCloud's API](https://github.com/BenjaminEstell/RizzLabzz/blob/c0155c18e652c56d816fc34f3e02072ab3dcbc31/server/app/ocr.py#L1-L12)]
### Request Parameters
| Key   | Type | Description |
|-------|------|-------------|
| image | JPG | cropped machine image |

The GCloud Optical Character Recognition API detects text in an image and returns each text object, including vertices for all four corners of a bounding box for the text. GCloud verifies the authenticity of the request via its client library, which is installed on the GymBro server.

### Returns
| Key   | Type | Description |
|-------|------|-------------|
| description | string | machine image |
| vertices | xy pair | vertex 1 |
| vertices | xy pair | vertex 2 |
| vertices | xy pair | vertex 3 |
| vertices | xy pair | vertex 4 |

### JSON Example for each text string
```
description: "EAGLE"
bounding_poly {
  vertices {
    x: 1459
    y: 1133
  }
  vertices {
    x: 1599
    y: 1123
  }
  vertices {
    x: 1600
    y: 1144
  }
  vertices {
    x: 1460
    y: 1154
  }
}
```

![API Visual (2)](https://user-images.githubusercontent.com/122689291/228658536-11160146-ff4e-4566-afff-3e570f03f503.jpg)

The visual shows the data flow for the GCloud OCR API. The client, in this case the GymBro server, sends the image to GCloud, which returns a list of text objects found in the image.
