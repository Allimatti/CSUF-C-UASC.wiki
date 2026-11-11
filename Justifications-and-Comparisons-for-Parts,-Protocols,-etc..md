- Ideally we would not use a superloop because some components could take longer to send data back than others, and update signals would therefore be skipped.
- Dr. Faller suggested using either interrupts or parallel processing/threading.
- We could use a hybrid setup where we implement components that are not time sensitive in the superloop, and time-sensitive ones with the other alternatives.

# Parts List

- x2 Ultrasonic sensors:
* One on the front of the drone, one spare
* Ameen already has one, Mark also has one; we could see about borrowing the other four from CS404 before buying them.
- M.2 HAT adapter
* Will need to connect to the PCI-E port so we that can connect the BrainChip to the Raspberry Pi.