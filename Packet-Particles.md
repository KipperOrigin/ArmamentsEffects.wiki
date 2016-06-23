**Effects are set up as (PacketParticle/PacketParticles) (Particle) (Particle Spread) (offset x) (offset y) (offset z) (spread x) (spread y) (spread z) (material) (timer) (delay) (permanent)**

You only need to put Particle and Particle Spread. However the rest of the options will provide more customization.

* Particle - Used to determine what type of particle is used
* Particle Spread - Used to determine how the particle will act, whether it stay still or move (GL with figuring out how all these work) Note: Explosion_Normal will set it to a single particle. This is the assumption that it's because the value is 0.
* offset x/y/z - Determines the origin of the particle relative to the location of the arrow. These can be any numbers with decimals, or an X to skip.
* spread x/y/z - Determines how far the particles will spawn away from it's origin. These can be any numbers with decimals, or an X to skip.
* Material - Only used for Block_Crack Block_Dust and Item_Crack particles. Use an x to skip.
* Timer - How many ticks before each particle will play.
* Delay - How many ticks before the particle effect will start playing.
* Permanent - Will make the particle stay after the arrow hits the ground. This will give you a message 'taskId = #' you can use this number with [Kill Particles](https://github.com/KipperOrigin/ArmamentsEffects/wiki/Kill-Particles) to end this particle.


[Particles/Particle Spreads](https://docs.google.com/document/d/1x7vSfkMwEc-LuQ_1YKI7j6PaYH1rI83QINq1Ka8gYPE/edit?usp=sharing)

[Materials](https://docs.google.com/document/d/1plxsIlF7yrh93By7BQKuxaypbTjjmbmqVuBLtytIAvQ/edit?usp=sharing)