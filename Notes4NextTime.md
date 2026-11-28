FOR NEXT TIME:

1. Find an LED driver than operates the same way your logic decoder works for easier wiring

2. Change the I2C lines so they're on the appropriate pins [done]

3. Don't need shutdown pin control for LED driver 

4. Better to have one interrupt enabled from the button demux. 

5. The rows aren't connected at all between the board and the MCU! Have to add 8 row pins for the button presses. [done on control board]

6. Make the ATMega328PB a normal 328P, and also make sure it's not a QFN package! [done]

7. See about using smaller JST connectors instead of ribbon cables. 

8. New, more stable USB-c recepticle [might not happen]

9. Use odd-even headers, not clockwise
