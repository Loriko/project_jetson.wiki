## Purpose of Page
This page's purpose is to document any complex algorithm used by the system.

## Client's Image Recognition Program
Upon acceptation of the acceptation of the project, it was agreed with the client that an image recognition algorithm he was working on with his graduate students would be handed down to us. This algorithm will be integrated in the embedded camera system that we are building and used to process the video footage from the camera. 


It is encapsulated inside a program inside which we are adding hooks to make the image recognition algorithm report what it sees to our web server application

While this algorithm is a black box and we do not know its inner functions, we know the following about the algorithm:

**Inputs:**
* Stream of video frames: The algorithm takes a input a sequence of video frames and identifies for each frame the location of people (or whatever the algorithm is trained to locate) inside that frame.

**Outputs:**
* Stream of arrays of bounded boxes: For each video frame the algorithm processes, it will produce an array of bounded boxes, each bounded box containing the size and coordinates of a rectangle indicating the position of a person in the processed frame.

While the exact details are not yet known to us, we assume that a bounded box has the following structure:

```
Class BoundedBox{
    double leftCornerXCoord;
    double leftCornerYCoord;
    double xRectangleLength;
    double yRectangleLength;
    double xTotalLength;
    double yTotalLength;
}
```
The four first attribute denote the rectangle that is drawn over the video frame. The `xTotalLength` and the `yTotalLength` attribute denote the total pixel size of the video frame, so that we know out of many pixels leftCornerXCoord and leftCornerYCoord are based of.

**Training of algorithm:**
We know that the algorithm will require training, meaning that before the algorithm can correctly identify the position of people in camera footage a human will need to go over the video data and tell it where in the video are the people located. The details of this task will be discussed once we actually have the image recognition algorithm.

** Integration of Algorithm:**
The image recognition algorithm will be integrated inside an embedded system developed for a Jetson TK2 board. While we don't have the algorithm, we assume that it writes to a socket in order to pass the arrays of bounded boxes to the embedded system program. This lets us develop the part of the embedded system that communicates with the back-end without worrying about the algorithm while we don't have it at our disposal.

