The renderer exposes these parameters for runtime adjustment:

```python
renderer = CelRenderer(...)

# Shading bands (2-5 typical, higher = smoother)
renderer.shade_bands = 3

# Ambient light level (0.0-1.0)
renderer.ambient_strength = 0.15

# Rim lighting
renderer.rim_enabled = True
renderer.rim_power = 3.0       # Falloff (2-4 typical)
renderer.rim_strength = 0.4    # Intensity (0-1)
renderer.rim_color = [1.0, 1.0, 1.0]

# Outlines
renderer.outline_enabled = True
renderer.outline_width = 0.02  # Relative to object size
renderer.outline_color = [0.0, 0.0, 0.0]

# Shadows
renderer.shadows_enabled = True
renderer.shadow_bias = 0.005   # Depth bias for shadow acne
```