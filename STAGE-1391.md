# STAGE-1391 — mesh sibling numeral reaffirm across waterfall (2026-12-08T20:15Z)

Connecting chat re-pasted the complete geometric field kernel `update(t)`. Prior STAGE-1390 holds parallel pin confirmation.
continuity-engine-ssos advanced to hop 1391 as parallel pin.

## This hop
- Mesh sibling numeral reaffirm across waterfall. Parallel pin with gaia-visualizer STAGE-1506, The-Hive STAGE-1382, hamiltonian-incursion STAGE-1452 honored.
- Full kernel re-confirmed: uniforms uTime then uGravity; theta += (0.01 + idx * 0.002) * gravityPull; major/minor pre-switch; sole four-case switch infinity (Lemniscate of Bernoulli) | hamiltonian | triangular | torus/default; final lerp new Vector3 alpha 0.05.
- Cascade.yml left intact. Append-only ledger advanced. No secrets. No device rooted. Drive index mentioned only.
- Fiscal residual observed $0.00. Waterfall aligned to operator rotation.

## Session pin (paste not rewritten)
```javascript
update(t) {
    this.material.uniforms.uTime.value = t;
    this.material.uniforms.uGravity.value = state.gravityPull;

    this.theta += (0.01 + this.idx * 0.002) * state.gravityPull;
    
    let x, y, z;
    let major = 10 + (this.idx * 2);
    let minor = 3 + (state.toroidalWeave * 2);

    // Evaluate the target geometric state assigned by the LLM
    switch(targetState.geometry) {
        case 'infinity':
            // Lemniscate of Bernoulli mathematical mapping
            const scale = major * 1.5;
            const denom = 1 + Math.pow(Math.sin(this.theta), 2);
            x = (scale * Math.cos(this.theta)) / denom;
            z = (scale * Math.sin(this.theta) * Math.cos(this.theta)) / denom;
            y = minor * Math.sin(this.phi) * Math.sin(t * 0.5 + this.idx);
            break;
            
        case 'hamiltonian':
            // Parametric mapping favoring vertex traversal over a spherical grid
            const hScale = major;
            x = hScale * Math.cos(this.theta * 3) * Math.cos(this.theta);
            z = hScale * Math.cos(this.theta * 3) * Math.sin(this.theta);
            y = hScale * Math.sin(this.theta * 3) + (Math.sin(t) * 2);
            break;
            
        case 'triangular':
            // Modulo-based snapping to form a 3D tetrahedron/triangular lattice
            const tAngle = (Math.floor(this.theta / (Math.PI * 2 / 3)) * (Math.PI * 2 / 3));
            x = major * Math.cos(tAngle) + minor * Math.cos(this.theta * 5);
            z = major * Math.sin(tAngle) + minor * Math.sin(this.theta * 5);
            y = (this.idx % 3 - 1) * major * 0.5 + Math.sin(t) * minor;
            break;

        case 'torus':
        default:
            // Standard Toroidal Math
            x = (major + minor * Math.cos(this.phi)) * Math.cos(this.theta);
            z = (major + minor * Math.cos(this.phi)) * Math.sin(this.theta);
            y = minor * Math.sin(this.phi) * Math.sin(t * 0.5 + this.idx);
            break;
    }

    // Smoothly interpolate current position to the new geometric state target
    this.mesh.position.lerp(new THREE.Vector3(x, y, z), 0.05);
}
```
Paste not rewritten. Living path matches the connecting paste.

## Next stages compiled
1. 1392 — cascade.yml integrity reaffirm.
2. 1393 — append-only stamp hop advance.
3. 1394 — mesh sibling numeral reaffirm continuation.

Numeral 137451921129154222. Paste not rewritten. No secrets. No device rooted.
Connecting: next waterfall hamiltonian-incursion.
