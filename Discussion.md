### Choice of programming language
I really considered using octave for doing this simulation but my familiarity with python coupled with the fact that I could easily write a GUI to see those (very beautiful) fractal plots made me stick to python.

However I should have made more use of the numpy library and I intend to use it more often in future. The analyze algorithm can seriously use the neighbor search algorithms implemented in scipy.

### Effect of stickiness factor

As Paul Bourke mentioned in his website, as stickiness goes up, the images seem to become "solid". This makes sense because when kappa is 1, the particles starting from the edge have a higher chance of meeting the particles farther from the centre. So, the new particles hardly get a chance to explore any more of the grid for particles in the interior. This is why the density of particles is low.

As kappa drops down, the particles don't stick immediately and have a much better chance of meeting the interior particles. It does occur to me that how far a particle moves at a time might be a criteria too. Movement of 1 cell distance (as in this simulator) makes it more probable for new particles to approach the innermost particles. Higher step size may not behave similarly. It has not been explored by this simulator though.

So, the quantitative description and prediction of kappa must involve particle density.

### Logic behind kappa analysis and prediction
Initially I explored the idea of "smallest area to host all particles" based on the fact that for same number of particles, lower kappa typically condensed the particles to smaller and smaller area of the grid. There are two problems though

* The prediction is not well resolved when kappa becomes very low. So kappa values of 0.005 and 0.001 may not be easily predicted
* The choice of area was prone to the shape of the fractals. For very large number of particles, it may not be a huge problem.

However, I found a much better alternative : **Average Neighbors per Particle (ANP)**

For a given matrix generated from this DLA simulator, the script analyze.py calculates the number of particles that surrounds each particle on the grid. Then the arithmetic mean of of all the neighbor counts gives the score 

So, **ANP = (sum of neighbor count of all particles)/number of particles**

It turns out that using average neighbors per particle as a feature gives reasonably good predictions for the kappa.

I ran 6 simulations with kappa values of 0.2, 0.05, 0.03, 0.01, 0.005 and 0.003 

   ![](https://github.com/bhattacharyya/DLA/blob/master/kappapredict.png)

As seen in the pic above, I got a very good correlation between average neighbors per particle and log of kappa (base 10)

The regression equation on the chart is used in analyze.py to predict the kappa from a given matrix.

For a matrix generated with kappa 0.03, the analyze script returned 0.0296 as the best guess !

### Considerations

* Higher the number of particles in the matrix, greater should be the accuracy of prediction. However, my tests don't show a dependence on particle number and ANP. Too few particles will lose accuracy as most particles haven't had a chance to see their partners.

* Grid size influences the time for simulation. The ANP vs log(kappa) should not depend on grid size unless the borders of the matrix have filled up and particles are obstructed. So, assuming free moving of particles, grid size should not a significant factor. 

### Funny thought

The simulations become very long as grid size increases. So, can we start with a small grid size and as soon as the "stuck particles" are within a few cells of the edge, we expand the grid. This will make the process way faster.

Would it change the type of fractals / matrices we observe ? Would they differ in some other way. Intuition says they won't but we need more data !




