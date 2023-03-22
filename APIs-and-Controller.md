# API
## Get Machine Information
(GET version for Skeletal Product. POST version for MVP)
Sends captured or uploaded image to server and returns machine identification, usage instructions, muscle groups targeted, and similar machines.
### Endpoint: *POST/machine/* label
Image label passed in the URL above
### Request Parameters
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| label | URL | string | machine label |
| image | Multipart Form | JPG | cropped machine image |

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
		"lying-down-leg-curl",
		"The lying leg curl is a great exercise to isolate the hamstrings. 
Set up for the leg curl by selecting the weight you want to use on the stack and adjusting the padding to suit your leg length.
Lay face down on the machine. The padding should be positioned just above the back of your ankles. 
If it's higher than that, adjust the length.
Tense up the hamstrings by taking the weight slightly off the stack. 
This is the starting position for the exercise.
Squeeze the hamstrings and curl the weight up as far as possible.
Squeeze the hamstring hard, and then slowly lower the weight back to the starting position.
Repeat for desired reps.",
		"https://34.73.120.24/media/1678933866.9599228.gif"
	]
}
```
### Endpoint: *GET /machine/* label
Image label passed in the URL above
### Request Parameters
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| label | URL | string | machine label |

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
| 505 | No machine detected |

### JSON Example
```
{
	"machine-info": [
		"lying-down-leg-curl",
		"The lying leg curl is a great exercise to isolate the hamstrings. 
Set up for the leg curl by selecting the weight you want to use on the stack and adjusting the padding to suit your leg length.
Lay face down on the machine. The padding should be positioned just above the back of your ankles. 
If it's higher than that, adjust the length.
Tense up the hamstrings by taking the weight slightly off the stack. 
This is the starting position for the exercise.
Squeeze the hamstrings and curl the weight up as far as possible.
Squeeze the hamstring hard, and then slowly lower the weight back to the starting position.
Repeat for desired reps.",
		"https://34.73.120.24/media/1678933866.9599228.gif"
	]
}
```

![API Visual](https://user-images.githubusercontent.com/71560627/226142246-1b3a70e4-aebf-4f3b-970d-19f6415329aa.png)

## Get Related Machines
Sends related machine title to server and returns machine identification, usage instructions, muscle groups targeted, and similar machines.
### Endpoint: *GET /related/*
### Request Parameters
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| related-machine-title |  JSON | String | Title of related machine client is requesting information about |

### Returns
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| machine-type| JSON | String | Machine type |
| machine-usage-instructions| JSON | String | Paragraph of instructions |
| machine-usage-photo| Image | JPG  | Image showing proper machine use |
| machine-muscles-targeted| JSON | String | Paragraph of information on muscles targeted by the machine |
| machine-muscles-photo| Image | JPG  | Image showing muscles targeted by the machine |
| related-machines| JSON Array | String Array | List of machines that target the same muscle group |

![API Visual (1)](https://user-images.githubusercontent.com/122689291/216471490-eb96cbcb-6d8b-4292-ba11-e9e148a3543f.jpg)

## Post Machine Information
Sends machine instructions, muscle information, machine images (gifs), and muscle images to be stored in the database / server
### Endpoint: *POST/machine/instructions*
### Request Parameters
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| table | JSON | String | table to insert info into |
| machine-type| JSON | String | Machine type |
| machine-instructions| JSON | String | Paragraph of instructions |
| machine-gif| Image | GIF | Gif showing proper machine use |
| muscles| JSON | String | Paragraph of information on muscles targeted by the machine |
| muscle-image| Image | JPG  | Image showing muscles targeted by the machine |
| related-machines| JSON Array | String Array | List of machines (machine-type) that target the same muscle group |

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

# Third-Party SDKs
##### Roboflow Object Detection Inference. https://docs.roboflow.com/adding-data/object-detection 
##### Google Cloud’s Optical Text Detection
##### OkHttp SDK

