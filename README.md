# 列車動力學模擬 Train Dynamics

Single-file, zero-dependency interactive simulator (zh-Hant UI).

- Davis resistance `R = m_t (a + b v + c v²)`, traction characteristic
  `F = min(F0, P/v, μ·m_adh·g)`, gradient + curve resistance.
- Braking distance/time and regenerative-braking energy recovery by
  velocity-domain numerical integration (`s = ∫ v/a(v) dv`), regen power
  cap + low-speed fade-out, friction blending.
- RK4 acceleration run, equilibrium (balancing) speed, presets
  (EMU / HSR / freight / metro).

Open `index.html` in any browser. Teaching model with approximate
parameters — not for operational or engineering use.
