The 'Projectgroup 261 - Virtual Reality' excists out of seven 3rd year students of the HBO - ICT education from the 'Hogeschool Utrecht' (HU). We came together from different specialisations of ICT into a diverse projectgroup for the first half of the academic year 2021 - 2022. On this page we tell about the start of the project, our client, the way we work and the conditions of the project. On the index on the right side of the page you can navigate to the different pages where more details of the project will be provided.

# Start of the project

Initially we started our project at the Dutch Minestry of Defence. It should contain track & trace of containers and something with sensors. As soon as we were formed as a projectgroup, we reached out to the point of contact, but heard she was no longer supervising the project. She referred to her boss for further contact. After multiple calls and mail exchanges with her boss, we finally had a live meeting planned, wich should take place on the monday of the 3rd week. On the Friday before we received a mail in wich our contact stated that he had no longer time to guide this project. After a quick meeting with our 'project-counselor' Sam Leewis we could start at a project about Virtual Reality, hosted from within the HU. In the first days of the 3rd projectweek we had our first meeting with Alex Jonkman and could start with the VR project. Due to these unfortunate events we had a delay of 2 weeks in the first block, so we missed our first sprint.

# Context of the project
In this chapter we go into further details about the context of the assignment, the client and conditions of the project.

### Hogeschool Utrecht
The HU is a university of applied science wich focuses on offering a wide range of studies within the 'hoger beroeps onderwijs' (hbo). The vision as shown on the website of the HU states; "De Hogeschool Utrecht wil een belangrijke bijdrage leveren aan de kwaliteit van (samen)leven in onze stedelijke omgeving (Hogeschool Utrecht, 2021)". This translates freely to "The HU wants to make an important contribution to the quality of living in our urban environment". The customers of the HU are (future)students who would like to get educated and get a degree in a certain field. 

### Open house
The HU organises a number of 'open house' days for future students. The main goal of those events is to inform the new students about what the different educations have to offer. Except the different educations it also gives information about the possible specializations to follow. To prevent students from dropping out in the first year, wich currently is still a formidable percentage, the HU tries to invest in the quality of their open house days.
One way of achieving that goal for the Institute of ICT is to show different 'student-projects', like our Virtual Reality project and a project about 'laser robots'.

### Stakeholders
We are also in contact with the organizer of the HU open day; Marlies Wiegerink. She is Coordinator 'Education Logistics' at the Institute for ICT. She is our point of contact for everything related to the open house day and can be reached via Marlies.wiegerink@hu.nl. 
As a project group we work together for Hogeschool Utrecht and can use all the facilities that the client has to offer. We work in parallel with the 'Laser Robots' project group led by Bas van Oosterum (bas.vanoosterum@student.hu.nl). That project group has the same client and has also works to the same goal. 
Our client is Alex Jongman. He is a teacher at the specialization 'Software Development' for the Institute for ICT at the Hogeschool Utrecht. He is stationed in his 'inspirationlab' at the Heidelberglaan 15 (HL) at room 4.062. he can be reached via alex.jongman@hu.nl
The last of our stakeholders in this project is Sam Leewis. He is the coördinator of all the student-projects and makes sure all the conditions are met, both by the client as the projectgroup. He played an important role at the start of our current 'VR' project.


The innovation plan is a variant of the Action Plan. The first three chapters are identical. After that, less attention is paid to what will be delivered, but especially the Scrum process is described afterwards.
The innovation plan clearly indicates the individual role of the student within the project.
The innovation plan must provide a good picture of the planned execution of the assignment for all parties involved and must be understandable and assessable by the HU teacher who does have general ICT knowledge but has no knowledge of the organization and the specific context of the assignment. in the organization.
In the assignment, something is often delivered in the form of a prototype, proof of concept or minimal viable product. This article (Links to an External Site.) explains the differences between the above. This again saves a confusion of tongues.
A number of things below have already been described in the assignment that was submitted, these can now be worked out in more detail. We recommend using the structure below for the innovation plan.




Het team ‘INNO 261’ bestaat uit zeven 3ejaars studenten van de opleiding HBO – ICT en komen uit verschillende uitstroomrichtingen in dit project bij elkaar. Na een valse start bij onze initiële opdrachtgever Defensie zijn we begonnen aan het project ‘VR-showcase’ bij het instituut voor ICT van de Hogeschool Utrecht (HU). Onze opdracht bestaat uit het maken van een scenario in een Virtual-Reality (VR) wereld. Dit heeft als doel om tijdens openen dagen van de HU inzichtelijk te maken aan toekomstige studenten wat ICT-projecten kunnen inhouden en het verschil tussen de verschillende uitstroomrichtingen te verduidelijken. 
In dit document gaan we verder in op de context van onze opdracht, de werkwijze die we als projectgroep hebben en wat we gaan opleveren als product.

# Context of the organization



# The Assignment




# Boundaries



We wanted to visualize some of the majors of HBO-ICT using Virtual Reality. To make this happen we created three different minigames in VR. Each minigame represents a different major. Below is a link to each minigame wiki page:
 - [Tardis](https://github.com/HU-ICT-LAB/WebVR-Demo/wiki/Tardis)
 - [Boxing](https://github.com/HU-ICT-LAB/WebVR-Demo/wiki/Boxing)
 - [World Builder](https://github.com/HU-ICT-LAB/WebVR-Demo/wiki/World-Builder)


# File Structure
```
WebVR-Demo:
- assets
- scripts
- ai-game
    - assets
    - scripts
    - index.html
- world-builder
    - assets
    - scripts
    - index.html
- tardis-world
    - assets
    - scripts
    - index.html
- index.html
```

# Deployment 
To run our project there are two things you need:
- active internet connection on the headset and pc
- connection to local area network on the headset and pc
- python

step 1:
Clone our project to your computer using git

step 2:
Find the local ip adress of your computer

step 3:
run ```python server.py``` from the main directory

step 4:
Navigate to ```https://<<local ip>>:8000/``` on your vr headset

step 5:
Enjoy

## Deployment diagram
![DeploymentDiagram](https://cdn.discordapp.com/attachments/892410215109132293/908376181810806804/deploment_diagram.drawio.png)
