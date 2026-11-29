# Plasma cutting

Preferred settings, pierce delay and feed rate:

 * **1mm steel:** P0.25 F4000
 * **2mm steel:** P0.5 F1000
 * **3mm steel:** P1.5 F500

I suggest lead-in of 5mm and lead-out of 1mm. Excessively long
lead-out can cause the arc to stretch and damage the nozzle.

Pierce delay is on top of a 0.1 second delay for switching off pilot
arc.

Torch-on code:

    M64 P0
    M3 S1
    G4 P0.1
    M65 P0

"M64 P0" enables the pilot arc circuit and "M65 P0" disables it
again. This stops the pilot arc lighting intermittently mid-cut,
wasting power and damaging the nozzle.

And you want a 10-second pause between ignitions to allow for
post-flow to switch off. (`G4 P10.0`).

https://www.youtube.com/watch?v=GkXPY5bzlzo

And some things to bear in mind:

The gantry wobbles up and down by I guess a good few mm as it travels
along X, I think this is due to bits of dust etc. stuck to the bearing
wheels. This could potentially be mitigated by putting a rail along the
front of the machine that the gantry rests on.

We may want to build an arrangement to allow hopping up in Z for
piercing at a higher position than cutting. Could use a solenoid to
apply the upward force, with a flexure for movement, and an adjustable
stop to set how far it goes up.
