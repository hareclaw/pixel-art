# 像素画板 / Pixel Art Studio

## 1. Project Overview

- **Project Name**: Pixel Art Studio
- **Type**: Interactive canvas drawing tool
- **Core Functionality**: A satisfying pixel art drawing experience with vibrant visual feedback
- **Target Users**: Casual creators, pixel art enthusiasts

## 2. Visual & Rendering Specification

### Scene Setup
- Dark theme with neon accents (cyberpunk aesthetic)
- Grid-based canvas with visible gridlines
- Animated background with subtle gradient shift

### Color Scheme
- **Background**: Deep charcoal (#0a0a0f) with subtle noise texture
- **Canvas**: Slightly lighter (#1a1a24) with crisp grid lines (#2a2a3a)
- **Accent Colors**: Neon cyan (#00fff2), Electric pink (#ff00aa), Lime (#aaff00)
- **UI Elements**: Frosted glass effect with backdrop blur

### Visual Effects
- Pixel placement: Scale bounce animation + glow pulse
- Hover state: Cell highlights with color preview
- Canvas border: Animated gradient border (cyan → pink → lime cycle)
- Button interactions: Ripple effect + color glow
- Clear canvas: Cascade fade-out animation

## 3. Canvas Specification

- **Grid Size**: 32x32 pixels (configurable)
- **Cell Size**: Responsive, calculated from canvas container
- **Default Colors**: Black canvas background
- **Grid Lines**: 1px, semi-transparent

## 4. Interaction Specification

### Drawing
- Click to place single pixel
- Click + drag for continuous drawing
- Right-click or hold Shift to erase (return to background)

### Controls
- **Color Picker**: Native HTML5 color input with custom styling
- **Brush Size**: 1px (single cell per action)
- **Clear Button**: Clears entire canvas with animation
- **Save Button**: Exports canvas as PNG

### Keyboard Shortcuts
- `C` - Clear canvas
- `S` - Save as PNG
- `E` - Toggle eraser mode

## 5. UI Layout

```
┌─────────────────────────────────────────┐
│           PIXEL ART STUDIO              │
│         (animated title text)           │
├─────────────────────────────────────────┤
│  ┌─────────────────────────────────┐    │
│  │                                 │    │
│  │         32x32 CANVAS            │    │
│  │                                 │    │
│  └─────────────────────────────────┘    │
├─────────────────────────────────────────┤
│  [🎨 Color] [🖌️ Eraser] [🗑️ Clear] [💾 Save] │
└─────────────────────────────────────────┘
```

## 6. Animation Details

### Pixel Placement
```javascript
// On pixel draw:
// 1. Scale from 0 → 1.2 → 1 (150ms, ease-out)
// 2. Glow pulse radiating outward (opacity 0.8 → 0, scale 1 → 2, 300ms)
```

### Background Gradient
- Slow rotation of linear gradient (20s cycle)
- Colors: #0a0a0f → #1a0a2e → #0a1a2e → #0a0a0f

### Button Hover
- Scale 1 → 1.05
- Box-shadow glow intensifies
- Transition: 200ms ease-out

## 7. Acceptance Criteria

1. ✅ Canvas renders 32x32 grid of clickable cells
2. ✅ Clicking a cell fills it with selected color
3. ✅ Dragging while holding mouse continuously draws
4. ✅ Color picker changes the active drawing color
5. ✅ Eraser tool fills cells with background color
6. ✅ Clear button resets entire canvas with animation
7. ✅ Save button downloads canvas as PNG file
8. ✅ All interactions have satisfying visual feedback
9. ✅ Responsive design works on different screen sizes
10. ✅ No console errors during normal operation
