### Light Transport Probing
Three kinds of probing plugins "identity", "row", "column" and "epipolar" are available and they **work only when using bdpt integrator, perspective camera and perspective projector**. All these four probing plugins are subclass of class `Probe`. You can implement your own probing plugins inside the `src/probe` directory in similar ways of implementing other plugins for Mitsuba as mentioned in their documentation.

**Identity Probing**: In this plugin, we limit each perspective camera's pixel denoted (i,j) to evaluate light paths originated from only one pixel(i+a,j+b) on the projector that has displacement(a,b) from the camera's pixel position(i,j).

To use identity probing, you must contain exactly one perspective projector and one perspective camera in the scene. Also, you need to set the integrator and the probing type to identity as below:
```
<integrator type="bdpt">
    <boolean name="lightImage" value="false"/>
</integrator>

<probe type="identity">
    <disparity x="X_DISPLACEMENT" y="Y_DISPLACEMENT"/>
</probe>
```
As shown in the code above, the lightImage also needs to be turned off for the bdpt integrator. <br> You can set the disparity between sampled pixels of a camera and a projector by specifying "x" and "y" attributes of disparity. If you ignore declaring disparity like `<probe type="identity"/>` or ignoring declaration of disparity in one dimension like <br>
```
<probe type="identity">
    <disparity x="X_DISPLACEMENT"/>
</probe>
```
, ignored disparity dimensions are by default 0. 

**Row Probing**: In this plugin, we limit each perspective camera's pixel denoted (i,j) to evaluate light paths originated from only pixels on row i+a of a perspective projector where a is the displacement from the camera pixel's row.

Similar to the usage of identity probing, when using row probing, you must contain one perspective projector and one perspective camera in the scene. Also, you need to set the integrator to be `bdpt` and turn off `lightImage` as below:
```
<integrator type="bdpt">
    <boolean name="lightImage" value="false"/>
</integrator>
```
Besides, you need to set the probe type to be `row` and `disparity` as follows:
```
<probe type="row">
    <disparity y="Y_DISPLACEMENT"/>
</probe>
```
The displacement in y dimension between projector and the camera is by default 0, if you ignore explicitly the y value of disparity like `<probe type="row"/>`.

**Column Probing**: In this plugin, we limit each perspective camera's pixel denoted (i,j) to evaluate only light paths originated from pixels on column j+b of a perpsetctive projector where b is the displacement from the camera pixel's column.

Similar to the usage of identity and row probing, when using column probing, you must contain one perspective projector and one perspective camera in the scene. Also, you need to set the integrator to be `bdpt` and turn off `lightImage` as below:
```
<integrator type="bdpt">
    <boolean name="lightImage" value="false"/>
</integrator>
```
Besides, you need to set the probe type to be `column` and `disparity` as follows:
```
<probe type="column">
    <disparity x="X_DISPLACEMENT"/>
</probe>
```
The displacement in x dimension between projector and the camera is by default 0, when you ignore explicitly the y value of disparity like `<probe type="column"/>`.


**Epipolar Probing**: This plugin evaluates only light paths whose perspective camera and perspective projector's samples are on a same plane with origins of the camera and the projector.

When using epipolar probing, you must contain exactly one perspective projector and exactly one perspective camera in the scene. Also, you need to set the integrator to be `bdpt` and turn off both `lightImage` and `sampleDirect` as below:
```
<integrator type="bdpt">
    <boolean name="lightImage" value="false"/>
    <boolean name="sampleDirect" value="false"/>
</integrator>
```
Besides, you need to set the probe type to be `epipolar`as follows:
```
<probe type="epipolar"/>
```
