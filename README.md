# MiDi-Pad
MIDI Pad for the 3rd week of Half-Life by Hack-Club
A minimal MIDI Pad designed for comfort and portability. 
It features a 7-key layout, two knobs, and a slider.
What I wanted to achieve with this project was portability while still keeping all functionality; I also made customization a top priority to make sure it fits all needs
 
# Showcase

<img width="1469" height="828"  alt="Schematic" src="https://github.com/user-attachments/assets/053d92e6-6f31-4e64-ae94-fd2a104382df" />

<img width="1287" height="679" alt="PCB" src="https://github.com/user-attachments/assets/9ca7ee62-a2a3-4697-8c9a-7440664dd276" />

<img width="1248" height="703" alt="Final" src="https://github.com/user-attachments/assets/c95e1651-0d14-42ec-be40-faf215ed1119" />
<img width="1184" height="777" alt="Back" src="https://github.com/user-attachments/assets/5ea46ea3-58b9-4bda-90e6-1f8b00d33aa8" />
                                                                                                                                                                               
# Features
- Minimal
- 7-key layout
- Linear Slider
- 2 Rotary encoders
- RGB LEDs
- Offers note customization for various needs (For example, the notes assigned to each key, or the effects applied by the slider)

                                                                                                                                                                                   
# How it works 
The MC reads inputs from the capacitive touch keys, the two rotary encoders(and their buttons), and a slider. Each input is processed and translated into MIDI messages. The touch pads can trigger MIDI notes, while the encoders and slider can send MIDI Control messages to adjust parameters such as volume, pitch, and effects. These messages are transmitted to your computer, where MIDI-compatible software interprets them and performs the corresponding actions.
Additionally, the LEDs can be programmed to light in a different color depending on the note. 


# BOM

| Item | Qty | Supplier | Cost/item | Total Cost | Link |
|---|---:|---|---:|---:|---|
| Waveshare ESP32-S3-Zero | 1 | Local | $14.10 | $14.10 | [Link](https://www.local.com) |
| PCB | 1 | JLCPCB | $9.50 | $9.50 | [Link](https://cart.jlcpcb.com/quote/gerberviewThree/?qs=fd7fc4108f3a4beea41fba4c95d3f7fc_1_0_1_0_0.html) |
| EC11 | 2 | AliExpress | $0.69 | $1.38 | [Link](https://www.aliexpress.com/item/1005008773438800.html) |
| Slider | 1 | AliExpress | $1.09 | $1.09 | [Link](https://www.aliexpress.com/item/1005006209830171.html) |
| LEDs | 1 | AliExpress | $3.36 | $3.36 | [Link](https://www.aliexpress.com/item/1005010491444748.html?algo_exp_id=ceb25d67-8682-459a-a1eb-4a9fbcac892f-5&pdp_ext_f=%7B%22order%22%3A%2249%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005010491444748%7C_p_origin_prod%3A) |
| Estimated shipping | - | — | — | $1.19 | — |
| **Total** |  |  |  | **$28.62** |  |
