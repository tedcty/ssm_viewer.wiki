# Welcome to the SSM Viewer space!
Gias3 visualiser not working, Don't Panic! MMG presents a ssm visualiser built from scratch using vtk and pyside6 (oops, may not be compatible with Mac).

Contributors: Ted Yeung

# Requirements

* Windows 11 (might work on Linux, but haven't tested it)
* Python >= 3.12
* MMG's PTB package
* pyinstaller for building the GUI (use the pip version **not** the conda version)

# How tos
## First Load SSM
To load your SSM into the viewer for the first time, use New Dialog from drop-down menu, File > New
Then open your pc and mean mesh files:


![alt](https://github.com/tedcty/ssm_viewer/blob/main/doc/images/Screenshot%202025-10-20%20112443(new).png)

## Save SSM
To save your SSM configuration, use the drop-down menu, File > Save

![alt](https://github.com/tedcty/ssm_viewer/blob/main/doc/images/Screenshot%202025-10-20%20114022%20(save).png)

## Load saved SSM configuration
To load your SSM configuration into the viewer, use Open Dialog from drop-down menu, File > Open

![alt](https://github.com/tedcty/ssm_viewer/blob/main/doc/images/Screenshot%202025-10-20%20114147(open%20ssm).png)

## Edit the Mesh Visual Properties
You can change the colour and opacity of the mesh as well as add a static mean mesh to compare the shape change using the Preference Dialog in the Edit dropdown menu.

![alt](https://github.com/tedcty/ssm_viewer/blob/main/doc/images/Screenshot%202025-10-20%20114941%20(preferences).png)

# Issues
## General Issues

* Some UI elements may not display correctly on different scaled screens

## Build Issues
* None at the moment
