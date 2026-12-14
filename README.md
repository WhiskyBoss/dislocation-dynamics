# 差排動力學 Dislocation Dynamics

2D discrete dislocation dynamics with Peach–Koehler forces, in a single self-contained `index.html` (zero external dependencies, zh-Hant UI).

## Features
- Edge dislocations (⊥/⊤) with analytic stress fields σxx, σyy, σxy (D = μb/2π(1−ν), core-cutoff regularisation)
- Peach–Koehler force F = (σ·b) × ξ from applied shear stress plus all pairwise interactions; overdamped glide v = F/B(T), optional much slower climb
- Frank–Read sources emitting dipoles when |τ| > τc = μb/L, with cooldown
- Annihilation of opposite-sign dislocations within a capture radius; impenetrable obstacle wall producing pile-ups
- Presets: random ensemble, pile-up, Frank–Read source, dipole annihilation
- Live statistics: dislocation density ρ, mean speed, cumulative plastic shear strain, Orowan rate γ̇ = ρb·v̄, annihilation/emission counts, FR critical stress
- `window.__app` exposes the pure core (`stressEdge`, `peachKoehler`, `frankReadCritical`, `stepSim`, `annihilate`, …) for headless testing

## Disclaimer
2D 近似／教學模型 (2D approximation / teaching model). Non-profit educational use only. Single slip system, point-dislocation approximation, schematic velocity/time scales, not calibrated to any real alloy. No cross-slip, jogs, image forces, or 3D line tension (Frank–Read bowing replaced by the critical-stress criterion). Not for strength design or process decisions.
