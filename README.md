# Li-Fi audio communication
Reconstructed design documentation for analog audio over visible light. Original breadboard measurements and photos are unavailable.
## Signal path
Audio source → AC coupling and transistor bias → BC547 LED current modulation → free-space optical path → solar panel → AC coupling → LM386 amplifier → speaker.
Use a low-voltage current-limited supply, LED series resistor sized for the LED rating, and common ground on each respective circuit. See docs/design.md and docs/test-plan.md. This is a proposed reconstruction, not a verified schematic.
