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



## The Project




## References

[1] "Hunting for the platypus particle", Fermilab, https://www.fnal.gov/pub/today/images/images12/CMSResult121012_Figure01.jpg

[2] "Four-vectors in Relativity", HyperPhysics, http://hyperphysics.phy-astr.gsu.edu/hbase/Relativ/vec4.html
