# Volume Source Electronics — Official KiCad 7/8/9 Library

Open-source KiCad symbol & nominal SMD footprint library for **Shenzhen Volume Source Electronics Co., Ltd.** ([www.volumesz.com.cn](https://www.volumesz.com.cn)), covering **1195 verified magnetic components** (including all 20 parts of the Volume Source Designer Sample Kit + flagship `VEPD`, `VENR`, `VERH`, `VE`, `VECB`, `VECW`, `VEFH`, and `VEFW` SMD series) and **26 nominal SMD footprints**.

Every symbol embeds:
- Exact verified `MPN` and `Manufacturer` (`Volume Source Electronics`)
- Direct HTTPS PDF `Datasheet` link (100% live PDF coverage)
- Direct `Product_URL` on `www.volumesz.com.cn`

## Quick Install (KiCad 7 / 8 / 9)
1. Unzip `volumesource-kicad-library.zip` into your project or global KiCad libraries folder.
2. **Preferences → Manage Symbol Libraries → Add**: select `VolumeSource_Magnetics.kicad_sym`.
3. **Preferences → Manage Footprint Libraries → Add**: select `VolumeSource_Magnetics.pretty`.

## Engineering & Manufacturing Notice
- Footprints are conservative IPC-style 2-pad SMD templates derived from published nominal body dimensions (`L × W` mm). Always verify the final PCB land pattern against the binding Volume Source approval specification prior to PCB fabrication.
- Samples, Designer Sample Kit (20 verified parts), custom winding, and factory-direct RFQs:
  - Email: `yhp@volumesz.com.cn`
  - WhatsApp (Hong Kong Export Office): `+852 5958 5052`
  - Instant BOM Matcher: `https://www.volumesz.com.cn/products/bom.html`
