Welcome to the smartMotors wiki!

Concept:
https://devpost.com/software/intelligent-motors

2017/09/03 Sunday, DMM.Akiba
Using customised motors (feedback motors) to give predictions.

The smart motor is designed to give a feedback analogue voltage corresponding to its current angle of the shaft.
The relation between the voltage and the angle should have been linear, but there was some internal motor error, which needs to be taken care of.

The analog feedback ranges from 1.6~1.7 V for angle 0 and, around 2.4 for angle 180.
These values when plotted also suggest that there is a linear relationship.
![](https://scontent-nrt1-1.cdninstagram.com/t51.2885-15/e35/21294995_168666253705744_6467351747043000320_n.jpg)

So we tried fitting a linear model and then calculate the error in predictions.
This error was found to be quadratic curve, so we fit another quadratic equation to predict error.
![](https://scontent-nrt1-1.cdninstagram.com/t51.2885-15/e35/21294480_123197978333210_3599166835812990976_n.jpg)

So not we can achieve quite good accuracy with prediction of the shaft angle with the feedback voltage.


Library for the filtered signal will be uploaded soon!
