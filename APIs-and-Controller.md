# API
## Get Machine Information
Sends captured or uploaded image to server and returns machine identification, usage instructions, muscle groups targeted, and similar machines.
### Endpoint: *GET /machine/*
### Request Parameters
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| image |   unsure | JPG  | captured or uploaded image|

### Returns
| Key   | Container | Type | Description |
|-------|-----------|------|-------------|
| machine-type| JSON | String | Machine type |
| machine-bounding-box| JSON | List of coordinates | coordinates of the machine's bounding box |
| machine-usage-instructions| JSON | String | Paragraph of instructions |
| machine-usage-photo| Image | JPG  | Image showing proper machine use |
| machine-muscles-targeted| JSON | String | Paragraph of information on muscles targeted by the machine |
| machine-muscles-photo| Image | JPG  | Image showing muscles targeted by the machine |
| related-machines| JSON Array | String Array | List of machines that target the same muscle group |

### Response Codes
| Code | Description |
|------|----------|
| 200 | Success |
| 400 | Invalid parameters |
| 500 | Server error |
| 505 | No machine detected |

### JSON Example
```
{
    "machine-type": "Leg Press",
    "machine-bounding-box" : {
        x1: 45,
        y1: 50,
        x2: 120,
        y2: 20
    }
    "machine-usage-instructions" :  “Sit on the leg press with your back against the long dark pad near the ground
 and your feet shoulder width apart and centered against the black metal plate near the top of the machine. Your glutes
 should be pressed all the way down and touching the smaller pad near the ground for maximum support. Use your hands to 
grip the handles to your right and left and twist them inwards to unlock the sled. Bring your feet towards your chest 
until your upper legs are almost parallel with your upper body. Then push to return the sled back to its original position, 
completing one rep. We recommend 6-10 reps per set.”
    "machine-muscles-targeted" : “The leg press is a triple extension exercise, which means that it extends your hips, knees, 
and ankles. These exercises target the entire leg, so your quads, hamstrings, glutes, and calves are working together during 
this movement. This movement is especially helpful in developing a strong push-off for running.”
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

# Third-Party SDKs
#### Google Cloud’s Vertex AI Object Detection
#### Google Cloud’s Optical Text Detection

