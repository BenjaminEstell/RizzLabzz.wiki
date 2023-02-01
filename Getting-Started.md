Welcome to the RizzLabzz wiki!
List 3rd party APIs or libraries needed directly to get started using the app
Instructions on how to build and run the app
https://github.com/eecs441staff/441template/wiki/0.-Getting-Started 

# Frontend

Go to /frontend/music-sharing-network/ in the github repo and double-click music-sharing-network.xcodeproj to open the Xcode project. Select the music-sharing-network project in the sidebar, in the middle pane select Signing & Capabilities, and select a team to use when building and running the app. In the upper-left corner of the window, select a device on which to run the project. Click the run button (also in the upper left) to build and run the project on the device you selected. If you want to play the audio from a post's song, have the Spotify app downloaded on your selected mobile device and sign in to your Spotify account. If you neglect to install and/or sign in to Spotify, clicking the Spotify button next to a song will open that song on spotify.com instead.

## Third-Party Dependencies

# Backend

1. Clone the github repo to the machine that you wish to run the server on.

2. Open up a new bash terminal with backend as the current directory (cd musicsharingnetwork/backend)

3. Initialize a python virtual environment (python3 -m venv env)

4. Activate your python virtual environment (source env/bin/activate)

5. Install the necessary dependencies (pip install -r requirements.txt)

6. Create the sentiment analysis model (python3 sentimentanalysis/svc.py)

> Note: Make sure the machine has at least 200 MB of space for the sentiment analysis model.

7. Verify that the sentimentanalysis folder has the file model.sav in it.

8. Run the server (python3 app.py)

A copy of the server should now be running locally at localhost:8080.

## Server Deployment

## Third-Party Dependencies

# Sentiment Analysis