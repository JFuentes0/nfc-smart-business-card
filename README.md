# NFC Smart Business Card PCB

Passive NFC business card in CR80 credit-card dimensions. A planar rectangular trace antenna on 0.8 mm FR4 is matched to an [NXP NTAG NT3H1101](https://www.nxp.com/products/NTAG-I2C-PLUS) at 13.56 MHz. The tag is battery-free: it harvests energy from a phone's RF field to power an onboard LED and share contact information over NFC.

Course project for EECE 531 (Electromagnetic Field Theory) at Binghamton University.

## Design

- Target inductance ≈ 2.75 μH against the NT3H1101's 50 pF on-chip capacitance
- 5-turn rectangular loop, `w = g = 0.3 mm`
- Copper keepouts around the antenna to reduce eddy-current shielding
- ENIG finish with solder-mask apertures for gold contact lettering
- 220 nF hold-up capacitor and 47 Ω LED limiter

## Repository layout

| Path | Contents |
|------|----------|
| `gerber/` | JLCPCB Gerber and drill files |
| `docs/` | Schematic, front/back artwork, and the course report |

## Fabrication

Gerbers were produced for JLCPCB. See `gerber/How-to-order-PCB.txt` for the vendor's upload notes.

## License

Hardware files in this repository are released under the [CERN Open Hardware Licence Version 2 - Permissive](https://ohwr.org/cern_ohl_p_v2.txt). The course report remains the author's academic work.
