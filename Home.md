# Preface

The team 'INNO 261 excists out of seven 3rd year students of the HBO - ICT education from the 'Hogeschool Utrecht' (HU). We came together from different specialisations of ICT into a diverse projectgroup. This wiki is a product of the whole team. It goes into further detail about the context of the project, the client and our common goal and the technical details of the deliverables presented.
First we tell something about the start of the project and how we ended up with the client for the current 'Virtual Reality' project.

# Start of the project

Initially we started our project at the Dutch Minestry of Defence. It should contain track & trace of containers and something with sensors. As soon as we were formed as a projectgroup, we reached out to the point of contact, but heard she was no longer supervising the project. She referred to her boss for further contact. After multiple calls and mail exchanges with her boss, we finally had a live meeting planned, wich should take place on the monday of the 3rd week. On the Friday before we received a mail in wich our contact stated that he had no longer time to guide this project. After a quick meeting with our 'project-counselor' Sam Leewis we could start at a project about Virtual Reality, hosted from within the HU. In the first days of the 3rd projectweek we had our first meeting with Alex Jonkman and could start with the VR project. Due to these unfortunate events we had a delay of 2 weeks in the first block, so we missed our first sprint.

# Context of the project
In this chapter we go into further details about the context of the assignment, the client and conditions of the project.
## Hogeschool Utrecht
The HU is a university of applied science wich focuses on offering a wide range of studies within the 'hoger beroeps onderwijs' (hbo). The vision as shown on the website of the HU states; "De Hogeschool Utrecht wil een belangrijke bijdrage leveren aan de kwaliteit van (samen)leven in onze stedelijke omgeving (Hogeschool Utrecht, 2021)". This translates freely to "The HU wants to make an important contribution to the quality of living in our urban environment". The customers of the HU are (future)students who would like to get educated and get a degree in a certain field.

## Open house
The HU organises a number of 'open house' days for future students. The main goal of those events is to inform the new students about what the different educations have to offer. Except the different educations it also gives information about the possible specializations to follow. The better the future student gets informed about the possible education he/ she is interested 

De Hogeschool organiseert per jaar een aantal open dagen voor toekomstige studenten om een beeld te krijgen bij de school en de gewenste opleiding. Het doel van deze open dagen van de HU is om studenten zo goed mogelijk te informeren over de te volgen opleidingen en uitstroomrichtingen. Hoe beter de toekomstige student een beeld krijgt, hoe minder groot de kans is dat deze in het eerste jaar uitvalt of toch een andere studie kiest. 
Onze opdrachtgever is Alex Jongman, een leraar bij de uitstroomrichting Software Development (SD). Hij heeft zijn kantoor op de Heidelberglaan (HL) 15, aan het ‘ICT-plein’, kamer 4.062 en is te bereiken op  alex.jongman@hu.nl .
Daarnaast hebben we contact met de organisator van de open dag van de HU. Dit is Marlies Wiegerink. Zij is Coördinator onderwijslogistiek bij het institute for ICT. Zij is ons contactpersoon voor alles wat over de open dag gaat en daarbij te bereiken via Marlies.wiegerink@hu.nl.
Als projectgroep werken wij samen voor de Hogeschool Utrecht en kunnen gebruik maken van alle faciliteiten die de opdrachtgever te bieden heeft. We werken parallel met de projectgroep ‘Laser Robots’ o.l.v. Bas van Oosterum (bas.vanoosterum@student.hu.nl). Die projectgroep heeft dezelfde opdrachtgever en heeft ook dezelfde opdracht meegekregen. We houden contact om onze verhalen/ presentaties op elkaar af te stemmen ter voorbereiding op de online open dag.

Our client is Alex Jongman. He is a teacher at the specialization 'Software Development' for the Institute for ICT at the Hogeschool Utrecht. He is stationed in the 'inspiratielab'; HL15 at room 4.062.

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
