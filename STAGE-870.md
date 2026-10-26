# STAGE-870 — Hold infinity lemniscate denom shared by x and z only; y unread by denom (parallel from gaia-visualizer) (2026-10-26)

Connecting chat re-pasted the complete `update(t)` for the geometric field.

## Kernel held (paste not rewritten)
- infinity: denom = 1 + Math.pow(Math.sin(this.theta), 2) shared by x and z only
- y = minor * Math.sin(this.phi) * Math.sin(t * 0.5 + this.idx) unread by denom
- scale = major * 1.5
- sole four-case switch
- session allocates new Vector3 in lerp
- phi external

## Next stages compiled
- 871: hold hamiltonian y lift sin(t)*2 free of hScale/minor
- 872: hold triangular floor snap to 2π/3 and y sector free of theta*5

Numeral 137451921129154222. Paste not rewritten. No secrets. No device rooted.
Connecting: gaia-visualizer / The-Hive / hamiltonian-incursion stage pins advanced in parallel where applicable.
