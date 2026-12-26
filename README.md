# 3×4 Matrix Keypad Decoder (74LS147 + 74LS47)

A Digital Circuits course project that designs, simulates, and implements a **3×4 matrix keypad decoder** translating push-button switch inputs into decimal digits on a **common-anode 7-segment display** using discrete TTL/CMOS logic ICs.

- **Course:** Digital Circuits (Division III-C — Team 16, Question 16)
- **Documents:** [Presentation (Team 16)](./docs/DC_3x4_Keypad_Decoder_Team16.pptx) · [Review 1 Report](./docs/DC_3x4_Keypad_Decoder_Review1.docx)
- **Demo Videos:** [Demo 1](./videos/keypad-decoder-demo-1.mp4) · [Demo 2](./videos/keypad-decoder-demo-2.mp4)

---

## Aim
To design and implement a **3×4 keypad decoder** featuring:
- Switch-based 3×4 matrix input
- **74LS147** 10-to-4-line priority encoder (key → BCD)
- **74LS47** BCD-to-7-segment decoder driving a common-anode display

## List of Components
| Sl. No | Component | Specification | Qty |
| --- | --- | --- | --- |
| 1 | Breadboard / PCB | — | 1 |
| 2 | Power Supply | 5 V DC | 1 |
| 3 | Push-button Switches | 3×4 keypad matrix | 12 |
| 4 | NOT Gate IC | Hex Inverter (`74HC04`) | 3 |
| 5 | AND Gate IC | Quad 2-input (`74HC08`) | 1 |
| 6 | Priority Encoder IC | 10-to-4-line (`74LS147`) | 1 |
| 7 | BCD-to-7-Segment Decoder | Common-anode (`74LS47`) | 1 |
| 8 | 7-Segment Display | Common-anode | 1 |
| 9 | Connecting Wires | Single-stranded | Assorted |

## Working Flow
1. Switch press generates a corresponding input on the 3×4 keypad matrix.
2. Logic conditioning gates (`74HC04`, `74HC08`) feed the active key line into the **74LS147** priority encoder.
3. The **74LS147** encodes the pressed key into a 4-bit **BCD** value.
4. The **74LS47** decodes the BCD value into 7-segment drive lines (`a–g`).
5. The **common-anode 7-segment display** illuminates the corresponding digit.

## Logic Diagram, Simulation & Hardware
| Logic Diagram | Proteus Simulation |
| --- | --- |
| ![Keypad Decoder Logic Diagram](./images/fig_04.png) | ![Proteus Simulation](./images/fig_05.jpg) |

| Breadboard Prototype | PCB Front View | PCB Back View |
| --- | --- | --- |
| ![Breadboard Implementation](./images/fig_07.png) | ![PCB Front View](./images/fig_08.png) | ![PCB Back View](./images/fig_10.jpg) |

## Demo Videos
- [keypad-decoder-demo-1.mp4](./videos/keypad-decoder-demo-1.mp4)
- [keypad-decoder-demo-2.mp4](./videos/keypad-decoder-demo-2.mp4)

## Applications
Desktop input panels, security/access keypads, gaming controllers, and industrial control interfaces.

## Repository Structure
```text
├── docs/
│   ├── DC_3x4_Keypad_Decoder_Review1.docx
│   └── DC_3x4_Keypad_Decoder_Team16.pptx
├── images/
│   └── ... (pin diagrams, logic diagram, Proteus simulation, breadboard & PCB photos)
├── videos/
│   ├── keypad-decoder-demo-1.mp4
│   └── keypad-decoder-demo-2.mp4
└── README.md
```

## Team Members (Team 16, Div III-C)
| Name | Roll No |
| --- | --- |
| Naveen Bandi | 361 |
| Pavankumar Bill | 362 |
| R Prerana | 363 |
| Sonali Chendake | 364 |
