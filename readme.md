# Gradient & Iridescent 3D Shapes (HTML/CSS)

This repository contains a collection of **self-contained HTML examples** demonstrating **CSS-based 3D illusions** of spheres and polyhedra — all rendered **without WebGL or `<canvas>`**, using only modern CSS gradients, transforms, and animations.
These examples were created collaboratively to explore the **visual principles of shading, iridescence, and motion** through lightweight, browser-native code.

---

## 📁 Project Files

| File                   | Description                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |
| `sphere_example.html`  | Iridescent rotating sphere inside a 320 px box — pure CSS gradients simulate reflective movement.       |
| `sphere_example1.html` | Compact gradient-only sphere with simplified rotation — no hue rotation, suitable for static demos.     |
| `sphere_example2.html` | Classic iridescent 320 px sphere — continuous hue shift and shadow blending.                            |
| `sphere_example3.html` | Toggleable iridescent sphere — radio buttons, dropdown, and button control the animation state.         |
| `sphere_example4.html` | Maintains rotational shine when iridescence is off; illustrates layered animation control.              |
| `3d-space-sphere.html` | Demonstrates static gradient composition and light falloff mapping for a 3D-like spherical form.        |
| `tetrahedron.html`     | Iridescent tetrahedron with 360° orbital motion; hue-rotate and conic-gradient simulate color shifting. |
| `tetrahedron1.html`    | Four-colored solid tetrahedron using CSS borders for each face; includes continuous orbit rotation.     |

---

## 🧭 Purpose

These files demonstrate how **CSS gradients and keyframe animations** can mimic **3D surface reflection** and **rotational depth** — an approach that eliminates the need for WebGL, JavaScript 3D libraries, or GPU acceleration.
The collection explores principles of **perception and light interaction** including:

* **Radial and conic gradients** to simulate specular highlights.
* **Hue rotation** to emulate iridescence and material interference.
* **Nested animations** (`rotateOrbit`, `hueShift`) to separate color motion from physical rotation.
* **Tetrahedral projection** using `clip-path` and CSS `transform` for polyhedral realism.

---

## ⚙️ Usage

1. Clone or download this repository:

   ```bash
   git clone https://github.com/yourusername/css-iridescent-3d.git
   cd css-iridescent-3d
   ```

2. Open any HTML file in a modern browser:

   ```bash
   open sphere_example3.html
   ```

3. Optional: edit colors, gradient stops, or animation durations directly in the `<style>` section for experimentation.

All examples are fully offline-capable and use no external libraries.

---

## 🧩 Concepts Illustrated

| Concept                        | Description                                                                                  |
| ------------------------------ | -------------------------------------------------------------------------------------------- |
| **Iridescence Simulation**     | Achieved using CSS `filter: hue-rotate()` animations to shift colors dynamically.            |
| **3D Illusion without Canvas** | CSS conic and radial gradients simulate surface lighting.                                    |
| **User Interaction**           | Examples include toggles, radio buttons, and status indicators for live parameter switching. |
| **Polygon Approximation**      | The tetrahedron uses `clip-path` and multiple color planes to emulate solid geometry.        |

---

## 📚 Sources and References (APA)

* Mozilla Developer Network. (n.d.). *CSS gradients – linear, radial, and conic gradients.* Retrieved November 6, 2025, from [https://developer.mozilla.org/en-US/docs/Web/CSS/gradient](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient)
* W3C. (2023). *CSS Transforms Module Level 1.* Retrieved from [https://www.w3.org/TR/css-transforms-1/](https://www.w3.org/TR/css-transforms-1/)
* W3C. (2024). *CSS Animations Module Level 1.* Retrieved from [https://www.w3.org/TR/css-animations-1/](https://www.w3.org/TR/css-animations-1/)
* W3C. (2023). *CSS Filters Module Level 1.* Retrieved from [https://www.w3.org/TR/filter-effects-1/](https://www.w3.org/TR/filter-effects-1/)
* Fraser, N. (2012). *Understanding visual depth and light in CSS rendering engines.* *Google Developers Blog.*
* Adobe Systems. (2020). *Designing iridescent effects in digital media.* *Adobe Design Notes.*

---


