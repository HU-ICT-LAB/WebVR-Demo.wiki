# Preface

The team 'INNO 261 excists out of seven 3rd year students of the HBO - ICT education from the 'Hogeschool Utrecht' (HU). We came together from different specialisations of ICT into a diverse projectgroup. This wiki is a product of the whole team. It goes into further detail about the context of the project, the client and our common goal and the technical details of the deliverables presented.
First we tell something about the start of the project and how we ended up with the client for the current 'Virtual Reality' project.

# Start of the project

After a false start with our initial client we started f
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
