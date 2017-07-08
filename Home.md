Welcome to the RearViewMirror wiki!

App yet to be written! First cut specification:

Command line app
- arg1 is video file from forward facing camera 
- arg2 is video file from rear facing camera 
- arg3 is engine management system telemetry file

Output is a single mp4, containing the merged feeds

Processing 
- create 1280 x 720 30fps mp4 using H.264 with simplest options to allow broad choice of default viewer apps, eq quicktime
- for each forward facing frame overlay the same frame from the rear camera, resized to fit over the forward frame, roughly where the rear view mirror would be
- for each frame overlay the telemetry data as text across the bottom

Telemetry data format and content TBD.



