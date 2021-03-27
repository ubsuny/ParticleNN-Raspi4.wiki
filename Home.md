# Welcome to the ParticleNN-Raspi4 wiki!

This project was designed for the course Compuational Physics II at the University at Buffalo, and is related to work done in Professor Salvatore Rappoccio's research group.  The goal of this work is to develop a Particle Neural Network toy model that uses machine learning to find anomaly's in CERN's massive amount of particle collision data.  The ultimate goal is to develop new physics, by determining which particles are known, we can distinguish known particles from unknown ones.


## The Physics Background
To accomplish this project, both physics and computer physics are used together to accomplish the tasks at hand, for reasons that will be explained below.  We start with explaining jets, and 4 vectors.


### Jets

When a particle collision occurs in a particle accelerator, the particle pieces flash outward from the collision point in a spherical shape, called a jet, as seen in the image below. The goal is to identify which particles are created in the collision, and especially to identify if new, undiscovered particles are present.

**INSERT CMSjet IMAGE**


### Mathematical Representation of the Particles - 4 Vectors
In particle physics, for relativist particles, 4 vectors are often used to represent the particles momentum and energy.

**INSERT 4vec IMAGE**

In the above figure, we use E/c = mass, as we use natural units where the speed of light c=1, and E = mass*c = mass.

## The Computer Science Background
Due to the immensely large amount of data CERN generates regarding jets and particle collisions, machine learning is absolutely a must for us humans to be able to find what we are looking for.

### Neural Networks
Neural Networks are essentially a form of machine learning, where the computer is able to make simple decisions and learn from its mistakes, unsupervised.  The unsupervised part is very important, as a human going through all this information would take many lifetimes for a mere fraction of the data.

**INSERT NN IMAGE**

Neural Networks work by taking data as input, creating hidden layers to run weights and biases on each input piece, and outputting a classification.  For the reasons of this midterm, we need only worry about our input data, the 4 vectors, and the output data, the classification, but expect more details for the Final project!

## The Project

This project is still in its preliminary phase, expect a lot more details and functionality added by the Final deadline!




## Instructions

### For Desktop Computer
You will need to have Jupiter notebooks installed, and python 3 (complete with Matplotlib and Numpy modules), as well as TensorFlow.

### For Raspberry pi 4

To get this project running on a raspberry pi 4, you need to have Jupiter notebooks installed, python 3 (complete with Matplotlib and Numpy modules), TensorFlow,  as well as a Raspbin OS.  You will need a raspberry pi 4, its power supply cord, an ethernet cable and the necessary adaptors to fit the other end into your computer, a SD card and an SD card reader.

1) First things first, install this raspberry pi imager on your computer: https://www.raspberrypi.org/software/
This will allow you to download a OS (Operating system) onto your Raspberry pi 4.  Once you have this installed, place the SD card in the SD card reader, plug it into your computer, and place the OS onto your Raspberry pi 4.  Before disconnecting the SD card from your computer, place a blank file called ssh, with no file extension, onto the SD card.  This is to enable ssh.  Then, safely disconnect the SD card and place the SD card into your raspberry pi 4.

2) Next, wire up the raspberry pi 4.  Plug the ethernet cable into the raspberry pi 4, and the other end into your computer.  Wire up the raspberry pi 4 power supply into either your computer or an outlet, depending on which cable you have.

3) ssh into your raspberry pi 4. Open a terminal, and type ssh pi@raspberrypi.local
The password is raspberry, and congratulations, you're in!

To make things easier, using VNC viewer enables you to view the desktop for your raspberry pi 4, below are instructions for enabling it.

4) Enable VNC viewer on your raspberry pi 4.  Once your ssh'ed in, run these lines of code: 

sudo apt update

sudo apt install realvnc-vnc-server realvnc-vnc-viewer

sudo raspi-config

Then navigate to Interfacing Options > VNC and select Yes, hit enter and finish.
To avoid a common problem with a blank desktop, also change the resolution to max using sudo raspi-config

Be sure to reboot using: sudo reboot

5) Install VNC viewer from: https://www.realvnc.com/en/connect/download/viewer/

6) Using VNC viewer, connect to 'pi@raspberrypi.local' using password raspberry.  Congratulations, you're in again!  You can also connect to wifi easily using VNC viewer, just click the wifi button on the desktop bar.

For the purposes of this code, you can use either an ssh terminal or a VNC viewer terminal.

7) Install python 3 using these lines of code:

sudo apt update

sudo apt install python3 idle3

8) Install Jupiter notebook using this tutorial: https://www.instructables.com/Jupyter-Notebook-on-Raspberry-Pi/

Reboot using: sudo reboot

9) Install TensorFlow, the shortcut is fine, from this tutorial: https://qengineering.eu/install-tensorflow-2.1.0-on-raspberry-pi-4.html

10) Now your all set to run this code on your raspberry pi 4!  Simply run these lines of code:

git clone https://github.com/ubsuny/ParticleNN-Raspi4.git

jupyter-notebook

Navigate to the .ipynb file, and click run all!

## References

[1] "Hunting for the platypus particle", Fermilab, https://www.fnal.gov/pub/today/images/images12/CMSResult121012_Figure01.jpg

[2] "Four-vectors in Relativity", HyperPhysics, http://hyperphysics.phy-astr.gsu.edu/hbase/Relativ/vec4.html

[3] "AI, Deep Learning, and Neural Networks Explained", InnoArchiTech, https://www.innoarchitech.com/blog/artificial-intelligence-deep-learning-neural-networks-explained