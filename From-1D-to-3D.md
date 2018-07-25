After cleaning the lines and changing the representation to a graph structure, we proceed to extend the 1D lines to 2D planes of varying thickness, depending on the **edge weight**. These 2D planes are then extruded in the third dimension as well. The file **extruder.py** handles this operation, taking help from **face_maker.py** for making 2D planes from the given 1D lines, and generating the *PLY* file after the extrusion operation.  
Visually we can see that for such an arrangement of lines:  
> ![1D lines](https://lh6.googleusercontent.com/t2u3kV7UZfle6_htshTUobGr7xzDNKNFjkv-R9ZoxrQLCv6hzu6FJI3nzbIfDDcYWVS88YSsu6WJ1ZScMu9jsM6x8q2iinfUyLJsmQI=s500)  

The following 2D planar arrangement is the result:  

> ![2-D planes](https://lh6.googleusercontent.com/JaxCDd-igggPSS4rLPkq3-hP-WrqWGi3BOBd3u-xzUSs0wEXQgjCVIb6Gvm6ECRzynFUPhuX1ff3dtbdffxUJBSJdrkB85N2A5gkUHE=s500)  
 
**But how did we do it?**  
Using *vectors*.  
For every *line* (keep in mind that graph representation is used!) in the given input,
