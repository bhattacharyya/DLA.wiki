# Diffusion Limited Aggregation 

### Purpose

This program simulates the process of diffusion related aggregation (DLA) based on [Paul Burke](http://paulbourke.net/fractals/dla/) DLA web page. It starts with a single particle in the middle of a square matrix of user defined size. One particle then originates from the border and diffuses one matrix cell at a time in a random direction. So it can go to next row, next column or the diagonal cell.

Two particles are said to be in contact if they are one cell apart. Assuming a stickiness of 1 (explained later), the moving particle stops at that cell and another new particle originates at the matrix border. This goes on for N particles defined by user.

### Stickiness

For perfect stickiness, two particles stick to each other as soon they contact. However, we can use a "stickiness factor" kappa which is the probability with which a particle stays stuck to the other particle it contacts. So kappa can take any value between 0 and 1. 

### Usage

Download all the source code files in a single folder. 

In order to run the simulation, just do    
```python run_simul.py -s [size of matrix] -k [stickiness or kappa] -n [number of particles]```

* -s or --size takes the size of the grid as integer

* -k or --kappa takes the value of stickiness or kappa in scientific notation, e.g. 9e-2 (enter 1 as 10e-1)

* -n or --num takes the number of particles to be simulated in integers (1st particle at centre should not be included)

After every 10% completion of the simulation (based on number of particles not time) an output matrix file "grid.txt" containing the current grid status is generated.

If you want to resume simulation from a pre-existing grid.txt file (rename your matrix to grid.txt), run

```python run_simul.py -s [size of matrix] -k [stickiness or kappa] -n [number of particles]```

The grid can be visualized by running

```python status_GUI.py```

The number of particles in the grid is output on the screen. It produces a TkInter based visualization of the simulation on the screen.

Prediction of stickiness factor kappa from a grid produced by this DLA simulator can be done by

```python analyze.py```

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

As seen in the pic above, I got a very good coefficient of determination between average neighbors per particle and log of kappa (base 10)

The regression equation on the chart is used in analyze.py to predict the kappa from a given matrix.

For a matrix generated with kappa 0.03, the analyze script returned 0.0296 as the best guess !

### Considerations

* Higher the number of particles in the matrix, greater should be the accuracy of prediction. However, my tests don't show a dependence on particle number and ANP. Too few particles will lose accuracy as most particles haven't had a chance to see their partners.

* Grid size influences the time for simulation. The ANP vs log(kappa) should not depend on grid size unless the borders of the matrix have filled up and particles are obstructed. So, assuming free moving of particles, grid size should not a significant factor. 

### Speed up ?

The simulations become very long as grid size increases. So, can we start with a small grid size and as soon as the "stuck particles" are within a few cells of the edge, we expand the grid. This will make the process way faster.

Would it change the type of fractals / matrices we observe ? Would they differ in some other way. Intuition says they won't but we need more data !

### Choice of programming language
I really considered using octave for doing this simulation but my familiarity with python coupled with the fact that I could easily write a GUI to see those (very beautiful) fractal plots made me stick to python.

However I should have made more use of the numpy library and I intend to use it more often in future. The analyze algorithm can seriously use the neighbor search algorithms implemented in scipy.




