---
layout: project
title: Truss Design
description: Design bridge that meets given criteria
technologies:
  - Truss Design
featured: true   # change to true to always show this project on your home page
image: /assets/images/truss.jpg
imagealt: 
---

> Project Description

This project consisted of creating a truss configuration for a bridge that satisfied the design criteria below.

![Photo of old radio]({{ "/assets/images/criteria.png" | relative_url }})

I designed the following configuration, consisting of an aluminum truss with the displayed dimensions. All members consisted of solid rods.

![Photo of old radio]({{ "/assets/images/final.png" | relative_url }})

I initially started with a configuration that included a vertical member in the middle of the design and a height of 2 m. After calculating all member forces, I discovered that member DE was a zero force member, so I decided to exclude it from the final design since I had to minimize the weight of the design. I also decided to increase the height of the bridge to 3 m after calculating that it would decrease the loads for each member.

![Photo of old radio]({{ "/assets/images/initial-design.png" | relative_url }})

For the material, I was choosing between structural steel and aluminum since I had to minimize the weight of the strcture. In the end, I decided on aluminum because it had a lower density to yield strength ratio compared to steel. I also chose solid circles as the cross-sectional areas of the members in order to fully define the area of the cross-section with a single variable. Since the truss design is not constrained by buckling, all of the calculations are based on the total area of the cross-section instead of geometry.

![Photo of old radio]({{ "/assets/images/materials.png" | relative_url }})

Using the required factor of safety, I calculated for the required minimum area od each member and proceeded to use the unit-load method of truss deflection to calculate for the maximum deflection of the truss. Given the configuration, the maximum deflection would be at the midpoint, so I did the calculations based on the unit load placed at joint D. The resulting deflection was 16.287 mm, which is well below the maximum allowable deflection of 25 mm.

Formulas used
![Photo of old radio]({{ "/assets/images/formulas.png" | relative_url }})

Formulas used
![Photo of old radio]({{ "/assets/images/bending.png" | relative_url }})

I proceeded to calculate for the self-weight of the bridge using the density of aluminum and dimensions of the design (using areas calculated in the previous step). In this step, I recognized that I failed to take into account the weight of the bridge and how it affects the factor of safety. Since I executed these calculations using the minimum required areas without taking into account the self-weight, the factor of safety goes below the required 2 if the weight is included. To consider the weight, I decided to increase the area of each member by 1.5% since the weight is about an 0.84% increase from the original truss configuration (125.929/15000 N).

![Photo of old radio]({{ "/assets/images/final-fbd.png" | relative_url }})

With the new areas, I calculated the new masses and solved for the forces acting on each member by adding to each joint half the weight of the members that connect to it. Using the new forces, I solved for the factor of safety of each member, which all ended up being above the minimum requirement. I also calculate for the new deflection to ensure that it still stayed within the constraint (16.164 mm).

![Photo of old radio]({{ "/assets/images/final-chart.png" | relative_url }})

For engineering recommendations, I would implement this configuration since it meets the criteria for the factor of safety and maximum vertical deflection. It also has a mass of 26.059 kg, which was minimized through design alterations. It is important to note that this design was created without bending into consideration; therefore, another cross-section geometry might be ideal for the members in compression. It also assumes ideal pin connections, which are impossible to achieve in a real setting.

[Download my work for this project]({{ "/assets/ENGRD 2020.pdf" | relative_url }})

