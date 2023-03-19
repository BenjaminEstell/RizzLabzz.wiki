# Story Map
![Story Map and Engine Architecture](https://user-images.githubusercontent.com/122689291/226206506-1c36c474-3426-425f-8e12-c9c0d5b54944.jpg)

# Engine Architecture
![Story Map and Engine Architecture (1)](https://user-images.githubusercontent.com/122689291/226206509-9da69e46-02d5-4d99-8def-b3cd8c58a87c.jpg)

## Frontend
The user starts by opening up the GymBro app on their phone, where they will be presented with a frontend written in Kotlin. Next, the user will be able to either take a photo of a gym machine in the app or choose an image from their existing photos. Once an image has been selected, it is sent to the app's Router API, which will forward the image to the backend server.

## Backend
GymBro's backend will be written in Python, and the server hosting is currently TBD. Upon receiving an image, the backend server sends it to the GCP CV Network, which identifies the machine and manufacturer of the highest confidence level. The GCP CV Network will use Google Cloud's Vertex AI Vision, and the CV model will be trained using physically obtained images of machines in local gyms. External sources may also be referenced for gathering training data. If a machine has been successfully identified, the image will be cropped according to a bounding box to only include the machine in the image. The edited image will be sent back to the backend server, which will forward it to the GCP Text Extraction Network. Google Cloud's Cloud Vision API will be used for optical character recognition (OCR), extracting any text found in the image before sending the information back to the backend. With all the relevant information gathered, the backend then accesses its database to obtain machine instructions to send back to the end user through the Router API. The database's implementation is currently TBD, but it will contain information on all the machines, their associated instructions, images demonstrating the instructions, which muscle groups are targeted, images of said muscle groups, and more.

