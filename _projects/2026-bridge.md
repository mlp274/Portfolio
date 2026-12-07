---
layout: project
title: Bridge Optimization
description: Projet for statics course.
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/bridge-pratt-truss.jpg
imagealt: Diagram of bridge design.
---


For a class, we were asked to design a lightweight pedestrian bridge across a narrow gorge in Ithaca. The bridge is required to support pedestrian safely while minimizing the amount of material used in its construction for monetary reasons but to also minimize the self-weight of the materials. 

The design specificatins for this projcet are:
![Design specifications]({{ "/assets/images/bridge-design-specification.jpg" | relative_url }}){: .inline-image-1}

To come up with a design of a bridge, my plan included:
1. Deciding a bridge configuration from existing bridges and choosing a height and material for the bridge. 
2. Solving for member forces without self-weight using method of joints.
3. Finding the weight of the members in terms of the cross-sectional area.
4. Finding the self-weights at each pin based on how many members and what type of member connected to the pin.
5. Finding the total self-weight of the bridge in terms of area.
6. Using the solved for forces and self-weight forces, which were in terms of area, to find the total support reactions.
7. Using the limiting member that had the most force applied from using the method of joints to solve for cross sectional area.
8. Checking to confirm that the cross-sectional area works with the allowable deflection of the bridge.

Step 1: 
I found a bridge conifguration that applied to the requirements of the pedestrian bridge, which was the pratt configuration. I decided on using steel as the material due to its strength-to-weight ratio, low-maintence, and long life span. I then chose the height of the bridge to be 3 meters, meaning each horizontal and vertical member would be 3 meters. The max vertical load of 30kN is split between the two sides of the bridge so that each holds 15kN. I drew a free body diagram for one side of the bridge, but, due to symmetry, applies to both sides.
![FBD]({{ "/assets/images/bridge-FBD.jpg" | relative_url }}){: .inline-image-1}

Step 2:
I then used the method of joints to solve for the member forces without the self-weight to determine which member was the limiting member and carried the most weight. I was able to solve for only some of the members and use the fact that the bridge is symmetrical to solve for the rest of the member forces.
![Calculations for member forces without self-weight]({{ "/assets/images/bridge-member-forces.jpg" | relative_url }}){: .inline-image-1}

Step 3: 
Next, I found the weight of the diagonal members and the horizontal and vertical members in terms of the cross-sectional area. I used the density of steel, the length of each member, and the acceleration of gravity.  
![Weight of each member in terms of cross-sectional area calculations]({{ "/assets/images/bridge-member-weight.jpg" | relative_url }}){: .inline-image-1}

Step 4:
I then used the weights of each member to determine how much weight each pin had to carry. I split the weight of the member in half for each pin that it was connected to.
![Weight that each pin holds in terms of area due to self-weight]({{ "/assets/images/bridge-self-weight-pin.jpg" | relative_url }}){: .inline-image-1}

Step 5:
I then found the total self-weight of the bridge, which would eventually be used to solve for the support reactions.
![Calculations for total bridge self-weight]({{ "/assets/images/bridge-total-self-weight.jpg" | relative_url }}){: .inline-image-1}

Step 6:
I used the total self-weight calculated above and the inital reaction forces without the self-weight to solve for the total support reactions in terms of cross-sectional area.
![Calculations for total support reactions]({{ "/assets/images/bridge-total-support-rxns.jpg" | relative_url }}){: .inline-image-1}

Step 7:
I then used the member with the most internal force on the member, member AF, to determine the minimum cross sectional area that the members could be in order for the member to not deform. I used the factor of safety of 2 from the requirements and the yield stress of 250Mpa for structural steel. I rounded up the side length of the cross-sectional square to the nearest half to get a minimum side length for the cross-section of 8.5mm.
![Calculations for b min]({{ "/assets/images/bridge-b-min.jpg" | relative_url }}){: .inline-image-1}

Step 8:
I then checked whether this cross-sectional area would meet the requirements for the maximum deflection of 25mm. I used the virtual work method to minimize calculations for this.
![Checking deflection]({{ "/assets/images/bridge-deflection1.jpg" | relative_url }}){: .inline-image-1}
![Checking deflection]({{ "/assets/images/bridge-deflection2.jpg" | relative_url }}){: .inline-image-1}


