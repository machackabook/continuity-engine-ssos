# STAGE-819 — Re-pin full update(t) kernel from current chat paste (2026-10-23)

Connecting chat re-pasted the complete `update(t)` for the geometric field. Mirrored into continuity-engine-ssos as the next mesh hop after living-bibliography-continuity-engine 818 and gaia-visualizer 817.

## Session pin
- session hash `beec41f1`. Living hash `7cd81012`.
- Full kernel held exactly as pasted:
  - uniforms: `this.material.uniforms.uTime.value = t;` then `this.material.uniforms.uGravity.value = state.gravityPull;`
  - theta step: `this.theta += (0.01 + this.idx * 0.002) * state.gravityPull;`
  - major = `10 + (this.idx * 2)`; minor = `3 + (state.toroidalWeave * 2)` assigned before switch.
  - switch(targetState.geometry) sole four-case dispatcher:
    - infinity: Lemniscate of Bernoulli; scale = major * 1.5; denom = 1 + sin(theta)^2 shared by x and z only; y = minor * sin(phi) * sin(t * 0.5 + idx)
    - hamiltonian: hScale = major; x/z free of minor; y = hScale * sin(theta * 3) + sin(t) * 2 (lift unread by hScale/minor/phi)
    - triangular: tAngle = floor(theta / (2π/3)) * (2π/3); ripple on raw theta*5 for x/z minor; y sector = (idx % 3 - 1) * major * 0.5 + sin(t) * minor (free of theta*5)
    - torus/default: tube (major + minor * cos(phi)) shared by x/z; y = minor * sin(phi) * sin(t * 0.5 + idx)
  - final: `this.mesh.position.lerp(new THREE.Vector3(x, y, z), 0.05);` (session allocates; living may reuse target)
- Phi referenced but never assigned inside the paste (external).
- Paste not rewritten. No secrets.

## Enhancement this hop
Full kernel re-pinned from current environment chat. Switch remains sole four-case. All formulas held as pasted. Waterfall advanced.

## Compiled next stages
1. 820 — hold phi unread / external in the session paste.
2. 821 — hold session Vector3 allocation inside lerp with literal alpha 0.05 (living may reuse).
3. 822 — hold toroidalWeave external source for minor radius.

Numeral 137451921129154222.
Connecting: gaia-visualizer hop 817 / living-bibliography-continuity-engine hop 818 stage pins advanced in parallel where applicable.
