

# Frontend

Go to /RizzLabzz/Frontend in the github repo and click on the <> Code button and download the zip file. Open the file in Android Studio and click on the build button (upper right) to build the app. Select a device on which to run the project. Click the run button (also in the upper right) to build and run the project on the device you selected. Once the app is running, accept the permission to use the device camera. Install the selfsigned.crt onto the device and trust to be able use the app.

# Backend
## Server Deployment

The server is currently hosted at 34.73.120.24

To deploy any changes to the hosted server's database:
1. SSH into the server: ssh -i rizzlabzz.pem ubuntu@34.73.120.24
2. Log into an interactive Postgres (psql) session as user postgres: sudo -u postgres psql
3. Connect to the database: \connect machines
4. Use SQL commands to edit the database.

To deploy your own backend:
1. Create a Google Cloud Platform account and follow the basic VM Instance setup: https://eecs441.eecs.umich.edu/asns/lab0-chatter-backend#gcp to obtain (your_server_IP) and (your_key).pem
2. Prepare the backend for HTTPS connection from the app by obtaining a selfsigned.crt: https://eecs441.eecs.umich.edu/asns/lab0-chatter-backend#preparing-for-https 
3. 

To install Google Cloud OCR to the server:
1. Download the Google Cloud CLI https://cloud.google.com/sdk/docs/install 
2. Initialize gcloud https://cloud.google.com/sdk/docs/initializing
3. Create a gcloud project
4. Enable Vision API
5. Configure Roles
6. Download the gcloud vision client python library
7. Run the server

## Third-Party Dependencies

- Roboflow https://github.com/roboflow

- Google Cloud’s OCR https://cloud.google.com/vision/docs/ocr
- OkHttp SDK https://square.github.io/okhttp/

