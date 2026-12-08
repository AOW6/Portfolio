---
layout: project
title: "Ithaca Pedestrian Bridge"
description: "A Warren truss saves 20.4 kg of aluminum across two side trusses while meeting the strength and deflection targets for a 12 m pedestrian bridge."
technologies:
  - Structural mechanics
  - Truss design
  - Virtual work
featured: true
permalink: /projects/ithaca-pedestrian-bridge/
image: "/assets/images/bridge/design.png"
imagealt: "Dimensioned Warren truss elevation, bridge plan and square aluminum tube section"
---

## Design objective

For ENGRD 2020, I compared two ways to span a 12 m gorge with a 2 m wide pedestrian bridge. Both designs use two symmetric, 3 m high side trusses with straight members, idealized pin joints, a pin at A and a roller at G. The project requires a factor of safety of at least **2.00** and limits vertical deflection to **25.0 mm**. I chose the lighter Warren layout and verified it under the specified pedestrian load and the weight of its own members.

## From sketches to member forces

I divided the span into six 2 m panels. The Pratt uses vertical members and diagonals that slope toward midspan. The Warren offsets its upper joints by 1 m, forming triangular panels with diagonals √10 m long. Its 13 joints, 23 members and three support reactions give 26 equilibrium unknowns for 26 joint equations. The triangulated layout provides in-plane stability.

The 30 kN uniform pedestrian load splits equally between the two sides. On one truss, each interior lower joint takes 2.50 kN and each end takes 1.25 kN because it supports half a panel. This gives a 7.50 kN upward reaction at each end. I solved the member forces using joint equilibrium and used symmetry to obtain the forces on the other half.

<details><summary>Concept sketches, load diagrams and joint equilibrium · pages 1–14</summary>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-01.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 1"><figcaption>Calculation notebook · page 1</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-02.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 2"><figcaption>Calculation notebook · page 2</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-03.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 3"><figcaption>Calculation notebook · page 3</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-04.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 4"><figcaption>Calculation notebook · page 4</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-05.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 5"><figcaption>Calculation notebook · page 5</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-06.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 6"><figcaption>Calculation notebook · page 6</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-07.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 7"><figcaption>Calculation notebook · page 7</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-08.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 8"><figcaption>Calculation notebook · page 8</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-09.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 9"><figcaption>Calculation notebook · page 9</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-10.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 10"><figcaption>Calculation notebook · page 10</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-11.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 11"><figcaption>Calculation notebook · page 11</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-12.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 12"><figcaption>Calculation notebook · page 12</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-13.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 13"><figcaption>Calculation notebook · page 13</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-14.jpg' | relative_url }}" alt="Concept sketches, load diagrams and joint equilibrium, handwritten page 14"><figcaption>Calculation notebook · page 14</figcaption></figure>
</details>

## Material and cross-section selection

I compared aluminum, structural steel and titanium using the course material properties. Dividing yield strength by two gave allowable normal stresses of 47.5, 125 and 415 MPa, respectively. After screening the minimum areas for axial yielding, I compared a common 50 × 50 × 3 mm hollow square section. Its 44 mm internal width gives an area of 564 mm² and a second moment of area of 208,492 mm⁴.

| Material | Mass of both Pratt side trusses | Mass of both Warren side trusses | Estimated Warren material cost |
| --- | ---: | ---: | ---: |
| Aluminum | 203.7 kg | 183.3 kg | $916 |
| Structural steel | 590.8 kg | 531.5 kg | $797 |
| Titanium | 355.5 kg | 319.8 kg | $22,389 |

The cost estimates use the unit prices implied by the extended costs on notebook page 17: $5.00/kg for aluminum, $1.50/kg for steel and $70.00/kg for titanium. The aluminum and steel unit-price labels on that handwritten page are swapped. These are project estimates for the truss stock. Aluminum reduced the Warren's member mass by about 65.5% relative to steel for about $119 more, so I carried aluminum forward.

<details><summary>Member sizing, tube section and cost calculations · pages 15–17</summary>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-15.jpg' | relative_url }}" alt="Member sizing, tube section and cost calculations, handwritten page 15"><figcaption>Calculation notebook · page 15</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-16.jpg' | relative_url }}" alt="Member sizing, tube section and cost calculations, handwritten page 16"><figcaption>Calculation notebook · page 16</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-17.jpg' | relative_url }}" alt="Member sizing, tube section and cost calculations, handwritten page 17"><figcaption>Calculation notebook · page 17</figcaption></figure>
</details>

## Comparing the trusses

| Aluminum design, pedestrian loading | Pratt | Warren |
| --- | ---: | ---: |
| Members per side | 25 | 23 |
| Tube length per side | 66.63 m | 59.95 m |
| Midspan deflection | 4.27 mm | 3.88 mm |
| Minimum member buckling factor of safety | 2.56 | 2.19 |

I calculated the two-side mass as twice the tube length per side times the cross-sectional area and density. The Warren saved **20.4 kg**, about **10.0%**, across the two side trusses. The Pratt had a larger buckling margin. Both met the preliminary limits, so I selected the Warren and added its self-weight for final verification.

<details><summary>Unit-load calculations and buckling comparison · pages 18–24</summary>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-18.jpg' | relative_url }}" alt="Unit-load calculations and buckling comparison, handwritten page 18"><figcaption>Calculation notebook · page 18</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-19.jpg' | relative_url }}" alt="Unit-load calculations and buckling comparison, handwritten page 19"><figcaption>Calculation notebook · page 19</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-20.jpg' | relative_url }}" alt="Unit-load calculations and buckling comparison, handwritten page 20"><figcaption>Calculation notebook · page 20</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-21.jpg' | relative_url }}" alt="Unit-load calculations and buckling comparison, handwritten page 21"><figcaption>Calculation notebook · page 21</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-22.jpg' | relative_url }}" alt="Unit-load calculations and buckling comparison, handwritten page 22"><figcaption>Calculation notebook · page 22</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-23.jpg' | relative_url }}" alt="Unit-load calculations and buckling comparison, handwritten page 23"><figcaption>Calculation notebook · page 23</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-24.jpg' | relative_url }}" alt="Unit-load calculations and buckling comparison, handwritten page 24"><figcaption>Calculation notebook · page 24</figcaption></figure>
</details>

## Final verification with member self-weight

One Warren side truss weighs 0.899 kN. I applied half of each member's weight at each of its end joints. This adds 0.0387 kN at A and G, 0.0624 kN at H and M, and 0.0774 kN at each remaining joint. Each support reaction becomes 7.95 kN. At A, vertical equilibrium gives a 7.02 kN compressive force in AH. Horizontal equilibrium then gives 2.22 kN of tension in AB.

| Member pairs | Combined axial force, kN (positive = tension) |
| --- | ---: |
| AB, FG | +2.22 |
| BC, EF | +5.76 |
| CD, DE | +7.53 |
| HI, LM | −4.42 |
| IJ, KL | −7.07 |
| JK | −7.96 |
| AH, MG | −7.02 |
| HB, FM | +6.96 |
| BI, LF | −4.24 |
| IC, EL | +4.16 |
| CJ, KE | −1.44 |
| JD, DK | +1.36 |

**Yielding.** JK has the greatest axial force magnitude. Dividing its 7.96 kN compression by the section area gives 14.1 MPa, below the 47.5 MPa allowable stress. The yield factor of safety is 6.73.

**Buckling.** For pin-ended members, the Euler load is π²EI/L². The 3.16 m end diagonals AH and MG each have a critical load of 14.4 kN. Dividing by 7.02 kN gives **2.05**, the governing factor of safety. JK carries more compression but has a shorter 2 m unsupported length.

**Deflection.** I applied a 1 kN virtual load downward at D. For each member I multiplied its real axial force by its virtual axial force and its length, divided by EA and the virtual load, and added the contributions. The maximum vertical joint displacement is **4.12 mm downward at D**, within the 25.0 mm limit.

<details><summary>Self-weight and final checks · pages 25–27</summary>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-25.jpg' | relative_url }}" alt="Self-weight and final checks, handwritten page 25"><figcaption>Calculation notebook · page 25</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-26.jpg' | relative_url }}" alt="Self-weight and final checks, handwritten page 26"><figcaption>Calculation notebook · page 26</figcaption></figure>
<figure><img loading="lazy" src="{{ '/assets/images/bridge/notes-27.jpg' | relative_url }}" alt="Self-weight and final checks, handwritten page 27"><figcaption>Calculation notebook · page 27</figcaption></figure>
</details>

[Open the full-size dimensioned drawing]({{ '/assets/images/bridge/design.png' | relative_url }})

## Engineering recommendation

I recommend the Warren layout with identical 50 × 50 × 3 mm aluminum tubes for the planar design. The drawing above uses 2.00 m between the truss centerlines. The calculated 183.3 kg covers both side trusses. Deck, transverse framing, connections and lateral bracing would require separate design and mass estimates. Because the end-diagonal buckling factor is close to 2.00, their effective length and restraint deserve particular attention in further design.

## AI use and verification

ChatGPT assisted with the design comparisons, combined-load member-force and virtual-work tables, drawing preparation, and organization of this page. Representative prompts included “how do u get the Real N”, “ok now do the final verifications then” and “do to 3 sig figs”. The initial comparison used pedestrian loading. After reviewing the full assignment, the selected Warren truss was checked again with member self-weight assigned to its joints. Pages 25–27 document the joint loads, support equilibrium, joint A calculation and final checks. Joint A provides a hand check on the reported AH and AB forces. The complete handwritten working is reproduced in the sections above.
