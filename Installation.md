Mitsuba_clt adds several functionality to the original Mitsuba renderer, including coded perspective and orthographic camera, perspective and orthographic camera with importance sampling and row, column, identity 
and epipolar probing. 

## Compiling the extended renderer

To compile Mitsuba CLT, you need to follow build instructions inside [Mitsuba documentation](https://www.mitsuba-renderer.org/releases/current/documentation.pdf), yet at the step of 
```
hg clone https://www.mitsuba-renderer.org/hg/mitsuba
```
you should instead clone this repository with following command:
```
git clone https://github.com/cmu-ci-lab/mitsuba_clt.git
```