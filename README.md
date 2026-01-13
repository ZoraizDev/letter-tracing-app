# Flutter Letter Tracing App

This Flutter application is designed to help kids learn to write letters by tracing dashed-line SVGs. The app provides an interactive and educational experience, allowing children to follow letter outlines step by step.

---

## Problem Statement

Teaching young children to write letters digitally comes with several challenges:

1. **Segmented SVGs**: Letters are composed of multiple stroke segments. Managing these segments individually is complex.
2. **Step-by-step tracing**: Kids must trace letters in the correct order, which requires controlling which segments are interactive at a given time.
3. **Visual feedback**: Providing instant visual feedback for correct tracing without overlapping strokes can be tricky.
4. **Performance considerations**: Rendering and detecting touches on SVG paths efficiently, especially on lower-end devices, is non-trivial.

---

## Solution

This app solves these challenges by:

1. **Segmented SVG tracing**: Letters are uploaded as dashed-line SVGs, where each stroke segment can be traced individually.
2. **Stepwise interaction**: Children can only trace the next segment after completing the previous one, enforcing the correct writing order.
3. **Interactive feedback**: The app visually updates the traced segments in real time, making learning fun and engaging.
4. **Flutter & GetX architecture**: Using Flutter’s Canvas and GetX state management allows smooth performance and easy tracking of segment completion.

---

## Features

- Upload custom letters in SVG format (dashed lines only).  
- Step-by-step tracing for each segment.  
- Real-time visual feedback for traced segments.  
- Designed for kids who are starting to learn writing.  

---

## Tech Stack

- **Flutter** – UI & Canvas rendering  
- **GetX** – State management for segment completion  
- **SVG parsing** – For rendering dashed lines and detecting touch points  

---

## How It Works

1. The app loads the uploaded SVG with dashed lines representing a letter.
2. Each stroke is divided into traceable segments.
3. The app allows tracing one segment at a time, unlocking the next segment only after completion.
4. Traced segments are filled or highlighted, giving visual confirmation of progress.

---
## Demo
https://github.com/user-attachments/assets/1602bda9-e806-4b06-a7e0-bf872eeb3daa


## Benefits

- Makes learning to write letters interactive and fun.  
- Ensures kids follow correct stroke order.  
- Provides instant feedback, enhancing engagement and learning retention.  

---

**Note:** This app focuses on educational tracing for children and can be extended to multiple letters and words as per curriculum needs.
