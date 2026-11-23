# CHIL XYZ Capture Grid Calculator

![Capture Grid Calculator UI](./main.png)

A standalone, interactive planning tool for automated XYZ table macro photography and high-resolution heritage digitization. 

<div align="center">
  <a href="https://sjm208.github.io/xyz-grid-calculator/index.html"><strong>Explore the Live Tool »</strong></a>
</div>


When imaging oversized archival materials (like maps, manuscripts, and large folios), calculating the exact physical motion grid for an automated XYZ table is critical. This calculator instantly computes the necessary 1:1 Field of View (FOV) and capture arrays to ensure exact overlap for stitching software like PTGui.

## 🚀 Features

* **Zero-Dependency:** A single 32 KB HTML file. Runs entirely in the browser with no installation, build steps, or network access, so it works in isolated lab environments.
* **Four Clear Steps:** Camera, Resolution, Object size and Overlap, each with a one-line explanation of what it changes.
* **Camera Sensor Presets:** Built-in exact pixel dimensions for high-end digital backs, plus any custom sensor:
  * Phase One IQ4 150MP (14,204 × 10,652)
  * Phase One IQ3 100MP (11,608 × 8,708)
  * Sony 60MP (9,504 × 6,336)
* **Landscape or Portrait:** Choose the camera orientation on the table. The calculator tells you when turning the camera would need fewer photos.
* **Table-Ready Answer:** Total photos, columns, rows, and the X and Y move between photos (in cm and mm), ready to enter into your table controller.
* **Visual Preview:** The object, every photo frame and the overlaps (darker where more photos overlap), numbered in shooting order. Hover or tap a photo to see the table position for it.
* **Copy and Print:** Copy the whole plan as text, or print it for the capture log.
* **Details at a Glance:** Area per photo, overlap in cm, total table travel, area photographed beyond the object, and the stitched image size.
* **Worked Maths:** "How it's calculated" shows each formula with your current numbers.
* **Remembers Your Settings:** Your last settings are kept in the browser.

## 🧮 How It Works (The Math)

The calculator uses standard digitization formulas to guarantee edge-to-edge coverage:

1. **Pixels per cm (PPC):** `PPI / 2.54`
2. **Field of View (FOV):** `Sensor Pixels / PPC`
3. **Step Distance:** `FOV × (1 - Overlap Percentage)`
4. **Grid Array:** `⌈(Object Size − FOV) / Step Distance⌉ + 1`

## 🛠 Usage

1. Open the [live tool](https://sjm208.github.io/xyz-grid-calculator/index.html), or download `index.html` and open it in any modern browser (Chrome, Firefox, Safari, Edge).
2. **Camera:** select your camera sensor (or enter a custom one) and its orientation on the table.
3. **Resolution:** pick or type your target PPI.
4. **Object size:** enter the object's width and height in centimetres.
5. **Overlap:** set the overlap to suit your stitching (typically 20–30% for PTGui).
6. Enter the resulting columns, rows and X/Y moves into your XYZ table controller. Use **Copy plan** to keep a record.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details. You are free to use, modify, and distribute this tool within your own imaging workflows.
