# Disable Warnings in BALL
 
## C++
{{{
#!cpp

// Disable
Log.warn().disableOutput();
BALL::AssignChargeProcessor chp(chargefilename);
S.apply(chp);

// Enable
Log.warn().enableOutput();

}}}