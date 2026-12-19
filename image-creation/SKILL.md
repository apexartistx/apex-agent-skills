---
name: image-creation
description: Generate, draw or render raster artwork, diagrams and image files.
---

# Image Creation

Use inspect_runtime to check available image packages. For an existing online photograph use search_images when available. A search result is a reference, not newly generated art.

Establish dimensions, composition, format and output path from the request. For a photo or generative artwork, use an available image tool or explain its absence. For procedural artwork or diagrams in ApexCode, use the bundled PySide6 QtGui QImage and QPainter to draw offscreen. Use antialiasing, layers, deliberate focal contrast and explicit margins. Avoid GUI windows. Check dependencies before relying on Pillow.

For a deliverable in Agent mode, write a script under work/, request run_python, save relative to its working directory and check the save return value. Reopen the result and verify dimensions and format. Use verify_file before reporting the project path. Distinguish a decoded image from a visual inspection.
