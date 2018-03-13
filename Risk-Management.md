## Purpose of page
This page is meant to show an updated list of risks endangering the development of the system

## DEPRECATION WARNING
This page is now deprecated. Please refer to the Repository's issue section for updated risks (Risks are issues tagged with the RISK tag).

## Risks
|Id|Risk subject|Risk description|Status|
|--|--|--|--|
|R1|Communication between image processing system and cloud server|How the image processing system and the cloud server will connect is a big unknown. We need to have a more concrete idea of how this will be done as the whole system depends on it|Open|
|R2|Image recognition on embedded system|The embedded system will not be a very powerful system and will not possess much storage space. It may be hard to setup an image recognition process relying on image learning in such a limited environment|Open|
|R3|Developing the components separately|The different components that make up the system will need to be developed separately. Work will need to be done to ensure consistency between the inputs and outputs of each component|Open|
|R4|Training of embedded system|It might be possible that we encounter problems when implementing the image recognition feature as none of the team members have any experience with the technology|Open|
|R5|Tracking development progress|As some of the technologies used in this system are new to us and there are a lot of different components at play, it is hard for us to estimate right now the size of the work we have to do, how much work has already been done and how much time the remaining work will take to do. We need to make estimates on the progress done for each component and constantly adjust these estimates|Open|
|R6|Ensuring collaboration in the team|As things are now, the group doesn't have any scheduled meetings. This will need to be fixed in order to make sure that the team constantly interacts and that the team members are always up to speed|Open|
|R7|Constant integration of components|In order to avoid experiencing an integration breakdown, we need to avoid delaying the integration of each component after they're completely developed but instead constantly integrate them. We also need to decide how far in the development we have to be for each component before we start trying to integrate them|Open|
|R8|Establishing development schedule and responsibilities|Every group member needs to know what he is expected to work on at every moment, and what are his deadlines. For this, we should use an issue tracking system like GitLab or Trello|Open|