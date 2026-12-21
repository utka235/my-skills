# Which visual for which idea

Pick the visual by the *shape of the idea*, not by the subject. One section = one main visual.

| Kind of idea | Best visual | Examples |
|---|---|---|
| Spatial structure (what's where, how parts fit) | **3D model**, rotatable, with labels and "explode"/cross-section toggle | atom/molecule, DNA, heart, engine, crystal lattice, building, cell |
| Motion in space | **Animated 3D scene** with play/pause + speed slider | orbits, gears, waves, blood flow, tectonic plates |
| Cause → effect ("what if I change X?") | **Slider bound to model or chart** + live caption + live formula | gravity vs mass, interest rate vs payment, temperature vs reaction speed |
| Function of 1 variable | 2D line chart with draggable parameter | y = a·sin(bx), supply/demand curves |
| Function of 2 variables / landscape | **3D surface** (BufferGeometry mesh with color by height) | potential energy, loss surface in ML, terrain, probability density |
| Field (vector/force) | 3D arrows grid or animated particles following the field | magnetic/electric field, wind, fluid flow |
| Process / sequence of steps | Stepper (Next/Back) driving an animated diagram (SVG or 3D) | mitosis, TCP handshake, photosynthesis, how a law is passed |
| Comparison of quantities | Bar chart; for huge ranges — log scale toggle or 3D scale walk | sizes of planets, budgets, energy densities |
| Change over time | Timeline + line/area chart with a time scrubber | history events, climate data, population |
| Proportions / parts of a whole | Stacked bar or treemap (avoid pie with >5 slices) | budget structure, composition of air |
| Network / relationships | Force-directed graph (D3) or 3D node graph | neural network, food web, alliances |
| Probability / randomness | Simulation: run N trials with a button, histogram builds up live | Monty Hall, central limit theorem, dice |
| Abstract math objects | 3D geometry with transforms (matrix sliders) | linear transformations, vectors, 4D projections, topology |
| Competing explanations | Toggle "View A / View B" that switches the same visual between models | geocentric vs heliocentric, wave vs particle, economic schools |

## Patterns that work well

- **Explode view**: slider 0→1 moves parts outward along their direction from the center — instantly shows internal structure.
- **Cross-section**: `renderer.localClippingEnabled = true` + a clipping plane moved by a slider.
- **Scale honesty toggle**: "real scale" vs "readable scale" button — teaches how big/small things really are.
- **Highlight on hover/click**: raycasting on meshes → highlight part and show its description in a side panel.
- **Live formula**: KaTeX-rendered formula where numbers update with the slider, e.g. `F = G·m₁·m₂/r² = 3.2·10²² Н`.
- **Before/after toggle** for misconceptions: show the wrong mental model, then the correct one, in the same visual.
- **Guided tour**: "Show me" button that animates the camera to the next interesting spot (tween camera.position, then camera.lookAt the spot).

## Three.js snippets

Surface z = f(x, y):
```js
const N = 80, size = 6;
const g = new THREE.PlaneGeometry(size, size, N, N);
g.rotateX(-Math.PI / 2);
const pos = g.attributes.position, colors = [];
for (let i = 0; i < pos.count; i++) {
  const x = pos.getX(i), z = pos.getZ(i);
  const y = f(x, z); pos.setY(i, y);
  const c = new THREE.Color().setHSL(0.66 - 0.66 * ((y + 1) / 2), 0.8, 0.5);
  colors.push(c.r, c.g, c.b);
}
g.setAttribute('color', new THREE.Float32BufferAttribute(colors, 3));
g.computeVertexNormals();
scene.add(new THREE.Mesh(g, new THREE.MeshStandardMaterial({ vertexColors: true, side: THREE.DoubleSide })));
```

Arrow (vector):
```js
scene.add(new THREE.ArrowHelper(dir.normalize(), origin, length, 0xffaa00, 0.2, 0.1));
```

Tube along a curve (DNA strand, orbit, path):
```js
const curve = new THREE.CatmullRomCurve3(points);
scene.add(new THREE.Mesh(new THREE.TubeGeometry(curve, 200, 0.05, 8), mat));
```

Clickable parts:
```js
const ray = new THREE.Raycaster(), m = new THREE.Vector2();
canvas.addEventListener('click', e => {
  const r = canvas.getBoundingClientRect();
  m.set(((e.clientX - r.left) / r.width) * 2 - 1, -((e.clientY - r.top) / r.height) * 2 + 1);
  ray.setFromCamera(m, camera);
  const hit = ray.intersectObjects(clickable)[0];
  if (hit) showInfo(hit.object.userData.info);
});
```
