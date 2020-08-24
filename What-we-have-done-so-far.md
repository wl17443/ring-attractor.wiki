- [x] Built an IAF model with conductance based synapses
- [x] Connected 128 neurons with 2-4 connectivity rule in a ring
- [x] Found out the parameters to have a stable bump after an input
- [x] Implemented gaussian noise to every voltage update of every neuron
- [x] Manipulated simulation parameters so that bumps don't get ignited by noise 
- [x] Implemented fixed points as groups of 3 adjacent neurons with stronger excitatory and inhibitory weights
- [x] Implemented an equation to uodate weights as a function of number of fixed ponts
- [x] Implemented an error metric based on the mean of the median neuron that fired in every timestep for the last 100 timesteps
- [x] Performed many simulations with different fixed points to find the one with least error

### Yet to do

- [ ] Repeat simulations with different levels of noise
- [ ] Implement learning rules

### Resources
*Theoretical Neuroscience*, Peter Dayan and L. F. Abbot  
*Critical Limits in a Bump Attractor Network of Spiking Neurons*, Alberto Arturo Vergani and Christian Robert Huyck