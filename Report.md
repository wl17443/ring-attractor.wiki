## Bump with noise and fixed point
White noise is added as voltage at every update, independently for every neuron. 
![text](https://github.com/wl17443/ring-attractor/blob/julia/plots/julia/heatmaps/fixed_point.png)

## Relation between noise and fixed points
The network is able to resist to higher levels of noise as we add more fixed points.  
The bump always is ignited in the middle of two fixed points.  
![scatter](https://github.com/wl17443/ring-attractor/blob/julia/plots/julia/scatterplots/scatter3d.png)

![line](https://github.com/wl17443/ring-attractor/blob/julia/plots/julia/lines/error_by_noise.png)


## Relation between weights and stability
In general, if excitatory weights are too strong, the bump explodes.
![explosion](https://github.com/wl17443/ring-attractor/blob/julia/plots/julia/heatmaps/explosion.png)

## Dependence of network stability on weights without noise
Low is stable, high is exploding. In the middle there are intermediate states.
![scatter weight stability of whole network](https://github.com/wl17443/ring-attractor/blob/julia/plots/julia/scatterplots/spike_number_by_weight_zoomed.png)


## Dependence of network stability on weights with noise
Same as before, you can notice that there are less stable cases, and that the intermediate surface is smoother, as expected.
![scatter weight stability of whole network with noise](https://github.com/wl17443/ring-attractor/blob/julia/plots/julia/scatterplots/spike_number_by_weight_seed%3D2020.png)


## Single simulation from weights in the critical area
This is one of the intermediate cases.
![example of critical zone](https://github.com/wl17443/ring-attractor/blob/julia/plots/julia/heatmaps/crit2.png)


## Dependence of single fixed point on its weights with noise
Now the network's weights are not being varied, we only change the weights of a fixed point situated where the bump starts.  
In the low surface the bumps dies immediately, in the high one the bump is stable. There is no explosion in any case.
![scatter weight stability of network with noise with fp](https://github.com/wl17443/ring-attractor/blob/julia/plots/julia/scatterplots/spike_number_by_weight_fp_seed%3D2020.png)


## Single simulation from weights in the flat area
The low inhibitory weights in this area make the fixed point repulsive, since bumps are more stable outside of it.
![heatmap_flat_surface](https://github.com/wl17443/ring-attractor/blob/julia/plots/julia/heatmaps/fp_crit1.png)