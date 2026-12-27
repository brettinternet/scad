# Flowerpot hole support

This is a flowerpot adapter for the suspended supports on the front of [this playhouse](https://www.amazon.com/dp/B07ZB14C1R).

The model has a 114.3 mm (4.5 in) outer diameter, a 93.98 mm (3.7 in) inner diameter, and a 2.5 mm (0.25 cm) thickness. These values are defined at the top of `adapter.scad` and can be adjusted before rendering.

Render the STL from the repository root:

```sh
mise exec task -- task render
```

The generated model is written to `build/flowerpot-hole-support-adapter.stl`.
