# Diffusion Limited Aggregation 

### Purpose

This program simulates the process of diffusion related aggregation (DLA) based on [Paul Burke](http://paulbourke.net/fractals/dla/) DLA web page. It starts with a single particle in the middle of a square matrix of user defined size. One particle then originates from the border and diffuses one matrix cell at a time in a random direction. So it can go to next row, next column or the diagonal cell.

Two particles are said to be in contact if they are one cell apart. Assuming a stickiness of 1 (explained later), the moving particle stops at that cell and another new particle originates at the matrix border. This go on for N particles defined by user.

### Stickiness

For perfect stickiness, two particles stick to each other as soon they contact. However, we can use a "stickiness factor" kappa which is the probability with which a particle stays stuck to the other particle it contacts. So kappa can take any value between 0 and 1. 

### Usage

Download all the source code files in a single folder. 

In order to run the simulation, just do    
```python run_simulation.py```
