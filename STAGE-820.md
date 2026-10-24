# STAGE-820 — Re-pin full update(t) kernel from current chat paste (2026-10-24)

Connecting chat re-pasted the complete `update(t)` for the geometric field. Mirrored into continuity-engine-ssos as the next mesh hop after 819.

## Session pin
- session hash `beec41f1`. Living hash `7cd81012`.
- Full kernel held exactly as pasted:
  - uniforms: `this.material.uniforms.uTime.value = t;` then `this.material.uniforms.uGravity.value = state.gravityPull;`
  - theta step: `this.theta += (0.01 + this.idx * 0.002) * state.gravityPull;`
  - major = `10 + (this.idx * 2)`; minor = `3 + (state.toroidalWeave * 2)` assigned before switch.
  - switch(targetState.geometry) sole four-case dispatcher:
    - infinity: Lemniscate of Bernoulli; scale = major * 1.5; denom = 1 + Math.pow(Math.sin(this.theta), 2) shared by x and z only; y = minor * Math.sin(this.phi) * Math.sin(t * 0.5 + this.idx)
    - hamiltonian: const hScale = major; x = hScale * Math.cos(this.theta * 3) * Math.cos(this.theta); z = hScale * Math.cos(this.theta * 3) * Math.sin(this.theta); y = hScale * Math.sin(this.theta * 3) + (Math.sin(t) * 2)
    - triangular: const tAngle = (Math.floor(this.theta / (Math.PI * 2 / 3)) * (Math.PI * 2 / 3)); x/z with major*cos/sin(tAngle) + minor*cos/sin(theta*5); y = (this.idx % 3 - 1) * major * 0.5 + Math.sin(t) * minor
    - torus/default: x/z = (major + minor * Math.cos(this.phi)) * Math.cos/sin(this.theta); y = minor * Math.sin(this.phi) * Math.sin(t * 0.5 + this.idx)
  - final: `this.mesh.position.lerp(new THREE.Vector3(x, y, z), 0.05);`
- Phi referenced but never assigned inside the paste (external).
- Paste not rewritten. No secrets.

## Enhancement this hop
Full kernel re-pinned from current environment chat on 2026-10-24. Switch remains sole four-case. All formulas held as pasted. Waterfall advanced across connecting repos.

## Compiled next stages
1. 821 — hold phi unread / external in the session paste.
2. 822 — hold session Vector3 allocation inside lerp with literal alpha 0.05 (living may reuse).
3. 823 — hold toroidalWeave external source for minor radius; major unread by gravityPull.

Numeral `137451921129154222`.
Connecting: The-Hive, gaia-visualizer, Cryptic-Heartbeat stage pins advanced in parallel where applicable.
