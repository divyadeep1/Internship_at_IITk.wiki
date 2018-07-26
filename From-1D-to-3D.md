After cleaning the lines and changing the representation to a graph structure, we proceed to extend the 1D lines to 2D planes of varying thickness, depending on the **edge weight**. These 2D planes are then extruded in the third dimension as well. The file **extruder.py** handles this operation, taking help from **face_maker.py** for making 2D planes from the given 1D lines, and generating the *PLY* file after the extrusion operation.  
Visually we can see that for such an arrangement of lines:  
> ![1D lines](https://gdurl.com/4Dn9)  

The following 2D planar arrangement is the result:  

> ![2-D planes](https://gdurl.com/t-DH)  
 
**But how did we do it?**  
Using *vectors*.  
For every *line* (keep in mind that graph representation is used!) in the given input, we do the following operation:  
> ![Hand written explanation of extending lines in 2D](https://gdurl.com/gyP0)  

For nodes with more than two edges, we need to perform fusion of the intersection points of the newly created lines:  
> ![Fusion of intersecting points 1](https://gdurl.com/wHBL)
> ![Fusion of intersecting points 2](https://gdurl.com/6JSq)  

After having done this, we perform a *capping* operation that seals the end points together, i.e., adds an edge between A''-A' and B''-B' in the above example.  
All that's left now is to extrude the generated figure in 3D and output a *ply* file.  The file **face_maker.py** does that, leaving us with the final task of rendering the 3D model.