# Step Attenuator 3
### Step Attenuator for Marconi 2955

To replace the original electro-mechanical Step Attenuator which suffers from wear of electro-mechnical components.

The board is mechanically compatible with the original Marconi step attenuator 

The MCU is normally in deep sleep mode (no clock) to prevent interference. It only wakes up when the MI2955 issues a command to change the attenuation setting.

100dB Attenuation is achieve with 5 x 20dB pads and a bypass for each pad.
Each pad/bypass combination is housed a shielded box made from Nickel Silver.

## Changes from Step Attenuator 2

V2 only achieved a 80dB attenuation at 1GHz (95dB @ 1MHz).  
The following steps were taken to improve RF leakage:  
- Buried Stripline for RF traces outside RF shield box
- Provision of RF shield boxes to be soldered to PCB
- Greater VIA density around RF traces
- RF shield box added around SMA connector pin

![PCB_V1.0](Doc/PCB_V1.0.png)  
![PAD_V1.0](Doc/PAD_V1.0.png)   