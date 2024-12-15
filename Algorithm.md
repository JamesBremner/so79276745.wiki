This uses standard bin packing techniques.  Here there is no container or containers of regular dimensions into which the boxes are packed.  Instead boxes are to be arranged as tightly and neatly as possible around a central point.

One way I like to think of this is that it simulates crystal growth from a saturated solution. The boxes are molecules floating around in the solution.  Occasionally a box finds the perfect spot on the growing crystal where it fits perfectly.  Out of random Brownian motion, large scale order emerges, building a beautiful crystal. ( As a child, playing with a chemistry set, I would spend days watching crystals grow and perfecting the technique for producing the largest, most flawless crystals. )

 The 2D space around the central point is divided into 4 quadrants
 
  Quadrant indices:
*  0 : top left
*  1 : top right
*  2 : bottom right
*  3 : bottom left

So that the same code can be used to pack all quadrants, each quadrant is rotated into the orientation of the bottom right quadrant, packed, and then rotated back, with all its packed boxes, into its final position. The bottom right quadrant was chosen because the distance of a point from the central packing point is simply calculated by summing the x and y co-ordinates.

The quadrant concept gives us 4 containers to pack. Each container is a right angled triangle, with the hypotenuse open so we can keep filling the containers up for as long as we need. The boxes to be packed are sorted into order of decreasing area and assigned to the quadrants in round robin fashion ( box 0 to quadrant 0, box 1 to quadrant 1, ... box 3 to quadrant 0, box 5 to quadrant 1, ... ).  The round robin assignment ensures that each quadrant gets boxes of approximately the same total area.

![image](https://github.com/user-attachments/assets/54a1bc0f-deeb-4015-9ffc-9168be417940)


Blocks of unused space are used to keep track of where the next box might best be fitted.  There are several algorithms that can be used for identifying the best space for a particular block, the choice made according the details of what exactly the user is optimizing for ( minimal gaps between blocks, or minimal average distance from central point, or performance, or ... ).  

When a suitable space is found it will in general be larger than the box being packed, so the space is split into 2 new, smaller blocks of unused space.  Because the boxes are packed in order of decreasing size, later boxes can usually be fitted into the small gaps left between the earlier, larger packed boxes.

![image](https://github.com/user-attachments/assets/38201ffc-b1a8-46d6-b2e5-92987d4715c8)

Here is a typical result from this algorithm

![image](https://github.com/user-attachments/assets/926e7808-bbc3-4b26-85f3-1f22ad02ff40)



