---
layout: project
title: "Ithaca Pedestrian Bridge"
description: "Comparing Pratt and Warren trusses for a lightweight, 12 m pedestrian bridge."
technologies:
  - Structural mechanics
  - Truss design
  - Virtual work
featured: true
permalink: /projects/ithaca-pedestrian-bridge/
image: "/assets/images/bridge 2/IMG_0933.jpg"
imagealt: "3D Warren pedestrian bridge with joint loads and support reactions on both side trusses"
---

*Illustration of my proposed bridge design, adapted from an AI-generated image.*

## Project overview

For my ENGRD 2020 statics project, I designed a pedestrian bridge to span
a 12 m gorge in Ithaca. I compared a Pratt truss and a Warren truss to see
which used less material while supporting a 30 kN pedestrian load.

I selected the aluminum Warren truss. Its two side trusses used 10.0% less
material by mass than the Pratt design. With member self-weight included,
the Warren had a maximum deflection of 4.12 mm and a governing buckling
factor of safety of 2.05.

## Executive summary and design objectives

I compared Pratt and Warren trusses for a 12.0 m pedestrian bridge carrying a total pedestrian load of 30.

## Initial sketches and proposed geometry

I compared two trusses with the same 12 m span, 3 m height, and six 2 m panels.
The Pratt uses 25 members per side, including a vertical at every lower joint.
The Warren uses 23 members per side, with its upper joints offset by 1 m to
form alternating triangles.

### Pratt truss

<img src="{{ '/assets/images/bridge 2/IMG_0898.jpg' | relative_url }}" alt="Hand-drawn Pratt truss with six panels, vertical members, and diagonals sloping toward midspan">

### Warren truss

<img src="{{ '/assets/images/bridge 2/IMG_0899.jpg' | relative_url }}" alt="Hand-drawn Warren truss with six panels and alternating diagonals">

## Free-body diagrams and support reactions

The two side trusses share the 30.0 kN pedestrian load equally, so I analyzed
one side truss carrying 15.0 kN. Over the 12.0 m span, this gives a uniform
load of 1.25 kN/m.

I transferred the load to the lower joints using the deck length supported
by each joint. Interior joints B through F each support 2.00 m of deck and
carry 2.50 kN downward. End joints A and G each support 1.00 m and carry
1.25 kN downward.

<img src="{{ '/assets/images/bridge 2/IMG_0900.jpg' | relative_url }}" alt="Pratt and Warren trusses under a uniform pedestrian load of 1.25 kN/m, with 7.50 kN upward reactions at A and G">

For both designs, the loading is symmetric, so the pin at A and the roller
at G each provide a 7.50 kN upward reaction. The horizontal reaction at A
is zero. I used these reactions to calculate the member forces for the
pedestrian-load comparison.

### Support reactions

The uniform load on one side truss totals 1.25 kN/m × 12.0 m = 15.0 kN.
Its resultant acts at midspan, 6.00 m from either support. Taking moments
about A gives Gᵧ = (15.0 × 6.00)/12.0 = 7.50 kN upward. Vertical equilibrium
then gives Aᵧ = 7.50 kN upward.

<img src="{{ '/assets/images/bridge 2/IMG_0901.jpg' | relative_url }}" alt="A 15 kN downward resultant at midspan with 7.50 kN upward reactions at A and G">

## Member-force analysis

I used the method of joints to calculate the axial force in each member.
For this calculation, each of the five interior deck joints carries 2.50 kN
downward, and each end joint carries 1.25 kN downward. I assumed unknown
member forces acted in tension. A negative result indicates compression.

### Pratt truss

At joint A, the support reaction is 7.50 kN upward and the deck load is
1.25 kN downward. Member AH is vertical, so vertical equilibrium gives
7.50 − 1.25 + F_AH = 0. Therefore, AH carries **6.25 kN in compression**.
Horizontal equilibrium gives **zero force in AB** for this load case.

<img src="{{ '/assets/images/bridge 2/IMG_0902.jpg' | relative_url }}" alt="Pratt truss handwritten member-force calculations, page 1 of 4">

<img src="{{ '/assets/images/bridge 2/IMG_0903.jpg' | relative_url }}" alt="Pratt truss handwritten member-force calculations, page 2 of 4">

<img src="{{ '/assets/images/bridge 2/IMG_0904.jpg' | relative_url }}" alt="Pratt truss handwritten member-force calculations, page 3 of 4">

<img src="{{ '/assets/images/bridge 2/IMG_0905.jpg' | relative_url }}" alt="Pratt truss handwritten member-force calculations, page 4 of 4">

### Warren truss

At joint A, the same loads act on a different geometry. Member AH rises
3.00 m over a horizontal distance of 1.00 m. Its vertical component balances
the 6.25 kN net upward force, giving **6.59 kN of compression in AH**.
Its horizontal component is balanced by **2.08 kN of tension in AB**.

<img src="{{ '/assets/images/bridge 2/IMG_0906.jpg' | relative_url }}" alt="Warren truss member-force calculations, page 1 of 5">

<img src="{{ '/assets/images/bridge 2/IMG_0907.jpg' | relative_url }}" alt="Warren truss member-force calculations, page 2 of 5">

<img src="{{ '/assets/images/bridge 2/IMG_0908.jpg' | relative_url }}" alt="Warren truss member-force calculations, page 3 of 5">

<img src="{{ '/assets/images/bridge 2/IMG_0910.jpg' | relative_url }}" alt="Warren truss member-force calculations, page 4 of 5">

<img src="{{ '/assets/images/bridge 2/IMG_0911.jpg' | relative_url }}" alt="Warren truss member-force calculations, page 5 of 5">

## Material and cross-section selection

I compared aluminum, structural steel, and titanium as candidate materials
for both the Pratt and Warren trusses. Using the required factor of safety
of 2.00, I divided each material’s yield strength by two. This gave allowable
axial stresses of 47.5 MPa for aluminum, 125 MPa for steel, and 415 MPa
for titanium.

<img src="{{ '/assets/images/bridge 2/IMG_0915.jpg' | relative_url }}" alt="Material properties, allowable stresses at a factor of safety of 2.00, and minimum cross-sectional areas for aluminum, steel, and titanium">

I used these allowable stresses to calculate the minimum cross-sectional
area for each material. For example, an aluminum member carrying 7.50 kN
requires 7,500 N ÷ 47.5 N/mm² = 158 mm² to satisfy the yielding requirement.

### Selecting the tube size

I used a design force of 7.50 kN to compare the minimum areas required
for yielding. Aluminum required the largest area at 158 mm², followed
by steel at 60.0 mm² and titanium at 18.1 mm².

<img src="{{ '/assets/images/bridge 2/IMG_0917.jpg' | relative_url }}" alt="Warren truss minimum-area calculations and a sketch of the selected 50 × 50 × 3 mm square tube">

I selected a 50 × 50 mm square tube with a 3 mm wall for both bridge
designs. Subtracting the wall thickness on both sides gives a 44 mm
opening. The resulting metal area is 50² − 44² = 564 mm². At 7.50 kN,
the axial stress is 13.3 MPa, below the allowable stress for all three
materials. I used this 564 mm² area in the mass and cost comparison.

## Mass and cost comparison

I added the member lengths for both side trusses and used the same
564 mm² tube section for each design. I calculated mass by multiplying
material density, cross-sectional area, and total tube length. I then
multiplied mass by the estimated price per kilogram to compare material costs.

<img src="{{ '/assets/images/bridge 2/IMG_0936.jpg' | relative_url }}" alt="Handwritten tube-length calculations and mass and material cost comparison for Pratt and Warren trusses in aluminum, steel, and titanium">

For the Warren layout, steel had the lowest estimated material cost at
$797. Aluminum cost about $119 more but reduced the mass of the two side
trusses from 531.5 kg to 183.3 kg. Since minimizing mass was the design
objective, I carried aluminum forward for both layouts.

Using aluminum, the Warren required 20.4 kg less material than the Pratt,
a 10.0% reduction. I then compared their deflection and buckling margins
before choosing the final layout.

## Vertical deflection

### Pratt truss

To calculate the vertical deflection at midspan, I applied a virtual
1.00 kN load downward at joint D. By symmetry, each support carries
a 0.500 kN upward reaction in this virtual load case. I then used joint
equilibrium to find the virtual member forces, starting at joints A and H.

<img src="{{ '/assets/images/bridge 2/IMG_0919.jpg' | relative_url }}" alt="Pratt truss unit-load diagram and virtual member-force calculations at joints A and H">

<img src="{{ '/assets/images/bridge 2/IMG_0921.jpg' | relative_url }}" alt="Pratt truss handwritten deflection calculations, page 2 of 4">

<img src="{{ '/assets/images/bridge 2/IMG_0923.jpg' | relative_url }}" alt="Pratt truss handwritten deflection calculations, page 3 of 4">

<img src="{{ '/assets/images/bridge 2/IMG_0924.jpg' | relative_url }}" alt="Pratt truss handwritten deflection calculations, page 4 of 4">

Using the pedestrian-load member forces and the virtual member forces,
I calculated a downward deflection of **4.27 mm at joint D**, within
the **25.0 mm** limit.

### Warren truss

I applied a virtual load of 1.00 kN downward at midspan joint D. By symmetry,
each support carried 0.500 kN upward in the virtual load case. I paired the
virtual member forces with the real member forces from pedestrian loading
and summed the deflection contributions shown below.

<img src="{{ '/assets/images/bridge 2/IMG_0925.jpg' | relative_url }}" alt="Warren truss with a 1 kN virtual load at joint D and a member-by-member table calculating midspan deflection">

Under pedestrian loading, the Warren truss deflected **3.88 mm downward**
at joint D, compared with **4.27 mm** for the Pratt. Both met the **25.0 mm**
limit. I then checked the compression members for buckling.

## Buckling comparison

I compared the Pratt and Warren trusses under the same 15.0 kN pedestrian load per side truss. Both designs used 50 × 50 × 3 mm aluminum square tubing. I modeled the compression members as pin-ended and used each member’s joint-to-joint length to calculate its Euler critical load. Dividing that critical load by the compressive force gave the buckling factor of safety.

| Truss | Governing members | Effective length | Compressive force | Euler critical load | Buckling factor of safety |
|---|---|---:|---:|---:|---:|
| Pratt | End verticals AH and GN | 3.00 m | 6.25 kN | 16.0 kN | 2.56 |
| Warren | End diagonals AH and MG | 3.16 m | 6.59 kN | 14.4 kN | 2.19 |

### Pratt buckling calculation

<img src="{{ '/assets/images/bridge 2/IMG_0926.jpg' | relative_url }}" alt="Handwritten Euler buckling calculation for Pratt end vertical AH, giving a critical load of 16.0 kN and a factor of safety of 2.56">

### Warren buckling calculation

<img src="{{ '/assets/images/bridge 2/IMG_0927.jpg' | relative_url }}" alt="Handwritten Euler buckling calculation for Warren end diagonal AH, giving a critical load of 14.4 kN and a factor of safety of 2.19">

Both trusses exceeded the required buckling factor of safety of 2.00 under pedestrian loading. The Pratt had the larger margin because its end verticals were shorter and carried less compression than the Warren end diagonals.

## Design selection

I selected the Warren truss. Its two side trusses used 10.0% less aluminum by mass than the Pratt, and its calculated midspan deflection was 3.88 mm compared with 4.27 mm for the Pratt. The tradeoff was a smaller buckling margin. I therefore checked how much of that margin remained once I included the weight of the Warren truss members.

## Final Warren verification with self-weight

### Member self-weight and joint loads

The aluminum tube had a cross-sectional area of 564 mm² and weighed 15.0 N/m. One Warren side truss contained 59.9 m of tubing, giving a total member self-weight of 0.899 kN. I assigned half of each member’s weight to each of its two end joints. This placed downward loads on both the top and bottom joints, while the pedestrian load acted at the bottom joints.

<img src="{{ '/assets/images/bridge 2/IMG_0928.jpg' | relative_url }}" alt="Calculation of aluminum tube weight per meter and table of pedestrian load, member self-weight, and combined downward load at each group of Warren joints">

### Support reactions and member forces

The arrows on the diagram below show the member self-weight alone. Adding that weight to the 15.0 kN pedestrian load gave a total downward load of 15.9 kN on one side truss. Because the loading was symmetric, supports A and G each provided an upward reaction of 7.95 kN. The horizontal reaction at A was zero.

Using the updated reaction and both downward loads at joint A, I calculated 7.02 kN of compression in end diagonal AH and 2.22 kN of tension in bottom chord AB. By symmetry, end diagonal MG carried the same compression as AH.

<img src="{{ '/assets/images/bridge 2/IMG_0929.jpg' | relative_url }}" alt="Warren free-body diagram for member self-weight, followed by the combined-load support reactions and force balance at joint A">

### Yield, buckling, and deflection checks

The largest axial force occurred in top chord JK, which carried 7.96 kN in compression. Dividing that force by the tube area of 564 mm² gave a compressive stress of 14.1 MPa. The longer end diagonals AH and MG governed buckling. I also repeated the midspan deflection calculation using the updated member forces and the same 1.00 kN downward virtual load at joint D.

| Check | Governing location | Result with pedestrian load and member self-weight | Project requirement |
|---|---|---|---|
| Yielding | Top chord JK | Factor of safety of 6.73 | At least 2.00 |
| Buckling | End diagonals AH and MG | Factor of safety of 2.05 | At least 2.00 |
| Vertical deflection | Midspan joint D | 4.12 mm downward | At most 25.0 mm |

<img src="{{ '/assets/images/bridge 2/IMG_0930.jpg' | relative_url }}" alt="Final Warren calculations showing a yield factor of safety of 6.73, a buckling factor of safety of 2.05, and a downward midspan deflection of 4.12 mm">

The selected Warren truss met all three project criteria under the modeled combined load. Adding member self-weight increased midspan deflection from 3.88 mm to 4.12 mm and reduced the buckling factor of safety from 2.19 to 2.05. Buckling remained the governing check, with the end diagonals just above the required factor of safety of 2.00.

## Final design and engineering recommendations

<img src="{{ '/assets/images/bridge 2/IMG_0933.jpg' | relative_url }}" alt="Final Warren bridge showing the 12.0 m span, 2.00 m width, 3.00 m height, joint loads, and support reactions">

*Final Warren bridge under pedestrian load and truss-member self-weight. Cyan arrows show member weight at the upper joints. Pink arrows show combined loads at the deck joints. Each green vertical arrow represents a 7.95 kN upward support reaction.*

I recommend two aluminum Warren side trusses built from 50 × 50 × 3 mm square tubing. Together, their members weigh 183 kg, approximately 10.0% less than the aluminum Pratt alternative. With pedestrian loading and member self-weight included, the predicted midspan deflection was 4.12 mm, within the 25.0 mm limit.

Buckling of the end diagonals governed the design. Their factor of safety was 2.05 against the required 2.00. For the next design iteration, I would include the weight of the deck, floor beams, and connections, then recheck these diagonals.