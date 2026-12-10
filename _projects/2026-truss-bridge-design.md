---
layout: project
title: Truss Bridge Design Project
description: Class project focused on designing a bridge
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/bridge-example.png
imagealt: Example of a truss bridge
---

For my Statics class, I was tasked with designing a bridge to meet these requirements:

| Parameter | Design specification |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0-3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

Additionally, I was given loading conditions to keep in mind while designing my bridge:

- bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load
- loading must be transferred symmetrically to the two longitudinal trusses
- include the self-weight of the truss members in the final design verification

design must be:
- rigid
- constructed from straight members connected by idealized pin joints
- symmetrical about centerline of bridge 

<br>
<br>

I started off by searching for references of already existing bridges:

![Example 2]({{ "/assets/images/bridge-example-2.png" | relative_url }})
![Example 3]({{ "/assets/images/bridge-example-3.png" | relative_url }})

<br>
<br>

After doing some research, I started sketching possible designs. I ultimately settled on my third design because it looked the sturdiest and most reliable to me.

![Truss sketches]({{ "/assets/images/truss-sketches.jpg" | relative_url }})

To further aid myself in the designing of my bridge, I drew what the bridge would look like in an isometric view:

![Isometric sketch]({{ "/assets/images/isometric-view.jpg" | relative_url }})
Note: My bridge has a span of 12 meters, a truss height of 3 meters, and a width of 2 meters.

<br>

Having a better understanding of how the bridge would look, I decided to continue with a free-body diagram of the front and back sides of the bridge. As I was drawing my FBD, I made sure to recognize that half of the uniformly distributed load would be on the front side of the bridge and the other half would be on the back. 

![Free Body Diagram]({{ "/assets/images/truss-fbd.jpg" | relative_url }})
Note: Since the pedestrian load is "uniformly distributed", and trusses can only be analyzed with forces acting on pins, I had to perform a conversion of the load. By separating the load into small groups, I was able to create equivalent forces acting on the truss joints.

<br>

Now that I have the shape of the truss bridge done and have a free-body diagram with the load represented as forces on pins, I moved on to the next step. Because I need to know the cross-sectional area of each truss member, in order to find allowable stresses and the total weight later, I decided to perform a member-force analysis to find the internal forces within each member.

![Member-force analysis]({{ "/assets/images/force-member-analysis.jpg" | relative_url }})


| Member | Force (kN) | Type |
|---|---|---|
| AE - DG | 9.281 | Compression |
| AH - DN | 6.563 | Tension |
| BE - CG | 7.955 | Compression |
| BF - CF | 7.500 | Compression |
| BI - CM | 3.750 | Tension |
| BO - CP | 2.652 | Tension |
| EH - GN | 1.875 | Tension |
| EI - GM | 1.326 | Compression |
| FK | 0 | Zero-force |
| HI - MN | 6.563 | Tension |
| IO - MP | 1.326 | Compression |
| IJ - LM | 6.563 | Tension |
| JK - KL | 6.563 | Tension |
| JO - LP | 1.875 | Tension |
| KO - KP | 1.326 | Tension |

<br>

In addition to finding the internal forces of each member, I needed to find the deflection equation of the bridge at each point to ensure that the 25 millimeter requirement is met. In order to do so, I decided to use the virtual load method, which would mean I would have to find the internal force within the trusses again, after a unit force is applied to pins H, I, J, and K (only these pins were chosen since the symmetry of the bridge would mean finding the deflection at one point would be also finding the deflection at the corresponding point on the opposite side).

![Deflection at H]({{ "/assets/images/deflection-1.jpg" | relative_url }})
![Deflection at I]({{ "/assets/images/deflection-2.jpg" | relative_url }})
![Deflection at J]({{ "/assets/images/deflection-3.jpg" | relative_url }})
![Deflection at K]({{ "/assets/images/deflection-4.jpg" | relative_url }})

<br>

The virtual load method has the equation ΔR = (1/EA)ΣN<sub>R</sub>N<sub>I</sub>L, where ΔR represents the deflection, E is the Young's modulus of the bridge, A is the cross sectional area of each truss, N<sub>R</sub> is the internal member force from the real loading, and N<sub>I</sub> is the internal member force of the unit force loading. This equation can be rewritten so that A is in terms of E and the max deflection, which we know is 25 millimeters. This equation can now give us the minimum area needed to fulfill the deflection requirement if we know the material of the truss.

| Member | Length (m) | N<sub>H</sub> | N<sub>I</sub> | N<sub>J</sub> | N<sub>K</sub> |
|---|---|---|---|---|---|
| AE | 2.121 | -1.237 | -1.061 | -0.884 | -0.707 |
| AH | 1.500 |  0.875 |  0.750 |  0.625 |  0.500 |
| BE | 2.121 | -0.530 | -1.061 | -0.884 | -0.707 |
| BF | 3.000 | -0.250 | -0.500 | -0.750 | -1.000 |
| BI | 3.000 |  0.500 |  1.000 |  0.500 |  0.000 |
| BO | 2.121 | -0.177 | -0.353 |  0.177 |  0.707 |
| EH | 1.500 |  1.000 |  0.000 |  0.000 |  0.000 |
| EI | 2.121 | -0.707 |  0.000 |  0.000 |  0.000 |
| FK | 3.000 |  0.000 |  0.000 |  0.000 |  0.000 |
| HI | 1.500 |  0.875 |  0.750 |  0.625 |  0.500 |
| IO | 2.121 |  0.000 |  0.000 | -0.707 |  0.000 |
| IJ | 1.500 |  0.375 |  0.750 |  1.125 |  0.500 |
| JK | 1.500 |  0.375 |  0.750 |  1.125 |  0.500 |
| JO | 1.500 |  0.000 |  0.000 |  1.000 |  0.000 |
| KO | 2.121 | -0.177 | -0.353 | -0.530 |  0.707 |
| DG | 2.121 | -0.177 | -0.354 | -0.530 | -0.707 |
| DN | 1.500 |  0.125 |  0.250 |  0.375 |  0.500 |
| CG | 2.121 | -0.177 | -0.354 | -0.530 | -0.707 |
| CF | 3.000 | -0.250 | -0.500 | -0.750 | -1.000 |
| CM | 3.000 |  0.000 |  0.000 |  0.000 |  0.000 |
| CP | 2.121 |  0.177 |  0.353 |  0.530 |  0.707 |
| GN | 1.500 |  0.000 |  0.000 |  0.000 |  0.000 |
| GM | 2.121 |  0.000 |  0.000 |  0.000 |  0.000 |
| MN | 1.500 |  0.125 |  0.250 |  0.375 |  0.500 |
| MP | 2.121 |  0.000 |  0.000 |  0.000 |  0.000 |
| LM | 1.500 |  0.125 |  0.250 |  0.375 |  0.500 |
| KL | 1.500 |  0.125 |  0.250 |  0.375 |  0.500 |
| LP | 1.500 |  0.000 |  0.000 |  0.000 |  0.000 |
| KP | 2.121 |  0.177 |  0.353 |  0.530 |  0.707 |

<br>

After calculating the largest value of ΣN<sub>R</sub>N<sub>I</sub>L using these values, I found that A<sub>d</sub> = 149.0685/(E(25*10<sup>-3</sup>)).
This is the minimum area derived from the deflection of the bridge. Similarly, I use the factor of safety equation to find the greatest area derived from the yield stress. A<sub>y</sub> = 13.126/(σ<sub>y</sub>), where 13.126 kN is the largest internal tensile force multiplied by 2 due to the required minimum factor of safety.

<br>

From the materials list, the two most likely materials that can meet all criteria are Structural Steel and Titanium. The Young's modulus for steel is 200 GPa and 115 GPa for titanium. The yield stress for steel is 250 MPa and 830 MPa for titanium. I plug these values into the A<sub>d</sub> and  A<sub>y</sub> equations to find the minimum areas for each material.

|  | Structural Steel | Titanium |
|---|---|---|
| A<sub>d</sub>(mm<sup>2</sup>) | 29.61 | 51.50 |
| A<sub>y</sub>(mm<sup>2</sup>) | 52.50 | 15.81 |

I rounded up the areas to leave room for calculation error, and found that the smallest cross sectional area the trusses can have is 52 mm<sup>2</sup> if titanium is used.

Using this area, I calculated the total mass of the entire truss, including both sides, to be equal to 2(58.456 m)(52 mm<sup>2</sup>)(4730 kg/m<sup>3</sup>) = 28.756 kg.

Finally, the specifications for my truss bridge design are: 

| Parameter | Design specification |
|---|---|
| Bridge span | 12 m |
| Truss height | 3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |
| Material | Titanium |
| Truss cross-sectional base | 4 mm |
| Truss cross-sectional height | 13 mm |
| Truss cross-sectional area | 52 mm<sup>2</sup> |
| Total truss mass | 28.756 kg |


