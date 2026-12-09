A note for anyone who wants to rebuild or extend this system
There is a minor discrepancy exists between the two parts of the code in this repository. One part is the SysML Server in the Rhapsody model. The other part is the code that runs on the Raspberry Pi (serialServerV3.txt).
When a hardware output changes, the Pi sends a short message to the SysML Server. The message is the pin number followed by the new state (1 for high, 0 for low). For example, "50" means pin 5 has gone low.
An earlier version of the Pi code read the hardware outputs on WiringPi pins 5 to 9. The SysML Server was written for these pin numbers. A later version of the Pi code moved to WiringPi pins 21 to 25. Only the SysML Server (using pins 5 to 9) and the later Pi code (using pins 21 to 25) are still available.
Because of this, the pin numbers in the "String sent" lines of Listing 1 in the paper have been reduced by 16 to match the SysML Server. For example, "211" is shown as "51". Listing A1 in the paper also shows the pin list from the earlier version, {5, 6, 7, 8, 9}.
There are two simple ways to fix this:
In serialServerV3.txt, change the gpioPinsIN list to {5, 6, 7, 8, 9} and connect the wires to those pins on the Pi. If you use a different board, you will probably need to change these numbers anyway.
Or keep the wiring as it is and subtract 16 from the pin number before it is sent. To do this, change the line
std::string pinNo = std::to_string(gpioPinsIN[i]);
to
std::string pinNo = std::to_string(gpioPinsIN[i] - 16);
