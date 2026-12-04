# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |kishore M | **Reg. No.:** |26018369 |
|---|---|---|---|
| **Date:** |3/12/2026 | **Batch / Section:** |19EE305-260DJ121 |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1599" height="914" alt="image" src="https://github.com/user-attachments/assets/461e42f9-38d6-4564-bf6d-cb557fb1d906" />

### Half wave rectifier with filter

<img width="1600" height="694" alt="image" src="https://github.com/user-attachments/assets/2471e447-dca3-4a5f-89d2-89e58a187666" />
<img width="1600" height="498" alt="image" src="https://github.com/user-attachments/assets/29389e1d-709a-4090-8aa9-7def5cb78d2b" />

### Full wave bridge rectifier without filter

<img width="1600" height="748" alt="image" src="https://github.com/user-attachments/assets/0f4c747e-9912-4eda-bdff-92ce96f68ac3" />

### Full wave bridge rectifier with filter

<img width="1600" height="720" alt="image" src="https://github.com/user-attachments/assets/aaded05b-8fd8-43f1-931c-ca47e7fb181f" />
<img width="1599" height="707" alt="image" src="https://github.com/user-attachments/assets/ab0e87df-6d26-4ffc-bf33-b2e3378e0c51" />

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="953" height="560" alt="Screenshot 2025-12-25 193836" src="https://github.com/user-attachments/assets/f31fdc64-5644-4e62-ad2e-4672628f54ea" />

<img width="959" height="560" alt="Screenshot 2025-12-25 201029" src="https://github.com/user-attachments/assets/6e76ad28-4f05-4b62-9490-2f581d1fe755" />

### Half wave rectifier with filter – waveform

<img width="1055" height="687" alt="image" src="https://github.com/user-attachments/assets/fa196b27-9e92-4fbd-bf16-2a24932d5156" />
<img width="758" height="398" alt="image" src="https://github.com/user-attachments/assets/de111d1f-c232-4383-b263-ef309364a63e" />

### Full wave bridge rectifier without filter – waveform

<img width="957" height="558" alt="Screenshot 2025-12-25 201332" src="https://github.com/user-attachments/assets/24839701-4b86-4a91-b44f-f95977689e68" />


<img width="955" height="557" alt="Screenshot 2025-12-25 195848" src="https://github.com/user-attachments/assets/80fd57ed-bccf-4740-8f48-40da665fa97a" />

### Full wave bridge rectifier with filter – waveform

<img width="1906" height="960" alt="Screenshot 2026-11-25 160650" src="https://github.com/user-attachments/assets/2e921378-e9a5-42b6-b2b6-b30fe1c12cd2" />


## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
