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
Class InferenceResource {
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

This role of this package is to hide the details regarding how we send stats to the Web Server and lessen our footprint in the image recognition algorithm's code since it is mostly a black box for us and we do not want to modify things we don't completely understand.

The first thing we do with this package is initialize it. We use the program’s config file to store parameters required for the image recognition program to interface with our application. These parameters are:
1. Camera Key: Identifies the camera under which we are sending stats
2. Api Key: Identifies the camera program as belonging to an valid user
3. Destination Address: Ip Address or Domain Name locating where the Web Server is located and what port it is listening on

```python
if 'stats_sender_params' in config:
            ssp = config.get('stats_sender_params')
            if 'api_key' in ssp and 'camera_key' in ssp and 'destination_address' in ssp:
                initialize_stats_sender(ssp['api_key'], ssp['camera_key'], ssp['destination_address'])
```

As can be seen here, we called the initialization function of the package with the parameters stored in image recognition program's config file so that we don't need to repeat using these parameters everywhere in the app.


The only other change we make to the program's source code is to add a hook to the "send_per_second_stats" function of our package so that the image recognition program reports what it sees to our Web Server. This call is done using the "Inference Resource" object detailed above and is done right after inference is performed.

```python
send_per_second_stats([jetson_stats_sender.PerSecondStats(stat_time=datetime.datetime.now(), num_tracked_people=inference_resource['num_detections'], has_saved_image=0), ])
```

As can be seen here, we simply pass in the number of detections that were made on a frame and associate the frame with a timestamp to our package. The package then takes care of sending this statistic to our Web Server.


The "jetson_stats_sender" package is hosted on a separate repository, available at the location below:
https://github.com/Loriko/jetson_stats_sender