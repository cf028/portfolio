---
layout: project
title: ARG27 Protective Structures
description: Designing roll hoops, mounts, and front protection for Cornell Racing’s Formula SAE monocoque.
technologies:
  - Autodesk Inventor
  - Structural Design
  - Manufacturing Planning
featured: true
order: 1
permalink: /projects/protective-structures/
image: /assets/images/protective-structures/slide-04-image-1.png
imagealt: CAD view of the Cornell Racing monocoque with front and main roll hoops, braces, and front protection installed.
---

<style>
.protective-structures figure { margin: 2rem 0; }
.protective-structures figure img { display:block; width:100%; max-height:540px; object-fit:contain; background:#050505; border:1px solid rgba(255,112,138,.17); border-radius:6px; }
.protective-structures figcaption { color:#c4bec2; font-size:.875rem; line-height:1.6; margin-top:.65rem; }
.protective-structures .cad-pair { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:1rem; align-items:start; }
.protective-structures .cad-pair figure { margin:1rem 0; }
.protective-structures .cad-pair img { height:300px; }
@media(max-width:640px) { .protective-structures .cad-pair { grid-template-columns:1fr; } .protective-structures .cad-pair img { height:auto; max-height:400px; } }
</style>

<div class="protective-structures" markdown="1">

## Project overview

For Cornell Racing’s ARG27 car, I worked on the protective structures around the driver and at the front of the monocoque. The design included the main and front roll hoops, shoulder harness bar, hoop mounts and braces, anti-intrusion plate, and impact attenuator assembly.

The main challenge was fitting these assemblies to the new monocoque geometry while meeting the design review’s structural requirements and reducing weight. Mounting space also had to accommodate the accumulator and other systems attached to the roll hoop assembly.

[Download the design review presentation (PowerPoint)]({{ '/assets/downloads/arg27-protective-structures-fdr.pptx' | relative_url }})

## My work

I developed the protective-structure CAD assemblies, revised the mounting geometry, and planned how the parts would be manufactured and integrated into the monocoque. The final design review brought together the geometry checks, changes from ARG26, assembly approach, and remaining fabrication milestones.

## Roll hoop assembly

The roll hoop assembly provides rollover protection and supports the shoulder harness bar and other mounted systems. Its layout depends on the driver position, the rollover protection envelope, the hoop-brace geometry, and the available mounting locations on the tub.

<figure>
  <a href="{{ '/assets/images/protective-structures/slide-06-image-1.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/protective-structures/slide-06-image-1.png' | relative_url }}" alt="CAD assembly of the main roll hoop, braces, shoulder harness bar, mounts, and separate front roll hoop." loading="lazy"></a>
  <figcaption>Roll hoops, bracing, shoulder harness bar, and mounting hardware from the design review.</figcaption>
</figure>

### Geometry checks

The review used rules-driven geometry checks and the Structural Equivalency Spreadsheet (SES). These are the criteria recorded in the presentation:

| Design-review check | Criterion used | Recorded design value |
|---|---|---|
| Helmet clearance to the rollover protection envelope | At least 50 mm | 64.21 mm |
| Included angle between the main hoop and its braces | At least 30° | Checked during CAD development |
| Hoop bend radius, measured at the tube centerline | At least 3 times the tube outside diameter | Used as a geometry constraint |
| Impact attenuator position | Bottom leading edge no more than 175 mm above the specified lower structure reference | 167.386 mm shown in the review |

The presentation includes the corresponding rule excerpts and an SES screenshot in its appendix.

## Main roll hoop mount revisions

The ARG26 assembly used three main roll hoop mounts per side. For ARG27, I revised the arrangement to use two mounts per side, carrying forward the earlier top and bottom mount concepts with different spacing. A later iteration extended the bottom mount by 5 mm in the negative x direction to improve the SES passing margin.

<div class="cad-pair">
  <figure>
    <a href="{{ '/assets/images/protective-structures/slide-11-image-1.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/protective-structures/slide-11-image-1.png' | relative_url }}" alt="ARG26 main roll hoop tube with three mounting brackets." loading="lazy"></a>
    <figcaption>ARG26: three mounts per side.</figcaption>
  </figure>
  <figure>
    <a href="{{ '/assets/images/protective-structures/slide-11-image-2.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/protective-structures/slide-11-image-2.png' | relative_url }}" alt="ARG27 main roll hoop tube with two mounting brackets." loading="lazy"></a>
    <figcaption>ARG27: revised spacing with two mounts per side.</figcaption>
  </figure>
</div>

<figure>
  <a href="{{ '/assets/images/protective-structures/slide-11-image-4.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/protective-structures/slide-11-image-4.png' | relative_url }}" alt="Close-up CAD view of a two-bolt main roll hoop mounting bracket." loading="lazy"></a>
  <figcaption>Mount detail showing the bolted connection to the hoop assembly.</figcaption>
</figure>

The brace-mount tube also went through several geometry revisions. These changes were considered alongside the mount layout and connections rather than treating each part as an isolated component.

## Front protection

The front assembly combines an anti-intrusion plate, impact attenuator, and cross brace. The plate provides a barrier at the footwell, while the attenuator is intended to absorb crash energy through deformation. The assembly transfers its loads into the front bulkhead and the rest of the monocoque.

<figure>
  <a href="{{ '/assets/images/protective-structures/slide-08-image-1.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/protective-structures/slide-08-image-1.png' | relative_url }}" alt="Front protection CAD assembly showing the impact attenuator attached to the anti-intrusion plate." loading="lazy"></a>
  <figcaption>Impact attenuator and anti-intrusion plate assembly.</figcaption>
</figure>

The ARG27 anti-intrusion plate has a revised outline and mounting pattern to suit the new front bulkhead. Its mounting geometry also has to accommodate the nose cone.

<figure>
  <a href="{{ '/assets/images/protective-structures/slide-19-image-1.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/protective-structures/slide-19-image-1.png' | relative_url }}" alt="Front bulkhead CAD view with the anti-intrusion plate and impact attenuator positioned on the monocoque." loading="lazy"></a>
  <figcaption>Front protection positioned on the monocoque bulkhead.</figcaption>
</figure>

## Manufacturing and integration plan

| Assembly | Planned manufacturing or installation |
|---|---|
| Main hoop, front hoop, and shoulder harness bar | Send drawings to VR3 Engineering; complete the associated welding in house |
| Hoop mounts | Manufacture in house |
| Anti-intrusion plate | Send drawings to Xometry |
| Impact attenuator | Purchase a standardized aluminum-honeycomb unit |
| Front roll hoop | Laminate into the monocoque |
| Main roll hoop | Mount to the inside of the monocoque |
| Front protection | Bolt the plate to the front bulkhead and bond the attenuator to the plate |

The main hoop position was coordinated with the accumulator space. Its integration also included rear-wing tabs, head-restraint mounts, and tabs for other vehicle systems.

<div class="cad-pair">
  <figure>
    <a href="{{ '/assets/images/protective-structures/slide-17-image-1.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/protective-structures/slide-17-image-1.png' | relative_url }}" alt="Main roll hoop and brackets integrated with the monocoque in CAD." loading="lazy"></a>
    <figcaption>Main hoop mounting and packaging inside the monocoque.</figcaption>
  </figure>
  <figure>
    <a href="{{ '/assets/images/protective-structures/slide-18-image-1.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/protective-structures/slide-18-image-1.png' | relative_url }}" alt="Front roll hoop positioned within the composite monocoque wall." loading="lazy"></a>
    <figcaption>Front hoop positioned for lamination into the tub.</figcaption>
  </figure>
</div>

## Design review and next steps

At the review stage, the project had progressed through CAD development, design revisions, supplier discussions, and the start of mount machining. The remaining plan covered outsourced parts, further machining, welding, front-hoop lamination, and final main-hoop installation.

This page documents the design-review stage. The manufacturing and installation plan above describes the work scheduled in the presentation.

## Source

Charlotte Filer, *ARG27 FDR — Protective Structures*, 27-slide design review. Geometry checks: slides 5, 7, 9, 26–27. Mount revisions: slides 11–12. Manufacturing and integration: slides 15–19. Timeline: slide 22. All CAD images on this page are from that presentation.

[Download the complete presentation]({{ '/assets/downloads/arg27-protective-structures-fdr.pptx' | relative_url }})

</div>
