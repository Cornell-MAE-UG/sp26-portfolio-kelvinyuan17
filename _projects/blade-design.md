---
layout: project
title: "Wind Turbine Blade Design & Experimental Testing"
description: "Aerodynamic and structural design, additive manufacturing, and wind tunnel testing of a small-scale wind turbine."
image: /assets/images/blade-design-prototype.png
imagealt: "Blade CAD dimensions and assembled three-bladed turbine prototype"
technologies: [MATLAB, CAD, Aerodynamic Modeling, Structural Analysis, Additive Manufacturing, Experimental Testing]
---

<style>
img {
    max-width: 100%;
    height: auto;
    display: block;
    margin: 15px auto;
}

img.project-image {
    float: none !important;
    width: 100% !important;
    max-width: 100% !important;
    height: auto;
    margin: 15px auto !important;
}
</style>


## Project Overview

Our team designed and manufactured a small-scale, three-bladed wind turbine to maximize mechanical power output while satisfying geometric, rotational speed, and structural safety requirements. The blades were limited to a 6-inch span, a maximum design speed of 2,000 RPM, and a minimum factor of safety of 1.5.

## Design Process

We developed a MATLAB model using blade element momentum theory to predict aerodynamic forces, torque, and power output. After comparing airfoil profiles, we selected a modified SG6043 airfoil and varied the blade chord and pitch across 20 cross-sections to balance aerodynamic performance, structural integrity, and manufacturability. We evaluated bending and centrifugal stresses before generating the final CAD geometry and manufacturing the blades through 3D printing.

![Blade chord and pitch distributions]({{ '/assets/images/blade-chord-pitch.png' | relative_url }})

*Blade geometry: chord taper and pitch variation along the span.*

## Testing and Results

The assembled rotor was tested in a wind tunnel at three wind speeds, where we varied braking torque and recorded rotational speed and mechanical power. The turbine achieved a maximum measured power of 0.511 W at 1,815 RPM within the design speed limit. Comparing experimental results against numerical predictions revealed limitations in the aerodynamic model, highlighting the importance of representative input data and physical testing in the design process.

![Measured mechanical power versus rotational speed and interpolated power versus wind speed]({{ '/assets/images/blade-power-results.png' | relative_url }})

*Experimental power across three wind speeds. Points above 2,000 RPM characterize operation outside the design envelope.*

## My Contribution

I contributed to blade design, computational modeling, structural analysis, experimental testing, and interpretation of performance data. Through this project, I gained experience translating engineering requirements into a manufacturable design and using experimental results to identify opportunities for further improvement.
