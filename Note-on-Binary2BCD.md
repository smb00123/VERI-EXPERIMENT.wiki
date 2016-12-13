# Binary2BCD - Shift and Add 3

#**Example** 

8 bit HEX (8'hFF) - BCD (255)

__*N.B*__ Values in binary same for <=9, otherwise correction needs to be made by +6
(Adding 6 ensures that there will be a carry forward to the *next* BCD) 

##**Why add 3?**

We add 3 if the number is **greater or equal** 5. (3<< = 6)

0111 ->1010 (7+3 = 10)

This way after left shifting the number is always <10.

![](https://cloud.githubusercontent.com/assets/2521843/21119335/04a5b7cc-c0ba-11e6-89ed-8a717dbb3e16.PNG)



