
In the world of robotics and automation movement is always been a component. In the past there are really two forms of angular measurement, open loop systems and closed-loop systems. In an open loop system you would use some type of a stepper motor and digitally count the number of pulses and that number would be multiplied by some ratio that would give you some type of length. There is also closed loop systems which attach an encoder to driving mechanism that would feedback to the application the distance traveled. Open loop systems had the advantage of expense, fewer components meant fewer costs. The disadvantage in a closed loop system was that you are always using a “best guess” scenario on how far the unit traveled. Closed loop systems are by far the best way of ensuring accuracy and repeat-ability, but has the disadvantage of cost.

Traditional encoders use various methods including light interrupters and Hall effect sensors to describe positioning information. While these systems can be very accurate particulate matter can interfere with a light interrupter and Hall effect tended to not have as high resolution.  What we have here today is something far more convenient, accurate, and economic.  MikroElektronika has introduced the Magneto click as of this January and carried on the compact board is a Austria Micro Systems rotary position sensor.

What sets the Magneto apart is the contactless magnetic technology.  Not only does this sensor work with no contact with the magnet, but it also can reside above or below the chip.  What makes this even more incredible is the fact that it has 14bit resolution.  That means that you have 16384 positions every 360 degrees of movement.
```
    #include "magneto.h"
    void main()
    {
        while( 1 )
        {
            //TODO: The real magic goes here
        }
    }
```