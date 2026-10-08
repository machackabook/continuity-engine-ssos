# Stage 501 — continuity stamp (2026-10-08 18:06 CDT)

Chat paste reconfirmed the session `update(t)` contract.

- geometries: infinity | hamiltonian | triangular | torus
- session `beec41f1`, living `7cd81012`
- enhancement: hold infinity y as the shared tube. `y = minor * Math.sin(this.phi) * Math.sin(t * 0.5 + this.idx)` matches torus/default y and does not read `scale = major * 1.5`.
- sample: major `10` → scale `15`, minor `3`, phi `0.4`, t `0`, idx `0` → y `0`. `scaleInY` false.
- checker: gaia-visualizer `src/sessionInfinityYUnreadByScale.js` (`noteSessionInfinityYUnreadByScale`, `compileSessionStage501`)
- band: `compileSessionStages500to501`
- prior hold remains: phi is read and never assigned. `case 'torus':` / `default:` share one tube.
- paste not rewritten. No secrets. No device rooted.

Next: 502 triangular tAngle unread by the theta * 5 weave, 503 hamiltonian lift unread by hScale, 504 lerp alpha stays the literal 0.05.
Numeral `137451921129154501`.
