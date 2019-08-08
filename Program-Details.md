
1) Every 250ms the program reads a frame from the video feed.
1) This frame will be added to a buffer containing the last 16 frames. 
1) On a separate thread is the following processing:
1) If a black screen is detected:
   1) Check the buffer for a level screen.
      - Run the reference image and current frame through [`OpenCv.AbsDiff()`](http://www.emgu.com/wiki/files/4.1.0/document/html/17b44e5d-44c9-9cc5-1418-e17c0ff64e3f.htm)
      - Take the resultant image and run it through a [`OpenCv.ThresholdBinary()`](http://www.emgu.com/wiki/files/4.1.0/document/html/046038a6-4e0e-ba4c-d01f-eb3fc1c29383.htm) filter.
      - Take the resultant image and count the non-blank pixels.
      - Divide the non-blank pixels by the total pixels in the frame.
      - Subtract this value from 1 to get the percentage the images match.
      + If the images are at least a 90% match:
         - Grab the level author, level code & level name screeb regions from the current frame based on predefined rectangles.
         - Run each of these through the [`OpenCv.GammaCorrect()`](http://www.emgu.com/wiki/files/4.1.0/document/html/c95af2fa-a121-374e-8b72-d657aa162d1a.htm) and [`OpenCv.Resize()`](http://www.emgu.com/wiki/files/4.1.0/document/html/bf5b6c7e-193a-c469-026b-3e8fdf2f2306.htm) filters for better contrast and size. This gives better results for the OCR.
         - Pass these images to the Tesseract library to perform the OCR.
            - For the level code, use the whitelist command to help with accuracy: `tessedit_char_whitelist ABCDEFGHJKLMNPQRSTUVWXYZ0123456789-`
         - Write the results to a JSON output file.
         - Broadcast new level info thru the Websockets server.
   1) For each image frame in the buffer:
      - For each available template image: (death icons, exit level button, start over button)
         - Run the frame and template image through [`OpenCv.MatchTemplate()`](http://www.emgu.com/wiki/files/4.1.0/document/html/b3338784-01bf-8b21-d107-301cafad04d8.htm).
         - If there is a match:
            - Broadcast this event thru the Websockets server.
1) If a clear screen is detected
   1) Delay, to wait until the clear details are displayed on screen.
   1) Determine if comments are on the clear screen - this affects where the buttons and clear time are read from.
      - For each available template image: (world record, first clear)
         - Run the clear screen frame and template image through [`OpenCv.MatchTemplate()`](http://www.emgu.com/wiki/files/4.1.0/document/html/b3338784-01bf-8b21-d107-301cafad04d8.htm).
         - If there is a match:
            - Broadcast this event thru the Websockets server.
   1) Read the clear time from the screen via Tesseract OCR library.
      - Broadcast the clear event and clear time thru the Websockets server.
