## Purpose of Page
This page's purpose is to document any complex algorithm used by the system.

## Client's Image Recognition Program
Upon acceptation of the acceptation of the project, it was agreed with the client that an image recognition algorithm he was working on with his graduate students would be handed down to us. This algorithm will be integrated in the embedded camera system that we are building and used to process the video footage from the camera. 

The algorithm is written in **Python 2.7** and depends heavily on TensorFlow 2 and Open-CV. It is running inside a **Ubuntu operating system** running on a **Jetson TK2 board**.

It is encapsulated inside a program inside which we are adding hooks to make the image recognition algorithm report what it sees to our web server application. This means it's hard to talk about the algorithm without talking about the program that contains it.

While this algorithm is a black box and we do not know its inner functions, we know the following about the algorithm.

### Inputs
* Stream of video frames: The algorithm takes as input **a sequence of video frames**, or rather some kind of **streamable content** which it will convert into a sequence of video frames. The information regarding from where the algorithm will access its video stream is given inside a config file which is read on the startup of the program. This streamable content can come from many sources including:


  * A video file in mp4 format
  * The location of the "RTSP" stream of a network camera
  * The identifier of a USB camera connected to the computer the algorithm is running on


### Outputs
* Stream of "inferred frames": The algorithm processes each video frame by running "**inference**" on it. This produces what is called in the algorithm's code an "**inference resource**". Therefore the output of this algorithm is a stream of inference resources. The algorithm uses these to draw boxes on what it identifies to be a person. We will use these to send PerSecondStats.

Here is what an "Inference Resource" looks like:

```
Class InferenceResource{
    //For each area where it identifies a person, gives a confidence rating for how likely it is to be a person
    map detectionScores;
    //Says what he identifies in the frame. Since it is only trained to identify persons every element gives 'person'
    map detectionClasses;
    //Gives out the coordinates needed to draw a rectangle over anything identified in the frame
    map detectionBoxes;
    //The number of detections (persons) in the frame. This is what actually interests us
    int numDetections;
}
```
The first three attributes are of no interest to us. We use numDetections since it gives us how many persons where identified on a particular frame, associate it with a timestamp and then ship it out to our web server by calling our "jetson_stats_sender" module.

### Training conditions of the algorithm
The algorithm's model was trained to be especially good at identifying persons inside video frames with resolution "**300 x 300**". It is also susceptible to lighting conditions, working best in a somewhat well-lit setting. The angle the camera is positioned also influences the results of the algorithm, with the algorithm working best when it is looking at what it needs to monitor from above.

### Integration of Algorithm
We have write access to the source code of the algorithm and integrate our "jetson_stats_sender" python package inside the program's source code.

While we don't have the algorithm, we assume that it writes to a socket in order to pass the arrays of bounded boxes to the embedded system program. This lets us develop the part of the embedded system that communicates with the back-end without worrying about the algorithm while we don't have it at our disposal.