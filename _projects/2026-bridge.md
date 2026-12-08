---
layout: project
title: Bridge Optimization
description: Projet for statics course.
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/bridge-pratt-truss-clean.jpg
imagealt: Diagram of bridge design.
---


## Intro
For a class, we were asked to design a lightweight pedestrian bridge across a narrow gorge in Ithaca. The bridge is required to support pedestrian safely while minimizing the amount of material used in its construction for monetary reasons but to also minimize the self-weight of the materials. 

The design specificatins for this projcet are:
![Design specifications]({{ "/assets/images/bridge-design-specification.jpg" | relative_url }}){: .inline-image-1}

## Plan 
To come up with a design of a bridge, the plan included:
1. Deciding a bridge configuration from existing bridges and choosing a height and material for the bridge. 
2. Solving for member forces without self-weight using method of joints.
3. Finding the weight of the members in terms of the cross-sectional area.
4. Finding the self-weights at each pin based on how many members and what type of member connected to the pin.
5. Finding the total self-weight of the bridge in terms of area.
6. Using the solved for forces and self-weight forces, which were in terms of area, to find the total support reactions.
7. Using the limiting member that had the most force applied from using the method of joints to solve for cross sectional area.
8. Checking to confirm that the cross-sectional area works with the allowable deflection of the bridge.

## Solving
Step 1: 
A bridge conifguration was found that applied to the requirements of the pedestrian bridge, which was the pratt configuration. Steel was decided on as the material due to its strength-to-weight ratio, low-maintence, and long life span. Thei height of the bridge was chosen to be 3 meters, meaning each horizontal and vertical member would be 3 meters. The max vertical load of 30kN is split between the two sides of the bridge so that each holds 15kN. A free body diagram was drawn for one side of the bridge, but, due to symmetry, applies to both sides.
![FBD]({{ "/assets/images/bridge-FBD.jpg" | relative_url }}){: .inline-image-1}

Step 2:
The method of joints was used to solve for the member forces without the self-weight to determine which member was the limiting member and carried the most weight. Only some of the members were solved for and the fact that the bridge is symmetrical was used to solve for the rest of the member forces.
![Calculations for member forces without self-weight]({{ "/assets/images/bridge-member-forces.jpg" | relative_url }}){: .inline-image-1}

Step 3: 
Next, the diagonal members and the horizontal and vertical members was found in terms of the cross-sectional area. The density of steel, the length of each member, and the acceleration of gravity was used to do so.  
![Weight of each member in terms of cross-sectional area calculations]({{ "/assets/images/bridge-member-weight.jpg" | relative_url }}){: .inline-image-1}

Step 4:
The weights of each member was then used to determine how much weight each pin had to carry. The weight of the member was split in half for each pin that it was connected to.
![Weight that each pin holds in terms of area due to self-weight]({{ "/assets/images/bridge-self-weight-pin.jpg" | relative_url }}){: .inline-image-1}

Step 5:
The total self-weight of the bridge was then found, which would eventually be used to solve for the support reactions.
![Calculations for total bridge self-weight]({{ "/assets/images/bridge-total-self-weight.jpg" | relative_url }}){: .inline-image-1}

Step 6:
The total self-weight calculated above and the inital reaction forces without the self-weight was used to solve for the total support reactions in terms of cross-sectional area.
![Calculations for total support reactions]({{ "/assets/images/bridge-total-support-rxns.jpg" | relative_url }}){: .inline-image-1}

Step 7:
The member with the most internal force, member AF, was then used to determine the minimum cross sectional area that the members could be in order for the member to not deform. The factor of safety of 2 from the requirements and the yield stress of 250Mpa for structural steel was then used. The side length of the cross-sectional square was rounded to the nearest half to get a minimum side length for the cross-section of 8.5mm.
![Calculations for b min]({{ "/assets/images/bridge-b-min.jpg" | relative_url }}){: .inline-image-1}

Step 8:
The cross-sectional area is then checked whether it would meet the requirements for the maximum deflection of 25mm. The virtual work method was then used to minimize calculations for this.
![Checking deflection]({{ "/assets/images/bridge-deflection1.jpg" | relative_url }}){: .inline-image-1}
![Checking deflection]({{ "/assets/images/bridge-deflection2.jpg" | relative_url }}){: .inline-image-1}

The final design has members with cross-section of 8.5mm x 8.5mm and looks like:
![Final design]({{ "/assets/images/bridge-pratt-truss-clean.jpg" | relative_url }}){: .inline-image-1}

## Discussion

The Pratt truss configuration was selected because of its structural simplicity, symmetry, and ability to efficiently distribute loads through axial tension and compression. Steel was chosen due to its strength-to-weight ratio and Uniform solid square cross sections were chosen for all members to simplify the analysis and manufacturing of the bridge.

The factor of safety against yielding was found to be the limiting factor of the bridge instead of the vertical deflection. A minimum cross-sectional side length of approximately 8.042mm was calculated and rounded up to 8.5 mm. This resulted in a minimum yielding factor of safety of 2.225. Self-weight was incorporated into both the member force and deflection calculations to provide a more representative analysis of the structure.

Although the design minimizes weight within the established assumptions, there is room for further optimization by varying the cross-sectional dimensions of individual members. Since some members experience significantly smaller axial forces than others, maintaining a uniform cross section results in unnecessary material in certain members. Hollow cross sections could also improve structural efficiency by increasing the area moment of inertia relative to the amount of material used.

The analysis has several limitations. All connections were assumed to be ideal pin joints, loads were applied exclusively at the joints, and buckling was neglected. In particular, buckling could significantly influence the required cross-sectional dimensions of the longer compression members. 

Ultimately, the proposed design satisfies the yielding and deflection requirements under the simplified conditions while minimizing the weight of the two longitudinal trusses. However, further structural analysis would be necessary to ensure the safety and feasibility of the bridge in real-world applications.
