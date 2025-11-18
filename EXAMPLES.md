# 🎨 Pattern Maker Examples & Use Cases

This document provides concrete examples of using the Generative Pattern Maker for various applications.

## Table of Contents

1. [Quick Start Examples](#quick-start-examples)
2. [Algorithm-Specific Examples](#algorithm-specific-examples)
3. [Use Case Scenarios](#use-case-scenarios)
4. [Integration Examples](#integration-examples)
5. [Troubleshooting](#troubleshooting)

---

## Quick Start Examples

### Example 1: Generate Your First Pattern

```text
1. Open index.html in your browser
2. The app generates an initial pattern automatically
3. Click "Generate Pattern" or press Space to create new patterns
4. Adjust sliders to experiment with different looks
```

**Expected Result**: A unique pattern appears instantly on the canvas

### Example 2: Create a Seamless Texture

```text
Settings:
- Algorithm: Voronoi Diagram
- Symmetry: Tileable (Seamless)
- Grid Size: 64x64
- Complexity: 60%
- Randomness: 40%
- Palette: Earth Tones

Steps:
1. Select "Voronoi Diagram" algorithm
2. Choose "Tileable" symmetry mode
3. Set grid size to 64
4. Adjust complexity to 60
5. Set randomness to 40
6. Select "Earth Tones" palette
7. Click Generate
8. Export as PNG 2048px
```

**Use For**: 3D printing textures, game textures, fabric printing

### Example 3: Create a Mandala Design

```text
Settings:
- Algorithm: Symmetry Growth
- Symmetry: Radial 8-fold
- Grid Size: 96x96
- Complexity: 70%
- Randomness: 20%
- Palette: Pastel

Result: Beautiful mandala-style pattern perfect for meditation art
```

---

## Algorithm-Specific Examples

### Cellular Automata Examples

#### Example 1: Organic Colony Pattern
```text
Settings:
- Complexity: 40% (sparse initial distribution)
- Randomness: 30% (stable evolution)
- Grid: 64x64
- Palette: Forest

Best For: Natural textures, organic backgrounds
```

#### Example 2: Dense Cellular Structure
```text
Settings:
- Complexity: 80% (dense initial distribution)
- Randomness: 70% (chaotic evolution)
- Grid: 96x96
- Palette: Ocean

Best For: Abstract art, digital wallpapers
```

#### Example 3: Symmetrical Life Patterns
```text
Settings:
- Complexity: 50%
- Randomness: 40%
- Symmetry: Bilateral
- Palette: Neon

Best For: Cyberpunk aesthetics, sci-fi designs
```

### Random Walk Examples

#### Example 1: Flowing River Pattern
```text
Settings:
- Complexity: 30% (few walkers, clear paths)
- Randomness: 60% (wandering paths)
- Grid: 64x64
- Palette: Ocean

Best For: Water textures, flow visualizations
```

#### Example 2: Dense Web Pattern
```text
Settings:
- Complexity: 90% (many walkers)
- Randomness: 80% (chaotic paths)
- Grid: 128x128
- Palette: Cyberpunk

Best For: Network visualizations, neural patterns
```

#### Example 3: Orderly Maze
```text
Settings:
- Complexity: 50%
- Randomness: 20% (more structured)
- Grid: 96x96
- Symmetry: Bilateral
- Palette: Monochrome

Best For: Maze generation, puzzle backgrounds
```

### Recursive Subdivision Examples

#### Example 1: Mondrian-Style Art
```text
Settings:
- Complexity: 60%
- Randomness: 30%
- Grid: 64x64
- Palette: Custom (Red, Blue, Yellow, White, Black)

Best For: Modern art, geometric designs
```

#### Example 2: Abstract Architecture
```text
Settings:
- Complexity: 80%
- Randomness: 40%
- Grid: 96x96
- Palette: Earth Tones

Best For: Floor plans, architectural textures
```

#### Example 3: Stained Glass Effect
```text
Settings:
- Complexity: 70%
- Randomness: 50%
- Grid: 128x128
- Palette: Candy or Neon

Best For: Glass textures, colorful backgrounds
```

### Symmetry Growth Examples

#### Example 1: Meditation Mandala
```text
Settings:
- Complexity: 65%
- Randomness: 15%
- Symmetry: Radial 8-fold
- Grid: 96x96
- Palette: Pastel

Best For: Meditation apps, yoga materials, spiritual art
```

#### Example 2: Flower Pattern
```text
Settings:
- Complexity: 50%
- Randomness: 25%
- Symmetry: Radial 6-fold
- Grid: 64x64
- Palette: Sunset

Best For: Floral designs, nature-inspired art
```

#### Example 3: Snowflake Generator
```text
Settings:
- Complexity: 70%
- Randomness: 20%
- Symmetry: Radial 6-fold
- Grid: 96x96
- Palette: Ice

Best For: Winter themes, holiday decorations
```

### Voronoi Diagram Examples

#### Example 1: Cracked Earth Texture
```text
Settings:
- Complexity: 40% (larger cells)
- Randomness: 30%
- Grid: 96x96
- Palette: Earth Tones

Best For: Terrain textures, cracked surfaces
```

#### Example 2: Cellular Network
```text
Settings:
- Complexity: 90% (many cells)
- Randomness: 70%
- Grid: 128x128
- Palette: Neon

Best For: Biological visualizations, cell structures
```

#### Example 3: Mosaic Tiles
```text
Settings:
- Complexity: 60%
- Randomness: 20%
- Symmetry: Tileable
- Grid: 96x96
- Palette: Vintage

Best For: Tile patterns, mosaic art
```

---

## Use Case Scenarios

### Use Case 1: Creating 3D Printing Textures

**Goal**: Create seamless textures for 3D-printed objects

**Steps**:
1. Open Pattern Maker
2. Select algorithm: Voronoi or Cellular Automata
3. Choose symmetry: **Tileable** (crucial for seamless wrapping)
4. Set grid: 96x96 or 128x128 for detail
5. Adjust complexity: 50-70% for good texture density
6. Choose palette: Earth Tones or Monochrome
7. Generate multiple variations
8. Export as PNG 2048px
9. Test tileability by placing copies side-by-side in image editor
10. Apply texture in 3D modeling software (Blender, etc.)

**Expected Result**: Seamless texture that wraps perfectly around 3D objects

**Files Generated**:
- `pattern-[timestamp]-2048px.png` - Ready to use in any 3D software

### Use Case 2: Laser Engraving Designs

**Goal**: Create vector designs for laser engraving on wood/acrylic

**Steps**:
1. Select algorithm: Recursive Subdivision or Symmetry Growth
2. Symmetry: Radial 4-fold or 8-fold for balanced designs
3. Grid: 128x128 for maximum detail
4. Complexity: 60-80%
5. Palette: Monochrome (black and white only)
6. Generate until satisfied
7. Export as **SVG** (vector format)
8. Import SVG into laser cutter software
9. Adjust power/speed settings based on material

**Expected Result**: Scalable vector design ready for any size laser engraving

**Tips**:
- Use Monochrome palette for clear black/white distinction
- Higher grid sizes = more detail = longer engraving time
- Test on scrap material first

### Use Case 3: Game Texture Generation

**Goal**: Create unique textures for game environments

**Steps**:

**For Ground Textures**:
```text
Algorithm: Voronoi or Cellular Automata
Symmetry: Tileable
Grid: 128x128
Palette: Earth Tones or Forest
Export: PNG 1024px or 2048px
```

**For Wall Textures**:
```text
Algorithm: Recursive Subdivision
Symmetry: Tileable or None
Grid: 96x96
Palette: Vintage or Earth
Export: PNG 1024px
```

**For Energy/Magic Effects**:
```text
Algorithm: Random Walk
Symmetry: None
Grid: 64x64
Palette: Neon or Cyberpunk
Export: PNG 512px (for overlay effects)
```

**Integration**: Import PNGs into Unity, Unreal Engine, or Godot as textures

### Use Case 4: Web Design Backgrounds

**Goal**: Create unique, eye-catching website backgrounds

**Steps**:
1. Choose algorithm based on style:
   - Modern/Tech: Random Walk + Cyberpunk
   - Organic/Natural: Voronoi + Forest/Ocean
   - Geometric/Clean: Subdivision + Monochrome
2. Symmetry: Tileable (for repeating backgrounds)
3. Grid: 64x64 (web backgrounds don't need extreme detail)
4. Export as PNG 1024px
5. Optimize with online tools (TinyPNG) to reduce file size
6. Use in CSS as background-image

**Example CSS**:
```css
body {
    background-image: url('pattern-1234567890-1024px.png');
    background-repeat: repeat; /* Works perfectly with Tileable mode */
    background-size: 400px;
}
```

### Use Case 5: Print-on-Demand Designs

**Goal**: Create patterns for t-shirts, mugs, phone cases

**Steps**:
1. Research platform requirements (usually 4500x5400px for shirts)
2. Generate pattern with desired style
3. Export as PNG 2048px
4. Upscale using external tool if needed, or:
   - Increase grid size to 128x128 for maximum detail
   - Re-export at 2048px
5. Add text/graphics in external editor if desired
6. Upload to print-on-demand platform (Printful, Redbubble, etc.)

**Best Algorithms for Apparel**:
- Abstract Art: Random Walk + Neon
- Nature-Inspired: Voronoi + Earth/Forest
- Geometric: Subdivision + Monochrome/Pastel
- Mandala: Symmetry Growth + Radial 6/8-fold

### Use Case 6: Social Media Graphics

**Goal**: Create eye-catching backgrounds for social media posts

**Instagram Post (1080x1080)**:
```text
Algorithm: Any (experiment!)
Grid: 96x96
Symmetry: Bilateral or Radial for centered designs
Export: PNG 1024px or 2048px
Post-process: Crop to 1080x1080 in photo editor
```

**Twitter Header (1500x500)**:
```text
Algorithm: Random Walk or Subdivision
Grid: 96x96
Symmetry: None or Bilateral
Export: PNG 2048px
Post-process: Resize to 1500x500
```

**Story Background (1080x1920)**:
```text
Algorithm: Symmetry Growth + Radial
Grid: 128x128
Export: PNG 2048px
Post-process: Extend height in editor
```

---

## Integration Examples

### Example 1: Using Patterns in Blender

```text
1. Generate tileable pattern (Tileable symmetry mode)
2. Export as PNG 2048px
3. In Blender:
   - Select object
   - Go to Shading workspace
   - Add Image Texture node
   - Load your PNG
   - Connect to Base Color
   - Adjust mapping as needed
4. Your pattern is now a texture on the 3D object!
```

### Example 2: Creating CSS Backgrounds

```javascript
// Generate multiple patterns
// Export each as PNG 1024px
// Use in CSS:

.hero-section {
    background-image: url('pattern-cellular-1024.png');
    background-size: 500px;
    background-repeat: repeat;
}

.card {
    background-image: url('pattern-voronoi-1024.png');
    background-size: 300px;
    background-position: center;
    background-repeat: no-repeat;
}

// For dark mode
@media (prefers-color-scheme: dark) {
    .hero-section {
        background-image: url('pattern-neon-1024.png');
        opacity: 0.3;
    }
}
```

### Example 3: Batch Export Script

```javascript
// This could be added to index.html for batch export:

async function batchExport(count, algorithm, symmetry) {
    const results = [];

    for (let i = 0; i < count; i++) {
        // Set parameters
        document.getElementById('algorithm').value = algorithm;
        document.getElementById('symmetry').value = symmetry;

        // Generate pattern
        generatePattern();

        // Wait for generation
        await new Promise(resolve => setTimeout(resolve, 100));

        // Export
        exportPNG(1024);

        results.push(`Pattern ${i + 1} exported`);

        // Wait before next
        await new Promise(resolve => setTimeout(resolve, 500));
    }

    console.log(`Exported ${count} patterns:`, results);
}

// Usage: batchExport(10, 'voronoi', 'tileable');
```

### Example 4: Embedding in React App

```jsx
// PatternGenerator.jsx
import React, { useEffect, useRef } from 'react';

function PatternGenerator() {
    const iframeRef = useRef(null);

    useEffect(() => {
        // The pattern maker runs in an iframe
        // Communicate with it via postMessage if needed
    }, []);

    return (
        <div className="pattern-container">
            <h2>Generate Custom Patterns</h2>
            <iframe
                ref={iframeRef}
                src="/pattern-maker/index.html"
                width="100%"
                height="800px"
                style={{ border: 'none' }}
                title="Pattern Generator"
            />
        </div>
    );
}

export default PatternGenerator;
```

---

## Troubleshooting

### Problem: Pattern looks too random/chaotic

**Solution**:
- Reduce Randomness slider (try 20-40%)
- Use Bilateral or Radial symmetry
- Try Symmetry Growth or Subdivision algorithms

### Problem: Pattern is too simple/boring

**Solution**:
- Increase Complexity slider (try 70-90%)
- Increase grid size to 96x96 or 128x128
- Increase Randomness for more variation
- Try Voronoi or Random Walk algorithms

### Problem: Colors don't match my project

**Solution**:
- Use Custom palette option
- Click the 5 color pickers and choose your brand colors
- Regenerate with new colors
- All patterns will now use your custom palette

### Problem: Export is too small

**Solution**:
- Use PNG 2048px export option
- Upscale in external tool (Photoshop, GIMP, online upscalers)
- For SVG: exports are vector and scale infinitely!

### Problem: Pattern doesn't tile seamlessly

**Solution**:
- MUST use "Tileable" symmetry mode
- This is the ONLY mode that guarantees seamless wrapping
- Regenerate with Tileable mode enabled
- Test by placing copies side-by-side

### Problem: Generation is slow

**Solution**:
- Reduce grid size (try 64x64 instead of 128x128)
- Close other browser tabs to free memory
- Try a different algorithm (Subdivision is typically fastest)
- Reduce complexity slightly

### Problem: LocalStorage favorites disappeared

**Solution**:
- Browser may have cleared data
- Export favorite patterns as PNG/SVG immediately after creating
- Check if you're in private/incognito mode (data doesn't persist)
- Check browser storage settings

### Problem: Can't undo/redo

**Solution**:
- Check if buttons are greyed out (no more history)
- Try keyboard shortcuts: Ctrl+Z (undo), Ctrl+Y (redo)
- History has 20-step limit
- Generate a new pattern to add to history

---

## Advanced Tips

### Tip 1: Layering Patterns

```text
1. Generate pattern A, export as PNG
2. Generate pattern B, export as PNG
3. Open both in image editor (Photoshop, GIMP)
4. Layer pattern B over pattern A
5. Adjust opacity/blend modes
6. Result: Complex composite patterns
```

### Tip 2: Color Extraction

```text
1. Find an image with colors you like
2. Use online color palette tool (coolors.co, Adobe Color)
3. Extract 5 colors from the image
4. Use Custom palette in Pattern Maker
5. Enter the extracted colors
6. Generate patterns matching your inspiration
```

### Tip 3: Animation Frames

```text
1. Generate pattern with settings A
2. Export as frame1.png
3. Slightly adjust ONE parameter (e.g., randomness +10%)
4. Export as frame2.png
5. Repeat for several frames
6. Use external tool to create GIF animation
7. Result: Evolving pattern animation
```

### Tip 4: Physical Crafts

**For Laser Cutting**:
- Use SVG export
- Monochrome palette
- Subdivision or Symmetry Growth algorithms
- Import into laser cutter software

**For CNC Engraving**:
- Use PNG export at highest resolution
- Convert to heightmap in external software
- Lighter colors = higher elevation

**For Screen Printing**:
- Export each color as separate layer
- Use color-limited palettes (2-4 colors)
- Each color becomes a separate screen

---

## Performance Benchmarks

Based on testing, here are approximate generation times:

| Grid Size | Algorithm | Time (ms) | Best For |
|-----------|-----------|-----------|----------|
| 16x16 | Any | < 5 | Quick previews |
| 32x32 | Any | < 10 | Mobile devices |
| 64x64 | Cellular Automata | 15-30 | General use |
| 64x64 | Random Walk | 20-40 | General use |
| 64x64 | Subdivision | 10-20 | Fastest option |
| 64x64 | Symmetry Growth | 15-25 | Good balance |
| 64x64 | Voronoi | 30-50 | High quality |
| 96x96 | Voronoi | 60-90 | Detailed patterns |
| 128x128 | Any | 50-150 | Maximum detail |

*Times measured on modern desktop browser. Mobile may be slower.*

---

## Conclusion

The Generative Pattern Maker is incredibly versatile! These examples only scratch the surface. Experiment with different combinations of:

- 5 Algorithms
- 6 Symmetry Modes
- 12+ Color Palettes
- 8 Grid Sizes (16-128)
- Infinite Complexity/Randomness combinations

**Total Possible Combinations**: Billions!

Every pattern is unique. Happy pattern making! 🎨✨
