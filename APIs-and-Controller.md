# API
## Get Machine Information
Sends captured or uploaded image to server and returns machine identification, usage instructions, muscle groups targeted, and similar machines.
### Endpoint: *GET /machine/*
### Request Parameters
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| image |   multipart/form-data| JPG | captured or uploaded image|

### Returns
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| machine-type| JSON | String | Machine type |
| machine-bounding-box| JSON | List of coordinates | Top left corner coordinate, height, and width of the machine's bounding box |
| machine-usage-instructions| JSON | String | Paragraph of instructions |
| machine-usage-photo| Image | GIF | Gif showing proper machine use |
| machine-muscles-targeted| JSON | String | Paragraph of information on muscles targeted by the machine |
| machine-muscles-photo| Image | JPG  | Image showing muscles targeted by the machine |
| related-machines| JSON Array | String Array | List of machines that target the same muscle group |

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
    "machine-type": "Leg Press",
    "machine-bounding-box" : {
        x: 45,
        y: 50,
        height: 120,
        width: 20
    }
    "machine-usage-instructions" :  “Load the machine with the desired weight and take a seat.
Sit down and position your feet on the sled with a shoulder width stance.
Take a deep breath, extend your legs, and unlock the safeties.
Lower the weight under control until the legs are roughly 45 degrees or slightly below.
Drive the weight back to the starting position by extending the knees but don’t forcefully lockout.
Repeat for the desired number of repetitions.”
    "machine-muscles-targeted" : “The leg press is a triple extension exercise, meaning it extends the hips, knees, and ankles. Because of this, it targets almost all of the lower body muscle groups, including the quads, glutes, hamstrings, and calves”
    "related-machines: {
        "Squat Rack",
        "Seated leg curl",
        "Leg extension"
    }
}
```

![API Visual](https://user-images.githubusercontent.com/122689291/216469883-49b6a5f2-ff24-46e2-afaf-e3d9fad0660c.jpg)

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
### Endpoint: *POST/machine/*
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

# Third-Party SDKs
##### Google Cloud’s Vertex AI Object Detection
##### Google Cloud’s Optical Text Detection
##### OkHttp SDK

