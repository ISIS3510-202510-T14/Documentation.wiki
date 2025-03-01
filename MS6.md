# 1. Colour Palette and Its Rationale

## 1.1 Colour Palette

![PaletaColores](https://github.com/user-attachments/assets/38749292-dda7-4c1e-884b-5479af6abc8a)


## 1.2. Rationale for the Selected Color Palette
### 1. *Use of HSL (Hue, Saturation, Lightness)*  
- *Human-friendly:*  
  The palette is defined entirely using the HSL color space, offering intuitive control over color choices. HSL allows direct manipulation of colors based on human perception rather than opaque hex or RGB values, making it easier to create coherent and visually pleasing schemes.

- *Practical Adjustments:*  
  By working with hue, saturation, and lightness independently, the palette achieves subtle adjustments without unintentionally shifting to undesired colors.

---

### 2. *Greyscale (Warm-Neutral Greys)*  
- *Not Pure Grey:*  
  The chosen greys (hue: 30°, saturation: ~6%) align with the concept that "greys don’t have to be grey." Rather than neutral (0% saturation) greys, these slightly warm greys give the interface a subtly inviting feel, preventing it from feeling cold or sterile—ideal for extended dark-mode usage.

- *Comprehensive Shades:*  
  Nine distinct shades (from darkest grey900 at 8% lightness up to grey100 at 95%) provide flexibility for creating clear hierarchies, depth, and layering without relying on opacity or dynamic color functions.

- *Accessibility:*  
  The broad range ensures strong contrast for readability (e.g., grey900 as text on grey100 backgrounds meets or exceeds WCAG guidelines).

---

### 3. *Purple as Primary (Vibrant yet Balanced)*  
- *Intentional Hue (around 270°):*  
  Purple conveys creativity and fun, aligning perfectly with the desired "fun" personality. The base purple (purple500: hue 270°, saturation 80%, lightness 50%) is vivid enough to function well as a primary color for CTAs and brand elements without overpowering users in a dark-mode context.

- *Perceptual Brightness Adjustments:*  
  Darker shades (purple900, purple800) slightly shift hue towards cooler blue (264–265°), consistent with theory recommendations about adjusting hues for perceived brightness. This prevents darker purples from appearing muddy or dull.

- *Preserved Saturation at Lightness Extremes:*  
  Lighter shades (purple100, purple200) maintain or slightly enhance saturation to avoid washed-out appearances. This ensures they remain visually vibrant even at higher lightness values.

---

### 4. *Accent Colors (Error, Success, Warning)*  
- *Clear Visual Semantics:*  
  Accent colors follow clearly defined semantic roles:
  
  - *Error (Red, hue ~0°):*  
    Chosen for intuitive recognition of negative states. Variations (errorLight, error, errorDark) provide enough flexibility for interactive feedback (e.g., hover, active states).
  
  - *Success (Teal, hue ~180°):*  
    Teal is selected instead of pure green because it feels fresh and vibrant, providing good contrast in dark mode without clashing against purple or grey shades.
  
  - *Warning (Orange-Yellow, hue ~46–50°):*  
    Slightly shifted away from pure yellow (60°) to improve readability and prevent overly bright or distracting appearances.

- *Accessibility and Usability:*  
  Each accent category offers multiple shades to meet accessibility contrast ratios without compromising aesthetic quality, aligning with the theory’s notion that "accessible doesn’t have to mean ugly."

- *Multiple Channels for Communication:*  
  By defining clear semantic roles and shades, the design ensures visual communication doesn't rely solely on color, respecting colorblind users and accessibility guidelines.

---

### 5. *Dark Theme Orientation*  
- *Contrast and Readability:*  
  The overall palette was explicitly designed for a dark background (grey900). Each color is tested for readability and appropriate contrast, ensuring compliance with accessibility standards (WCAG guidelines).

- *Depth and Hierarchy:*  
  The clearly defined steps in grey and purple scales facilitate visual hierarchy, essential for complex UIs. The darkest shades are ideal for backgrounds, medium shades for layers and cards, and the brightest shades for highlights and interactive elements.

- *Fun yet Comfortable:*  
  The combination of warm greys and vibrant purples results in a dark theme that feels engaging and enjoyable ("fun") rather than stark or overly professional, perfectly matching the specified brand personality.

---