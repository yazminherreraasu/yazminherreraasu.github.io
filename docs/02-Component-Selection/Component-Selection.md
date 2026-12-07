---
title: Component Selection 
---

My component selection decision making process was based on what I needed my subsystem to do. After reviewing the labs throughout the semester, I took note of components I’d need to make my speaker work. I selected my components keeping in mind the budget,  and the project due date. I also was thinking about how the components from the labs in this course were compatible with the PIC Nano. I didn’t want to risk getting a new part that could potentially delay the overall subsystem functionality, especially with a time limit because of non compatibility with the Nano. 
<br>
The final major components I used with the Microchip PIC18F57Q43 are: the LM7805 5V Regulator by ST Microelectronics, transistor 2N3906, 2N3904, a 1A fuse, 9V 3A unregulated wall power supply Model 0930, and a speaker by VECO. The components are listed in Table A.

<br>

## **Table A: _Major Components Used_** #
| Major Components Table | 
|---|
| 5V Regulator LM7805 by ST Microelectronics | 
| Transistor by Onsemi 2N3904 | 
| Transistor by Onsemi 2N3906 | 
| 1A Fuse from Peralta 103 | 
| 9V 3A unregulated wall <br> power supply Model 0930 | 
| Speaker by VECO | 


<br>

## **Pin Table**

| PIC18F57Q43 Pin | Component | Function |
|---|---|---|
| RA2 | Transistor circuitry | DAC analog output |
| RD2 | Debug button 1 | Digital input |
| RD3 | Debug red LED | Digital output |
| RD4 | Speaker on/off button 2 | Digital input |
| RB2 | Logan's board connector | Digital signal |
| GND | Connector 1, pin 8 | Common Ground |

<br>

 *Table 1: NPN Transistor*

**NPN Transistor**

| **Solution**    | **Pros**      | **Cons**   |
| ------------ | ------------ | -------------- |
| ![](55962a70-27ee-45f6-a882-8b1be36a368c.jpg)<br>\*Option 1:  <br>\* 2N3904(from class) <br>\* $0.29 for qty 1 <br> [link to digikey](https://www.digikey.com/en/products/detail/onsemi/2N3904BU/1413) <br> [link to datasheet](https://www.onsemi.com/download/data-sheet/pdf/2n3903-d.pdf)| \* Inexpensive <br>\*  Meets PCB mount constraints <br>\* Used in provided speaker circuit, therefore compatible with PIC | \* Requires external components and support circuitry <br>\* Lower current capacity compared to other alternatives <br>\* 200 mA limit|
| ![](1c8e0862-169a-49db-a4f9-57a50dc27816.jpg)<br>\* Option 2: <br>\* 2N4401BU <br>\* $0.28 for qty 1 <br> [Link to digikey](https://www.digikey.com/en/products/detail/onsemi/2N4401BU/1417) <br> [link to datasheet](https://www.onsemi.com/pdf/datasheet/mmbt4401-d.pdf)| \* Inexpensive <br>\* High current limit of 600 mA <br> \* Meets PCB mount constraints |  <br>\* Requires external components and support circuitry  | 
| ![](1c8e0862-169a-49db-a4f9-57a50dc27816.jpg)<br>\* Option 3: <br>\* PN222AFS-ND <br>\* $0.32 for qty 1 <br>[Link to digikey](https://www.digikey.com/en/products/detail/onsemi/PN2222ABU/6534) <br> [link to datasheet](https://www.onsemi.com/pdf/datasheet/pn2222a-d.pdf)| \* Meets PCB mount constraints <br>\* High current limit of 1A  | * More expensive <br>\* Requires external components and support circuitry |

**Choice:** Option 1:  2N3904

**Rationale: The part was already tested, used and was successful with the PIC as well in a previous lab for the class. It is inexpensive, and easy to solder.** 

  *Table 2: PNP Transistor*

**PNP Transistor**

| **Solution**    | **Pros**      | **Cons**   |
| ------------ | ------------ | -------------- |
| ![](2733addd-736d-4e34-81c4-bae2768ed3a6.jpg)<br>\*Option 1:  <br>\* 2N3906(from class) <br>\* $0.28 for qty 1 <br> [link to digikey](https://www.digikey.com/en/products/detail/onsemi/2N3906BU/1414) <br> [link to datasheet](https://www.onsemi.com/download/data-sheet/pdf/2n3906-d.pdf)| \* Inexpensive <br>\*  Meets PCB mount constraints <br>\* Used in provided speaker circuit, therefore compatible with PIC | \* Requires external components and support circuitry <br>\* Lower current capacity compared to other alternatives <br>\* 200 mA limit|
| ![](d0b84acd-6d04-4271-9530-54ff776df29a.jpg)<br>\* Option 2: <br>\* 2N4403 <br>\* $0.31 for qty 1 <br> [Link to digikey](https://www.digikey.com/en/products/detail/on-semiconductor/2N4403BU/1418) <br> [link to datasheet](https://www.onsemi.com/pdf/datasheet/2n4403t.pdf)| \* Inexpensive <br> \* Meets PCB mount constraints |  <br>\* 625 mW power max <br>\* Requires external components and support circuitry | 
| ![](1c8e0862-169a-49db-a4f9-57a50dc27816.jpg)<br>\* Option 3: <br>\* PN2907ABU <br>\* $0.33 for qty 1 <br>[Link to digikey](https://www.digikey.com/en/products/detail/onsemi/PN2907ABU/6538) <br> [link to datasheet](https://www.onsemi.com/pdf/datasheet/pzt2907a-d.pdf)| \* Meets PCB mount constraints | * More expensive <br>\* Requires external components and support circuitry |

**Choice:** Option 1: 2N3906

**Rationale:The part was already tested, used and was successful with the PIC as well in a previous lab for the class. It is inexpensive, and easy to solder.**    

*Table 3: Speaker*

**Speaker**

| **Solution**    | **Pros**      | **Cons**   |
| ------------ | ------------ | -------------- |
| ![VECO Speaker](f91437e7-ed4c-416a-ae14-3dfe034e174c.jpg)<br>\*Option 1:  <br>\* VECO 50CS08FH-1(from class) <br>\* TBD for qty 1 <br>\* link to digikey not available <br>\* link to datasheet not available| \* Inexpensive <br>\* Used in provided speaker circuit, therefore compatible with PIC <br>\* Used in provided speaker circuit, therefore compatible with PIC <br> \* 8 ohm impedance | \* Requires external components and support circuitry <br>\* Limited output of sound <br>\* No price <br>\* No datasheet|
| ![Stetron Speaker](0559b680-84c6-48a1-a88e-e7b36ce7ddcf.jpg)<br>\* Option 2: <br>\* D0050008NM14BAR <br>\* $9.87 for qty 1 <br> [Link to digikey](https://www.digikey.com/en/products/detail/stetron/D0050008NM14BAR/22155810) <br> [link to datasheet](https://www.stetron.com/wp-content/uploads/2024/01/DB04-050-Rev2.4-D0050008NM14BARJune-23-2020.pdf)| \* Similar size to option 1 <br>\* 8 ohm impedance <br> \* Meets PCB mount constraints |  <br>\* Requires external components and support circuitry <br>\* Solder required for connecting wires to the component <br>\* Expensive| 
| ![](aa34a124-57b0-4f91-bb2f-08d0deb58b51.jpg)<br>\* Option 3: <br>\* 20660 <br>\* $3.12 for qty 1 <br>[Link to digikey](https://www.digikey.com/en/products/detail/sparkfun-electronics/20660/16688097) <br> [link to datasheet](https://cdn.sparkfun.com/assets/3/8/1/5/4/cvs-1508.pdf)| \* Inexpensive <br>\* Small in size  <br> \* 8 ohm impedance  | * Limited sound output <br>\* Requires external components and support circuitry <br>\* Different mounting from option 1 and 2 <br>\* PCB mounting is required|

**Choice:** Option 1: VECO 50CS08FH-1(from class)

**Rationale:The part was already tested, used and was successful with the PIC as well in a previous lab for the class. The part was also easy to solder.** 

*Table 4: 5V Regulator*

**5V Regulator**

| **Solution**    | **Pros**      | **Cons**   |
| ------------ | ------------ | -------------- |
| ![](e9d4c884-5567-4bfd-830c-23e196691f71.jpg)<br>\*Option 1:  <br>\* LM7805(from class) <br>\* $1.53 for qty 1 <br> [link to digikey](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805ABV-DG/3945936) <br> [link to datasheet](https://www.st.com/content/ccc/resource/technical/document/datasheet/41/4f/b3/b0/12/d4/47/88/CD00000444.pdf/files/CD00000444.pdf/jcr:content/translations/en.CD00000444.pdf)| \* Inexpensive <br>\*  Meets PCB mount constraints <br>\* Fixed 5V output <br>\* Current output 1.5A <br>\* Input voltage max 35V <br>\* Easy to solder | \* Requires external components and support circuitry <br>\* High input voltage needed|
| ![LM2940T-5.0 Voltage Regulator](22caa1e5-1ccd-44c0-9487-35516a70ef43.jpg)<br>\* Option 2: <br>\* LM2940T-5.0/NOPB <br>\* $2.22 for qty 1 <br> [Link to digikey](https://www.digikey.com/en/products/detail/texas-instruments/LM2940T-5-0-NOPB/148142) <br> [link to datasheet](https://www.ti.com/lit/ds/symlink/lm2940-n.pdf?HQS=dis-dk-null-digikeymode-dsf-pf-null-wwe&ts=1792167838898&ref_url=https%253A%252F%252Fwww.ti.com%252Fgeneral%252Fdocs%252Fsuppproductinfo.tsp%253FdistId%253D10%2526gotoUrl%253Dhttps%253A%252F%252Fwww.ti.com%252Flit%252Fgpn%252Flm2940-n)| \* Fixed 5V output  <br>\* Easy to solder <br> \* Meets PCB mount constraints <br>\* Built in protection|  <br>\* Requires external components and support circuitry <br>\* Input voltage max 26V  <br>\* Current output 1A <br>\* Expensive | 
| ![](dab5daea-638a-401a-81a3-08128a3198ba.jpg)<br>\* Option 3: <br>\* MC7805ACTG <br>\* $1.07 for qty 1 <br>[Link to digikey](https://www.digikey.com/en/products/detail/onsemi/MC7805ACTG/1481210) <br> [link to datasheet](https://www.onsemi.com/pdf/datasheet/mc7800-d.pdf)| \* Meets PCB mount constraints <br>\* Inexpensive <br>\* Easy to solder| * Current output 1A <br>\* Requires external components and support circuitry |

**Choice:** Option 1:  LM7805

**Rationale:The part was already tested, used and was successful with the PIC as well in a previous lab for the class. The part was also easy to solder.** 

*Table 5:  9V Power Source*

**9V Power Source**

| **Solution**    | **Pros**      | **Cons**   |
| ------------ | ------------ | -------------- |
| ![](518e0070-a06d-4815-a7a1-5fde38ce940c.jpg)<br>\*Option 1:  <br>\*Model: 0930(from class) <br>\* TBD for qty 1 <br> link to digikey not available <br>\* link to datasheet not available| \* Provides 9V DC <br>\* Current capacity 3A <br>\* No batteries needed| \* Requires outlet
<br>\* Not portable <br>\* Requires barrel jack that will work with this part |
| ![](812d6f22-f465-4dee-9ac5-d18d5d1aee2a.jpg)<br>\* Option 2: <br>\* SWH24-9-NB-P5 <br>\* $19.54 for qty 1 <br> [Link to digikey](https://www.digikey.com/en/products/detail/bel-power-solutions/SWH24-9-NB-P5/17736489?s=N4IgjCBcoCwBxVAYygMwIYBsDOBTANCAPZQDaIAzAAwCsMA7AgLqEAOALlCAMrsBOASwB2AcxABfQgFoYiECkgYcBEADchaLHkIlI5MFQCcAJhoUQLEBy4TpxuQv4BXFbvI0QhQxckgpANgcoZ1cySh9xcSA&utm) <br> [link to datasheet](https://www.belfuse.com/media/datasheets/products/power-supplies/SWH24-N.pdf)| \* Provides 9V DC <br>\* No batteries needed|  <br>\* Current capacity 2A <br>\* Requires barrel jack that will work with this part  <br>\* Requires outlet  <br>\* Not portable | 
| ![](812d6f22-f465-4dee-9ac5-d18d5d1aee2a.jpg)<br>\* Option 3: <br>\* SWH24-12-NB-P5 <br>\* $19.54 for qty 1 <br>[Link to digikey](https://www.digikey.com/en/products/detail/bel-power-solutions/SWH24-12-NB-P5/17736479) <br> [link to datasheet](https://www.belfuse.com/media/datasheets/products/power-supplies/SWH24-N.pdf)| \* Provides 12V DC <br>\* No batteries needed | * Requires barrel jack that will work with this part <br>\* Requires outlet  <br>\* Not portable |

**Choice:** Option 1: Model 0930

**Rationale: The part was successfully used in previous labs. Is compatible with the provided barrel jack and voltage regulator as well. It also provides the required 9V output.** 
