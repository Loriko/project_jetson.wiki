## Purpose of Page

This page presents many potential impacts of this software.

## Legal Issues

At the time of writing, there are currently **no laws** against using video/audio equipment to record people or property **open to public view**.
**"Part VI - Invasion of Privacy"** of the **Canadian Criminal Code** only prohibits the interception of **private communications**, under certain specific circumstances.
View: http://laws-lois.justice.gc.ca/eng/acts/c-46/page-41.html#h-63 for more details. 
Therefore, as long as the area being monitored and/or recorded is private property, the owner(s) of this property can monitor/record as they wish without notifying people on this property of the surveillance/recording equipment, 
as long as other Canadian laws are not broken (for example, using monitoring equipment in washroom/locker room/change room facilities).

The system under development will capture and process video information only (audio recording has little to no benefit for the use of this system), 
and in real-time, eliminating the need to store recorded video data on permanent storage hardware. Even though this (recording of the public) would not be illegal in Canada,
avoiding it will help reduce any risks that may occur if the capture system was hacked and video data was somehow being saved.
However, the system does store key frames (image files) when certain conditions regarding the number of objects tracked are met. As mentionned previously, 
this, in general situations, does not break any Canadian laws, as long as the area captured is visible in public or the area is within property you own.

The system deals with almost no personal information, except for the first and last names of users of the system.
The Personal Information Protection and Electronic Documents Act (PIPEDA) states that organizations "must obtain an individual's consent 
when they collect, use or disclose that individual's personal information. People have the right to access their personal
information held by an organization. They also have the right to challenge its accuracy. Personal information can only be
used for the purposes for which it was collected. If an organization is going to use it for another purpose, they must 
obtain consent again. Individuals should also be assured that their information will be protected by appropriate safeguards."
The users of the system consist of the organization owner and/or employees/volunteers of that organization. 
Upon employment or accepting volunteers, personal information is collected by organizations and personal information agreements are signed by individuals.
Therefore, the fact that names of system users are stored is not a concern.
 
The images of areas being monitored are not considered personal information, as they were publicly available or from an area considered private property.
Anything or anyone on someone else's private property should not have any expectations of privacy, with some areas mentionned previously being exceptions.

IP and License Terms: MIT License

## Standards

The main objective of a real-time monitoring system is to able to detect and identify objects in individual video frames.
According to Springer Link (https://link.springer.com/article/10.1007/s11042-013-1568-8), capturing video frames in higher pixel resolutions,
tends to improve detection probability. Capturing video frames in color instead of gray-scale (black and white) generally always leads to higher detection probabilities as well.
Therefore, the system will be trained for processing video captured in color with a resolution of 240p or higher. Anything lower in quality will reduce accuracy dramatically
and is not a realistic option for developing a reliable system. 

The system's image recognition software will be developed by a graduate student at the University of Ottawa who 
is using one of the leading machnine learning technologies in the industry and adhering to best practices and standards in the 
computer vision field. However, as this image recognition software is in fact out of scope of this project and we
are not experts in the domain, additional details about its standards will not be discussed.

## Liability Issues

Not every individual is comfortable of being video recorded/monitored without consent, nor does everyone agree with Canadian privacy laws. It is possible that 
individuals decide to take this into their own hands and physically destroy camera hardware used by the system if it is in an insecure public environment.
Theft of the hardware equipment and hacking (such as data interception) of the system is also possible, however, this should not be a privacy concern as
there is no personal information that can be leaked. 
 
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

#### Initial Costs:
There is an initial cost for all of the hardware to procure, as well as any paid third party libraries and/or software which would be required.
The hardware required includes an Nvidia Jetson embedded system development kit with a camera module and a PC server for both the back-end and the database.
No hardware is dedicated for the front-end, as any PC with Internet access which is available to the user can be used. We are assuming that the client
who suggested this technology will provide us access to the Nvidia Jetson hardware required, for the next 12 months, eliminating the need of 
purchasing this hardware ourselves.

#### Development Costs: 
As the 5 student software engineers are not being compensated for their work, development and initial software maintenance costs are non existent.

#### Deployment and Maintenance Costs:
Depending on the customization of this system and the environment it is placed in, the hardware would have to be powered for a few hours a day to 
running 24 hours/day non-stop, and the power consumption is a financial factor to consider. 
If this product were to launch, chances are that the company offering the system would be responsible for maintaining a server for the back-end and the 
database. The embedded system would have to be maintained by the customer at his/her own costs. The installation of the embedded system on-site
should be as simple as possible so that the customer can order the hardware, install the hardware and setup the capture functionality without
any assistance. However, it would be beneficial if the company offered full installation services as well, for less experienced users.

#### Potential Business Improvement:
Using a monitoring system in a business environment can allow businesses to ensure they have adequate staff at different times of the day.
By analysing historical data collected by the system, managers can predict how busy everyday will be (as well as different times of day) and schedule their staff based on real data.
Alerts can be sent to managers and supervisors when many customers/clients are in need service, and staff can be moved around or called in to satisfy the high demand of service.
The opposite can also be done. When certain areas are less busy, the staff effort can be reassigned to perform different tasks.
Overall, this system, if used properly, can improve customer satisfaction and staff efficiency, which may lead to financial improvements 
for the business/organization.