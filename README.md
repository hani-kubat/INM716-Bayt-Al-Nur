# Bayt Al Nur — INM716 Industrial AI Coursework

## Overview
Bayt Al Nur ("House of Light") is an AI art project that transforms nature photography into Islamic geometric art using multiple generative AI pipelines.

## Projects

### Project 1 — SDXL Image-to-Image
Source photos: personal photographs taken by the artist (forest, canopy, lily pads, plant). Transforms these into Islamic geometric art using SDXL img2img pipeline.

### Project 2 — ControlNet Canny Edge Detection
Source photos: personal photographs taken by the artist (mosque dome, dark mosque interior, minaret, tulips). Uses Canny edge maps extracted from these photos to guide SDXL generation.

### Project 3 — Depth ControlNet
Source photos: personal photographs taken by the artist (flowers, beach, cliff, palm tree). Extracts depth maps to guide generation with a warm gold and red Persian miniature aesthetic.

### Project 4 — ControlNet + IP-Adapter
Source photos: personal photographs taken by the artist (red sky, pink beach, sunset nature, cliff2). Combines depth map structural guidance with visual style reference images (Persian calligraphy manuscripts, Iranian tiles) for the most sophisticated pipeline.

## AI Models Used

- **Stable Diffusion XL (SDXL)** — stabilityai/stable-diffusion-xl-base-1.0 — Stability AI
- **ControlNet Canny SDXL** — diffusers/controlnet-canny-sdxl-1.0 — Hugging Face
- **ControlNet Depth SDXL** — diffusers/controlnet-depth-sdxl-1.0 — Hugging Face
- **IP-Adapter SDXL** — h94/IP-Adapter — Hugging Face
- **DPT Depth Estimation** — Intel/dpt-hybrid-midas — Intel

All models were used via the Hugging Face Diffusers library for academic research purposes.

## Photography
All source photographs used in this project were taken by the artist and are original works.

## Reference Images Used as Style Inputs

The following publicly available images from Wikimedia Commons were used as style reference inputs in Project 4:

1. **Iranian_Tiles_1.jpg** (used as style.jpg)
   - Description: Interior tilework of the Sheikh Lotfollah Mosque, Isfahan, Iran
   - Photographer: مانفی (Wikimedia Commons user)
   - Source: https://commons.wikimedia.org/wiki/File:Iranian_Tiles_1.JPG
   - Licence: Creative Commons Attribution-Share Alike 3.0 Unported (CC BY-SA 3.0)

2. **Islamic_geometric_patterns_(Aydar_kadi_mosque,_Bitola,_Macedonia).jpg** (used as style1.jpg)
   - Description: Islamic geometric patterns (arabesque) from the Aydar Kadi Mosque, Bitola, North Macedonia
   - Source: https://commons.wikimedia.org/wiki/File:Islamic_geometric_patterns_(Aydar_kadi_mosque,_Bitola,_Macedonia).jpg
   - Licence: Wikimedia Commons public domain

3. **Persian_Calligraphy_-_Hassan_Shamlou_-_Islamic_Consultative_Assembly_Museum_of_Iran.jpg**
   - Description: Persian calligraphy by Hassan Shamlou, held in the Islamic Consultative Assembly Museum of Iran
   - Source: https://commons.wikimedia.org/wiki/File:Persian_Calligraphy_-_Hassan_Shamlou_-_Islamic_Consultative_Assembly_Museum_of_Iran.jpg
   - Licence: Wikimedia Commons public domain

4. **A_calligraphic_composition_in_the_form_of_a_lion,_Persia,_19th_or_20th_century.jpg**
   - Description: A calligraphic composition in the form of a lion, Persia, 19th or 20th century. Ink, pigments and gold on gold-sprinkled paper.
   - Source: https://commons.wikimedia.org/wiki/File:A_calligraphic_composition_in_the_form_of_a_lion,_Persia,_19th_or_20th_century.jpg
   - Licence: Wikimedia Commons public domain

All reference images were used solely for academic research and artistic transformation purposes as part of this coursework.

## Artwork Names

### Emerald Visions (P1)
The Sacred Canopy, The Ancient Forest, The Sacred Pond, The Garden of Light

### Cobalt Light (P2)
The Dark Sanctuary, The Minaret, The Dome of Light, The Tulip Mosaic

### Persian Gold (P3)
The Golden Shore, The Crimson Cliff, The Flower Garden, The Golden Palm

### White Marble (P4)
The Golden Gate, The White Arch, The Sacred Mosque, The Marble Mihrab

## Links
- **Website:** https://hanifenurkubat.wixsite.com/bayt-al-nur
- **Instagram:** https://www.instagram.com/baytalnurarts
- **TikTok:** https://www.tiktok.com/@baytalnurarts
- **X/Twitter:** https://x.com/baytalnurarts
