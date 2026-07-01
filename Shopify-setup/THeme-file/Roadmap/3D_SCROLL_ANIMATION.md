# 🌀 SCROLL-DRIVEN 3D CAR ANIMATION GUIDE
## Technology Selection · Required File Formats · Performance Guidelines

Yes! Making a car rotate, pan, or morph as the user scrolls down the page is **100% possible** and creates an incredibly premium, high-tech experience. 

To achieve this in Shopify Dawn (using GSAP ScrollTrigger), we have two main technical routes depending on the type of asset you have.

---

## 🚀 ROADMAP OF TECH OPTIONS

```mermaid
graph TD
    A[Interactive 3D Car Scroll] -->|Option A: Live WebGL Rendering| B[Three.js Engine]
    A -->|Option B: Frame-by-Frame Sequence| C[GSAP Sprite/Image Cycle]
    
    B -->|Requires| D[.GLB / .GLTF file]
    C -->|Requires| E[High-Res transparent PNG Sequence]
    
    D -->|Pros| F[Interactive drag-to-rotate + Scroll motion]
    D -->|Cons| G[Mobile performance overhead / High Polygon loading lag]
    
    E -->|Pros| H[100% Mobile Safe / Photorealistic Lighting / Smooth 60FPS]
    E -->|Cons| I[Limited to pre-rendered rotation path]
    
    style B fill:#141416,stroke:#9cce00,stroke-width:2px,color:#fff
    style C fill:#141416,stroke:#9cce00,stroke-width:2px,color:#fff
    style D fill:#141416,stroke:#b8b5ae,stroke-width:1px,color:#fff
    style E fill:#141416,stroke:#b8b5ae,stroke-width:1px,color:#fff
```

---

## OPTION A: Live 3D WebGL Rendering (Three.js)
*We load a real 3D model file directly onto the webpage, rendering it on a canvas. As the user scrolls, GSAP controls the camera angle and rotation.*

### 📂 Required File Format:
*   **`.GLB` or `.GLTF` (Graphics Language Transmission Format)**
    *   *Why:* This is the absolute gold standard for web-based 3D. A `.glb` is a single binary file that packages geometry, textures, materials, and shadows together in a highly compressed format.

### ⚠️ Optimization Requirements (Mandatory for Web):
*   **Polygon Count:** Under **100,000 polygons** (low-poly mesh). High-poly gaming assets (like standard Forza models) will crash mobile browsers.
*   **File Size:** Maximum **5MB – 8MB** (larger files will cause noticeable loading delays).
*   **Textures:** Compressed JPEG/WEBP texture maps (not raw 4K PNGs).

---

## OPTION B: 360° Image Frame Sequence (GSAP Cycle)
*This is the method used by major automotive brands (Tesla, Porsche, BMW). Instead of rendering a live 3D object, we take a pre-rendered 360° spin (often 36 or 72 frames) and cycle the active image as the user scrolls.*

### 📂 Required File Format:
*   **Transparent PNG Sequence** (typically 36, 72, or 108 frames rendering a full 360° rotation).
*   *How it works:* In Blender or Envato (like the PixelSquid 360 view in your screenshot), you export a series of images (e.g., `car_frame_001.png`, `car_frame_002.png`, etc.).
*   GSAP loads these frames into a canvas and draws the correct frame corresponding to the scroll percentage.

### 🌟 Why Option B is Highly Recommended for E-Commerce:
1.  **Photorealism:** You get perfect reflections, carbon fiber textures, and ray-traced shadows that are impossible to render in real-time on a standard phone.
2.  **100% Mobile Safe:** Zero performance lag, zero crash risk, and immediate loading times.
3.  **Low File Size:** By converting the PNG sequence into a single compressed WebP sprite sheet or optimized image array, we keep loading times under 1 second.

---

## 📝 NEXT STEPS & ASSET CHECKLIST

If you are sourcing this model from Envato Elements (as shown in your screenshot):

*   **If downloading a 3D Model:** Look for **`.OBJ`**, **`.FBX`**, or **`.GLTF`** formats. (If you get OBJ or FBX, we will convert and optimize it into a `.glb` using Blender).
*   **If downloading a 360° Render:** Look for the option to download the **"360-degree PNG/image sequence"** or **"Pre-rendered rotation frames"**. 

*Save this guide. Once you select the car asset, we will compile the code to run the scroll trigger.*
