# Welcome to the ParticleNN-Raspi4 wiki!

[Project Paper](files/TermPaper.pdf "Project Paper PDF")

This project was designed for the course Compuational Physics II at the University at Buffalo, and is related to work done in Professor Salvatore Rappoccio's research group.  The goal of this work is to develop a Particle Neural Network toy model that uses machine learning to find anomaly's in CERN's massive amount of particle collision data.  The ultimate goal is to develop new physics, by determining which particles are known, we can distinguish known particles from unknown ones.


## The Physics Background
To accomplish this project, both physics and computer science techniques are used together to accomplish the tasks at hand, for reasons that will be explained below.  We start with explaining jets, and 4 vectors.


### Jets

When a particle collision occurs in a particle accelerator, the particle pieces flash outward from the collision point in a spherical shape, called a jet, as seen in the image below [1]. The goal is to identify which particles are created in the collision, and especially to identify if new, undiscovered particles are present.

![](https://github.com/ubsuny/ParticleNN-Raspi4/blob/main/Images/CMSjet.jpg)


### Mathematical Representation of the Particles - 4 Vectors
In particle physics, for relativist particles, 4 vectors are often used to represent the particles momentum and energy.

![](https://github.com/ubsuny/ParticleNN-Raspi4/blob/main/Images/4vec.gif)

In the above figure [2], we use E/c = mass, as we use natural units where the speed of light c=1, and E = mass*c = mass.

## The Computer Science Background
Due to the immensely large amount of data CERN generates regarding jets and particle collisions, machine learning is absolutely a must for us humans to be able to find what we are looking for [5].

### Neural Networks
Neural Networks are essentially a form of machine learning, where the computer is able to make simple decisions and learn from its mistakes, unsupervised.  The unsupervised part is very important, as a human going through all this information would take many lifetimes for a mere fraction of the data.  CERN does hundreds of millions of proton-proton collisions every second, producing 25 GB/s [5].

![](https://github.com/ubsuny/ParticleNN-Raspi4/blob/main/Images/NN.png)

Neural Networks work by taking data as input, creating hidden layers to run weights and biases on each input piece, and outputting a classification [3].  For the reasons of this midterm, we need only worry about our input data, the 4 vectors, and the output data, the classification, but expect more details for the Final project!

## The Project
This project is to create a toy model which can be used on jet data (particle collision data) to discover important aspects of interest from the data.

### Introduction
The goal for this work thus far is to distinguish lighter particles from heavier particles in jets.  At leading order in QCD, radiation from a gluon will follow an exponential distribution.  Meanwhile, heavier quarks will have a Gaussian distribution at leading order [6].  Thus, we can see that we must train a neural network to be able to distinguish which particles belong to an exponential vs a Gaussian distribution.

### Methods

This neural network takes a 4 vector of data as input, 3-momentum plus a mass vector.  The 3-momentum data is randomly generated with uniform distributions for theta and phi, where Px = P*cos(theta)cos(phi), Py = P*sin(phi)cos(theta) and Pz = P*cos(phi).

Below is an image of the exponential distribution of masses for the training data.

![](https://github.com/ubsuny/ParticleNN-Raspi4/blob/main/Images/Exp.png)

And below is an image of the gaussian distribution of masses for the training data.

![](https://github.com/ubsuny/ParticleNN-Raspi4/blob/main/Images/Gauss.png)

The four vectors for both distributions are then concatenated together, and input into a neural network along with a classification vector which includes 0 for the exponential data pieces and 1 for the gaussian data pieces.

One may wonder why the 3-momentum in the input data is even there.  That is because the neural network will be handed a lot of data, and it must distinguish which data is useful and which is not.

One may also wonder why I did not use pytorch, and instead used TensorFlow.  That is a good question, however due to the large amount of data TensorFlow is a better option as it has faster compilation times [7].

### Results

The neural network was run on on training set of Ntrain = 1000000, and a test set of Ntest = 1000000.

Below, we can see the percentages for the network correctly/incorrectly guessing each of the 1000000 test data pieces.

![](https://github.com/ubsuny/ParticleNN-Raspi4/blob/main/Images/Result1.png)

![](https://github.com/ubsuny/ParticleNN-Raspi4/blob/main/Images/Result2.png)

As we can see, despite the large training set, the model is around 3/4 accurate, however it is better than a pure 50/50 guess.

### Conclusion and Discussion

This project is still in its preliminary phase, expect a lot more details and functionality added by the Final deadline!  The ultimate goal of this specific project is still under discussion.  Later on, this toy model will be able to identify particles independent of the particles mass.  This will be done by using an adversarial neural network, ie a competing neural network which will battle this one to obtain even better results. Things I could do are:

1) Reproduce the results of this paper with a simpler model: https://arxiv.org/pdf/1703.03507.pdf

2) Classify type of particle based off of information from real detectors

3) Add complexities, such as generating many particles which decay and where particles are distributed

4) Use radiation pattern from QCD to determine lighter from heavier particles

5) Any other idea that's worth doing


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

[4] Decorrelated Jet Substructure Tagging using Adversarial Neural Networks, https://arxiv.org/pdf/1703.03507.pdf

[5] The rise of deep learning. CERNCOURIER. https://cerncourier.com/a/the-rise-of-deep-learning/

[6] Identification of heavy, energetic, hadronically decaying particles using machine-learning techniques, The CMS Collaboration. https://arxiv.org/pdf/2004.08262.pdf

[7] Is Facebook-backed PyTorch better than Google’s TensorFlow? Packt>. https://subscribe.packtpub.com/is-facebook-backed-pytorch-better-than-googles-tensorflow/