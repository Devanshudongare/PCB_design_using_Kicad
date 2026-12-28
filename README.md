# PCB Design Using KiCad

A collection of PCB schematic and layout projects created with **KiCad**. This repository includes IR, amplifier, Arduino Nano, ESP32, charging, inverter, LED, and supporting circuit design experiments.

## Projects

| Project | Location | Contents |
| --- | --- | --- |
| IR module | [`IR_MODULE`](./IR_MODULE) | KiCad schematic, PCB layout, netlist, project file, and schematic preview |
| Arduino Nano clone | [`arduino nano clone`](./arduino%20nano%20clone) | KiCad schematic, PCB layout, netlist, and project files |
| ESP32 project | [`esp32`](./esp32) | ESP32 schematic and PCB layout, netlist, and related inverter and LED projects |
| Amplifier PCB | [`amplifier PCB`](./amplifier%20PCB) | Amplifier schematics, layouts, netlists, and circuit previews |
| Charging module | [`charging module`](./charging%20module) | KiCad schematic, PCB layout, and project files |

## Repository structure

```text
PCB_design_using_Kicad/
├── IR_MODULE/
├── amplifier PCB/
├── arduino nano clone/
├── charging module/
└── esp32/
```

## Getting started

### Requirements

- [KiCad 10 or later](https://www.kicad.org/download/) is recommended
- KiCad project files use the `.kicad_sch` and `.kicad_pcb` formats
- Additional symbols or footprints may be required if they are not supplied in the KiCad project cache or are from external libraries

### Open a project

1. Clone or download this repository.
2. Open KiCad.
3. Choose **File → Open Project**.
4. Select a `.kicad_pro` file from one of the project folders.
5. Open the schematic or PCB editor from the project manager.

```bash
git clone https://github.com/Devanshudongare/PCB_design_using_Kicad.git
cd PCB_design_using_Kicad
```

## Working with the designs

- `.kicad_sch` — schematic design
- `.kicad_pcb` — PCB layout
- `.kicad_pro` — KiCad project configuration
- `.kicad_prl` — local project state
- `.net` — exported circuit netlist
- `.png` — schematic or circuit preview image

Before manufacturing a PCB:

- Run the schematic ERC (Electrical Rules Check).
- Run the PCB DRC (Design Rules Check).
- Verify board dimensions, connector pinouts, component footprints, and trace clearances.
- Review drill sizes and Gerber export settings with the selected manufacturer.
- Add or verify project-specific fabrication and assembly notes.

## Contributing

Contributions and improvements are welcome. Please keep project files organized in their own folder and avoid committing KiCad lock files or generated temporary files.

## Author

**Devanshu Dongare**

GitHub: [Devanshudongare](https://github.com/Devanshudongare)
