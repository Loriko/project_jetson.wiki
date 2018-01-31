## Purpose of Page

This page is meant to identify the potential impacts of the system being developed.

## Legal Issues

At the time of writing, there are currently no laws against using video/audio equipment to record people or property open to public view.
"Part VI - Invasion of Privacy" of the Canadian Criminal Code only prohibits the interception of private communications, under certain specific circumstances.
View: http://laws-lois.justice.gc.ca/eng/acts/c-46/page-41.html#h-63 for more details.

The system we are building will capture and process video information only (audio recording has little to no benefit for the use of this system), 
and in real-time, eliminating the need to store recorded video data on permanent storage hardware. Even though this (recording of the public) would not be illegal in Canada,
avoiding it will help reduce any risks that may or may not occur if video data was being saved. 

IP and License Terms: Open-Source License

## Standards

The main objective of a real-time monitoring system is to able to detect and identify objects in individual video frames.
According to Springer Link (https://link.springer.com/article/10.1007/s11042-013-1568-8), capturing video frames in higher pixel resolutions,
tends to improve detection probability. Capturing video frames in color instead of gray-scale (black and white) generally always leads to higher detection probabilities as well.

As video capturing and displaying technology has made amazing improvements recently with Full HD (1920x1080) cameras, televisions and computer monitors becoming
somewhat of the norm, obtaining hardware and developing software to support HD video (1280x720, 16:9 aspect ratio) capturing and processing should be the minimum
quality to adopt for our system. Improving video quality increases the amount of information to process in real-time exponentially, therefore, the use of powerful 
processing hardware and efficient processing algorithms becomes more and more crucial.

Another important parameter to consider would be the frames per second of the video being captured. Ideally, the highest number possible supported by the camera interface
would be best (most likely, 24, 30 or 60 fps). However, the benefit to fps ratio increases in a logarithmic way, and a target of 4 to 5 frames per second would be sufficient
for our needs, without missing any significant amount of benefit. Having a few frames per second rather than something very low such as 0.5 fps, is that the system
will have more opportunities to analyze the data, ignore noise and properly detect the object under monitoring.   

## Liability Issues

Not every individual is comfortable of being video recorded without consent, nor does everyone agree with Canadian privacy laws. It is possible that 
individuals decide to take this into their own hands and physically destroy the embedded system if it is in an insecure public environment.
Theft of the equipment and hacking (such as data interception) of the system is also possible, however, this should not be a privacy concern. 
 
## Societal Issues

The system's real-time monitoring capabilities should be strictly beneficial to society as a whole.
The only likely detriment would be causing annoyance to people who do not want to be recorded. This is a legal vs ethical issue which can be 
addressed best by warning individuals approaching the recording zone, that their privacy is not guaranteed and that they will be recorded by video cameras.

## User Community

This system should benefit specific businesses and organizations. The main target of users depends on the object being monitored.
For example, if the system is designed to monitor vehicles in a parking zone, then businesses who offer vehicle parking would be able to 
benefit from this system by being provided a count of empty parking spots in real-time.
Benefits of using this system should begin in the short term and may include: increased productivity and increased customer satisfaction. 

## Financial Impact

1. Initial Costs:
There is an initial cost for all of the hardware to procure, as well as any paid third party libraries and/or software which would be required.
The hardware required includes an Nvidia Jetson embedded system development kit with a camera module and a PC server for both the back-end and the database.
No hardware is dedicated for the front-end, as any PC with Internet access which is available to the user can be used. We are assuming that the client
who suggested this technology will provide us access to the Nvidia Jetson hardware required, for the next 12 months, eliminating the need of 
purchasing this hardware ourselves.

2. Development Costs: 
As the 5 student software engineers are not being compensated for their work, development and initial software maintenance costs are non existent.

3. Deployment and Maintenance Costs:
Depending on the customization of this system and the environment it is placed in, the hardware would have to be powered for a few hours a day to 
running 24 hours/day non-stop, and the power consumption is a financial factor to consider. 
If this product were to launch, chances are that the company offering the system would be responsible for maintaining a server for the back-end and the 
database. The embedded system would have to be maintained by the customer at his/her own costs. The installation of the embedded system on-site
should be as simple as possible so that the customer can order the hardware, install the hardware and setup the capture functionality without
any assistance. However, it would be beneficial if the company offered full installation services as well, for less experienced users.