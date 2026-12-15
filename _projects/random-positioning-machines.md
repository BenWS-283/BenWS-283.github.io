---
title: "Random Positioning Machines"
excerpt: "Eight low-cost RPMs that simulate microgravity for space microbiology research."
date: 2026-08-15
header:
  teaser: /assets/images/RPM_image.jpg
  overlay_image: /assets/images/RPM_image.jpg
  overlay_filter: 0.4
author_profile: true
toc: false
classes:
  - wide
  - project-page
card_image: /assets/images/RPM_image.jpg
tools: "Fusion · 3D printing · TMC2209 · Arduino · QT PY2040"
title_color: "#e6eaee"
gallery:
  - url: /assets/images/RPM_image.jpg
    image_path: /assets/images/RPM_image.jpg
    alt: "Assembled RPM"
    title: "Assembled machine"
  - url: /assets/images/RPM_electronics.JPG
    image_path: /assets/images/RPM_electronics.JPG
    alt: "Arduino and TMC2209 wiring"
    title: "Control electronics"
  - url: /assets/images/RPM_culture_flasks.JPG
    image_path: /assets/images/RPM_culture_flasks.JPG
    alt: "RPM culture flasks in the lab"
    title: "Lab setup"
---

<div class="notice--info" markdown="1">
**Role:** Research Assistant, Santomartino Space-Microbiology Research Group, Cornell University

**Timeline:** May 2026 – Aug. 2026

**Tools:** Autodesk Fusion, 3D printing, Arduino, TMC2209 drivers, Nema 17 steppers
</div>

## Purpose

The research group is planning long term and large scale expiriments on how bacteria and fungi degrade plastic and PCB waste in space for space sustainability. Such expiriments require random positioning machines (RPMs) to expose microbes to simulated microgravity or partial gravity on Earth. 

#### Random Positioning Machines
A random positioning machine (RPM) rotates a sample about two axes, orienting the sample in all directions so that the average effect of gravity goes to 0 over time. This can be thought of as changing how gravity acts on a sample constantly so that the time averaged gravity vector goes to 0. 

![Random positioning machine picture]({{ site.baseurl }}/assets/images/RPM_generic.jpg){: style="width: 30%;"}

## Approach

My PI intially wanted more RPMs to run as many samples concurrently as possible. I suggested, and we agreed on, a different approach however, to make 8 RPMs with a modular design, allowing it to run several samples at once. This would give the lab the flexiblility to run many expiriments, involving many samples, all at once.

Additionally, my PI and I felt it would be important to be able to measure the simulated microgravity for future expiriments. 

I started by finding an open source RPM design called [OpenClino](https://github.com/wahabk/Clinostat) by Abdelwahab Kawafi that was inexpensive and easy to manufacture, using 3D printed and off the shelf parts. I based this decision off of its estimated cost, and its size - large enough for large petri dishes and 96 well plates, but just small enough to fit two into an incubator. 

After building one of these RPMs exactly as described in the original design and playing around and testing it, I was able to identify a lot of good aspects of the design, and a few parts I would modify for use by the lab. The most important modification, of course, would be to implement the modularity.

![Open Source Design Prototype]({{ site.baseurl }}/assets/images/RPM_prototype.jpg){: style="width: 30%;"}

## Solution

The solution I came up with was an inner frame that modules can be bolted onto. A module holds a anywhere from 6 to 24 of a specific type of sample container, depending on their size and type. I designed modules for two sizes of petri dishes, two sizes of conical tubes, two sizes of culture flasks, and a stack of 96 well plates. 

{% include photo-gallery.html id="gallery" size="small" %}

Another change I made was changing the motor mounts to be able to hold Nema 17 steppers of different torques more easily. I regret that I did not take a good picture of this, but the basic idea was to support the motors from below instead of from the back. 

Getting the tolerances of the modules correct was the most difficult part. I needed to hold samples, such as petri dishes, tight enough so that they don't move during use, but with enough tolerance to not damage them. For certain types of containers with more complicated geometries, I opted to use a thin strip of rubber to hold them in place on the RPM. 

![Rubber pieces used for tolerancing]({{ site.baseurl }}/assets/images/RPM_rubber.JPG){: style="width: 30%;"}

Rubber inserted to secure the backs of culture flasks just before loading. 

#### g-vector loggers

I built 8 g-vector loggers I built were based on a design by Professor Nils Averesch of the University of Florida. These measure orientation and acceleration and angular velocity in all 3 axes, and store this data on a microSD. In firmware, a mean resultant length (MRL) is calculated over a rolling window. An MRL close to 0 indicates a perfectly isotropic, uniform microgravity. The frequency at which data is collected and the MRL window can both be adjusted in firmware. 

It was important these were battery powered, and small enough to be placed anywhere on an RPM that is loaded with samples. These were built using an Adafruit QT PY 2040 microcontroller, an Adafruit BNO055 IMU, a microSD card reader board, and a battery/charger board soldered back to back. 


![g-vector-logger]({{ site.baseurl }}/assets/images/g-vector-logger.JPG){: style="width: 30%;"}

A g-vector logger and LiPo battery. Each board in the stack is slightly larger than a quarter. 

## Results

I started testing immediately after putting the first machine together. As I kept building machines, I started letting them run overnight and for days and eventually weeks at a time. There was always the occasional adjustment to make - a loose belt or nut here or there, but the tests uncovered a couple systemic problems. 

The biggest of these was that after a day of use, occansionally the a4988 stepper motor controllers I was using would overheat. The fix here was swapping these out for more modern TMC 2209 motor controllers. The drawback though, was a small redesign of the circuitry, and a higher cost per machine. 

![Circuitry]({{ site.baseurl }}/assets/images/RPM_circuit.png){: style="width: 30%;"}

Some other changes that needed to be made based on testing were increasing the size of walls on the sides of pulleys, and gluing bearings into place in pulleys. 

#### Documentation

I made a repository for the lab to keep track of the build and use procedures for the RPMs and g-vector loggers, and as a place to keep files. 

I tried to make this as detailed as possible so anyone, even without mechanical engineering experience, could understand. I included detailed circuit diagrams, mechanical assembly steps, STL and step files, and all necessary Arduino and Python code. 

![Documentation]({{ site.baseurl }}/assets/images/Github_image.png)
