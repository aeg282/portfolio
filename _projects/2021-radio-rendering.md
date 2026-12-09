---
layout: project
title: Truss Bridge Design
description: ENGRD 2020 portfolio design project
technologies:
  - n/a
featured: false   # change to true to always show this project on your home page
image: /assets/images/Howe_Truss_Train_Trestle.jpg
imagealt: Truss Bridge Picture
---

For ENGRD 2020: Statics and Mechanics of Solids, I was tasked with designing a truss bridge capable of withstanding a 30 kN uniformly distributed pedestrian load. The bridge must span 12 meters, be between 2 and 3 meters tall, and 2 meters wide. The final factor of safety could be no lower than 2, and the maximum allowable vertical deflection was 25 mm, occurring at the center. Self weight was considered, buckling was not.

For my design, I chose a Pratt bridge design which features 4 panels: 2 triangular panels on the ends and 2 square panels in the center. Each panel had a uniform width of 3 meters, and the truss itself had a height of 2.5 meters. The total 30 kN load was distributed among 2 of these trusses, making the total load per truss 15 kN. This load was then further distributed among each pin, with the middle pins carrying twice as much load as the outer ones.

![FBD of bridge]({{ "/assets/images/FBD.png" | relative_url }})

Static equilibrium analysis was then performed on each pin. Self-weight was neglected in this initial analysis since I didn't yet have a baseline area for the cross section of each member. The max load was noted to be 9.00 kN in compression.

![pins 1]({{ "/assets/images/pins-no-self-weight.png" | relative_url }})

Next, I calculated a cross sectional shape and area based on the initial pin analysis results. Since buckling was not considered in this design per the scope of the project, there would have been no advantage to choosing a hollow tube, so I decided to choose a solid circular one. I chose structural steel as the material since we've worked with it a lot in class; it's relatively inexpensive and has a high strength-to-weight ratio. The required radius given the maximum load of 9.00 kN and allowable stress of 125 MPa was calculated to be 4.79 mm, which I decided to round up to 5 mm due to having not yet factored in the self-weight of the truss.

![cross section]({{ "/assets/images/cross-section.png" | relative_url }})

I then used these dimensions and material properties to find the mass and weight of each type of member - horizontal, vertical, and diagonal. Half of the weight of each member was applied to each pin supporting it to obtain the effective load from weight per pin. These quantities were summed up to obtain the total mass and weight of one half of the bridge: 25.37 kg and 248.63 N, respectively.

![mass and weight]({{ "/assets/images/mass-and-weight.png" | relative_url }})

I redid the pin analysis, this time including the updated reactions from the overall weight of the bridge and adding the effective load from the weights of each member to each pin. These results ended up being only a bit higher than those from the initial analysis, showing that the applied load will typically overpower the load from the weight of the truss when using a realistic load case and material.

![self weight]({{ "/assets/images/pins-self-weight.png" | relative_url }})

Here are the results of these calculations displayed in a table, along with the updated FOS for the truss. 2.14 is within our allowable range of >2.0.

![force table]({{ "/assets/images/force-table-and-fos.png" | relative_url }})

Finally, the unit load method was used to check the overall deflection of the truss. Since the bridge is supported on either end, the maximum deflection occurs in the center. I placed a 1 kN load at that point and calculated the forces in each member, omitting zero force members for simplicity. The final results were displayed in a table. Using these values, I used the unit load formula for deflection to find delta. With a maximum deflection of 11.99 mm, this truss design meets the deflection requirement of >25 mm, thus meeting all of the given design requirements.

![unit load]({{ "/assets/images/unit-load.png" | relative_url }})

If I were to iterate upon this design, I would consider choosing thinner beams for the members that don't carry as much load. I based this design on the maximum load and applied that cross sectional area to every beam, however, this is technically unnecessary and slightly inefficient. I would also consider looking into different materials I could use; if given an unlimited budget, I could pick a material with an even higher strength to weight ratio than structural steel, leading to a lighter and thus more efficient design.