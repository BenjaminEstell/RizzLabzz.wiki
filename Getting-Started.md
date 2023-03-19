

# Frontend

Go to /RizzLabzz/Frontend in the github repo and click on the <> Code button and download the zip file. Open the file in Android Studio and click on the build button (upper right) to build the app. Select a device on which to run the project. Click the run button (also in the upper right) to build and run the project on the device you selected. Once the app is running, accept the permission to use the device camera.

# Backend
## Server Deployment

The server is currently hosted at 34.73.120.24

To deploy any changes to the hosted server's database:
1. SSH into the server: ssh -i rizzlabzz.pem ubuntu@34.73.120.24
2. Log into an interactive Postgres (psql) session as user postgres: sudo -u postgres psql
3. Connect to the database: \connect rizzlabzz
4. Use SQL commands to edit the database.

## Third-Party Dependencies

- Roboflow https://github.com/roboflow
- Google Cloud’s OCR https://cloud.google.com/vision/docs/ocr
- OkHttp SDK https://square.github.io/okhttp/

