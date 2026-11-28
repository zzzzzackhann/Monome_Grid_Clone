FOR NEXT TIME:

1. Find an LED driver than operates the same way your logic decoder works for easier wiring [for a future update]

2. Change the I2C lines so they're on the appropriate pins [done]

3. Don't need shutdown pin control for LED driver [done, routed it to reset button]

4. Better to have one interrupt enabled from the button demux [demux has no interrupts, and LED driver INT doesn't work in "mode" you're using]

5. The rows aren't connected at all between the board and the MCU! Have to add 8 row pins for the button presses. [done on control board]

6. Make the ATMega328PB a normal 328P, and also make sure it's not a QFN package! [done]

7. See about using smaller JST connectors instead of ribbon cables. [done]

8. New, more stable USB-c recepticle [for now just use the ones you have] 

9. Use odd-even headers, not clockwise [for next time]

10. change the test points into ones with holes and get the other kind of pogo pins for programming

11. Redo placement and wiring on control board
