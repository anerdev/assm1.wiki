If you downloaded the libraries from this repository, don't follow this tutorial.
If you downloaded the libraries from the creators website, follow this tutorial !

When you download the libraries from the creators website, they are already configured for work with "assm1.ino".

You need only to modify the "GSMSHIELD" library, because is pre-configured for work with [Arduino Uno](http://arduino.cc/en/main/arduinoBoardUno), but for this project you need to use and [Arduino Mega 2560](http://arduino.cc/en/Main/ArduinoBoardMega2560) for the much RAM space.

---

Open the "GSMSHIELD" library:

Edit "GSM.h":
- comment the line 4;
- uncomment line 5;

The result must be:

    //#define UNO
    #define MEGA

Edit "HWSerial.h"
- uncomment line 1;

The result must be:

    #define MEGA