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

![FBD of bridge]({{ "/assets/images/FBD.png" | relative_url }})}

Static equilibrium analysis was then performed on each pin. Self-weight was neglected in this initial analysis since I didn't yet have a baseline area for the cross section of each member. The max weight was noted to be 9.00 kN in compression.

![FBD of bridge]({{ "/assets/images/pins-no-self-weight.png" | relative_url }})}


For a class, we were asked to CAD a complex object. This design was...Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut nec accumsan leo. Pellentesque ornare orci enim, vitae vestibulum nibh rutrum in. Donec pharetra risus nec ipsum fringilla, et mattis tortor auctor. Duis tortor ante, posuere ut odio a, scelerisque interdum purus. Aenean faucibus luctus est, sed bibendum tellus. 

Nulla et magna urna. Morbi a ipsum sollicitudin, rhoncus risus volutpat, ultricies nunc. Quisque mollis finibus ante id imperdiet. Quisque vehicula elit sit amet felis facilisis fermentum.

![Shaded rendering of earlier version]({{ "/assets/images/radio-machine.jpg" | relative_url }}){: .inline-image-r style="width: 200px"}

Nulla et magna urna. Morbi a ipsum sollicitudin, rhoncus risus volutpat, ultricies nunc. Quisque mollis finibus ante id imperdiet. Quisque vehicula elit sit amet felis facilisis fermentum.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

I was inspired by this old radio when I made this rendering:

![Photo of old radio]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.
