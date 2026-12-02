# Volume Source Electronics — Official KiCad 7/8/9 Library (Symbols + Footprints + 3D STEP)

Open-source KiCad 7/8/9 schematic symbols (**1,195 parts**), **26 nominal SMD footprints**, and **26 ISO-10303-21 AP214 3D STEP solid models** from **Volume Source Electronics** ([www.volumesz.com.cn](https://www.volumesz.com.cn), magnetic components manufacturer since 2004).

Every schematic symbol embeds:
- Exact published inductance / impedance, `Irms`, `Isat`, `DCR_max`, and package dimensions
- Direct clickable **PDF datasheet URL** (`100% live`)
- Matched SMD footprint & **3D STEP solid model**

## Option 1: 1-Click Install via KiCad Plugin and Content Manager (PCM)
1. In KiCad 7/8/9, open **Plugin and Content Manager** → **Manage Repositories** → **Add**.
2. Paste our official PCM repository URL:
   ```text
   https://www.volumesz.com.cn/downloads/pcm/repository.json
   ```
3. Search **Volume Source** and click **Install**.

## Option 2: Manual Install (Git Clone or ZIP)
1. Clone this repository or download `https://www.volumesz.com.cn/downloads/volumesource-kicad-library.zip`.
2. Add `VolumeSource_Magnetics.kicad_sym` under **Preferences → Manage Symbol Libraries**.
3. Add `VolumeSource_Magnetics.pretty` under **Preferences → Manage Footprint Libraries**.
4. Copy `VolumeSource_Magnetics.3dshapes/` into your KiCad `${KICAD_USER_3DMODEL_DIR}` folder for automatic 3D rendering.

## Complete Free Engineering Ecosystem
- **Private Local AI Magnetics Engineer & DC/DC Copper-Loss Sizer**: https://www.volumesz.com.cn/ai/
- **Zero-Install Remote MCP Server (Claude / Cursor / Windsurf)**: `https://www.volumesz.com.cn/mcp`
- **1,447-Part LTspice / SPICE Behavioral Models**: https://github.com/volumesource/volumesource-ltspice-models
- **Instant Browser-Local BOM Matcher (812 Cross-Refs)**: https://www.volumesz.com.cn/products/bom.html
- **Interactive 3D Inductor Teardown**: https://www.volumesz.com.cn/inside/
- **20-Part Designer Sample Kit (HK DHL/FedEx)**: https://www.volumesz.com.cn/sample-kit/
- **Factory Direct RFQ**: `yhp@volumesz.com.cn` | WhatsApp (HK Office): `+852 5958 5052`

*Engineering Notice: Nominal SMD footprints and 3D envelope models are provided for initial PCB layout; verify final land patterns and tolerances against the signed Volume Source Electronics approval specification before fabrication.*
