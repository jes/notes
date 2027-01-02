# Plasma cutting

Preferred settings, pierce delay and feed rate:

 * **1mm steel:** P0.5 F4000 *(before changes to machine)*
 * **2mm steel:** P0.75 F1000 *(before changes to machine)*
 * **3mm steel:** P1.5 F500 *(before changes to machine)*
 * **4mm steel:** P?? F650 with 1mm standoff
 * **5mm steel:** P1.5 F650 with 1mm standoff, 3mm pierce

I suggest lead-in of 5mm and lead-out of 1mm. Excessively long
lead-out can cause the arc to stretch and damage the nozzle.

Pierce delay is on top of a 0.25 second delay for switching off pilot
arc.

Torch-on code:

    M65 P0
    M3 S1
    G4 P0.25
    M64 P0

"M65 P0" enables the pilot arc circuit and "M64 P0" disables it
again. This stops the pilot arc lighting intermittently mid-cut,
wasting power and damaging the nozzle.

And you want a 8-second pause between ignitions to allow for
post-flow to switch off. (`G4 P8.0`).

https://www.youtube.com/watch?v=GkXPY5bzlzo
