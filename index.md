---
layout: splash
permalink: /
title: "Ben Sedran"
excerpt: "Mechanical engineering and computer science at Cornell | Space systems and robotics"
gallery:
  - image_path: /assets/images/RPM_image.jpg
    alt: "Random positioning machine for microgravity simulation"
    title: "Random Positioning Machines"
  - image_path: /assets/images/alarm_clock_side.jpg
    alt: "Custom digital alarm clock in plywood enclosure"
    title: "Digital Alarm Clock"
  - image_path: /assets/images/octodrone.jpg
    alt: "Octocopter drone nearly ready for test flight"
    title: "Octocopter drone in progress"
---

<section class="home-hero">
<img class="home-hero__photo" src="{{ '/assets/images/profile.jpg' | relative_url }}" alt="Ben Sedran">
<div class="home-hero__text">
<h1>Ben Sedran</h1>
<p class="home-hero__subtitle">Mechanical engineering and computer science at Cornell<br>Space systems and robotics</p>
<div class="home-hero__buttons">
<a class="btn btn--primary btn--large" href="{{ '/projects/' | relative_url }}">View Projects</a>
<a class="btn btn--inverse btn--large" href="{{ '/about/' | relative_url }}">About Me</a>
</div>
</div>
</section>

## Objective and Background

Mechanical engineering and computer science junior at Cornell, skilled in prototyping, testing, and documenting multi-discipline projects seeking an engineering internship/co-op to learn more about how professional, important solutions are created and to grow as engineer.

This summer I built eight random positioning machines for a space-microbiology lab to simulate microgravity for expiriments on plastic degredation by bacteria and fungi in microgravity. I'm now designing a carbon fiber and PLA octocopter drone to put out fires on the Cornell University Autonomous Drone team. This site collects the projects, with design decisions, results, and files.

Outside of class I am a player and equipment manager for Cornell Club Water Polo, and I play chess in my free time. I worked as a pool supervisor and swim instructor for several years, which I wholeheartedly enjoyed. This gave me a chance to learn grow as a leader and learn to effectively communicate with lots of different people. 

## Featured Projects

<div class="home-gallery">
{% for item in page.gallery %}
<figure class="home-gallery__item">
<img src="{{ item.image_path | relative_url }}" alt="{{ item.alt }}">
<figcaption>{{ item.title }}</figcaption>
</figure>
{% endfor %}
</div>

[View Projects]({{ site.baseurl }}/projects/){: .btn .btn--primary .btn--large }
[Read more about me]({{ site.baseurl }}/about/){: .btn .btn--primary }
[Resume (PDF)]({{ site.baseurl }}/assets/files/Portfolio_Ben_Sedran_Resume.pdf){: .btn .btn--info }
[LinkedIn](https://www.linkedin.com/in/ben-sedran-b151593a5){: .btn .btn--info }

## Tools and Technologies

I learned many of these skills in classes, but built a better understanding of these skills by applying them to actual projects.  

| Area | Tools | Used in |
|------|-------|---------|
| CAD / Analysis| Autodesk Fusion, Onshape, MATLAB and Simulink | RPMs, drone |
| Embedded / electronics | Arduino, RP2040, DS3231 RTC, I2C, Nema 17 steppers, soldering | RPMs, g-vector loggers, alarm clock |
| Programming | C, C++, Python, Java, OCaml, RISC-V Assembly | Alarm clock, RPMs, coursework |
| Fabrication | 3D printing, manual lathe and mill, woodworking | All projects |
| Version control and docs | Git, GitHub, Linux | RPM documentation repo, this portfolio |

**Currently learning:** FEA using ANSYS and Simscale
{: .notice--info}