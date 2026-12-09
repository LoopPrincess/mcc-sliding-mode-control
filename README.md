# mcc-sliding-mode-control
Sliding mode speed control of a DC motor, simulated in MATLAB/Simulink, with load torque disturbance rejection
# Sliding Mode Speed Control of a DC Motor

Sliding mode control of the speed of a separately excited DC motor, simulated in **MATLAB/Simulink**. 

> Course project for Nonlinear Control.

![Angular speed](results/vitesse.png)

## Objective

Make the angular speed `Ω` follow a reference `Ω_ref` by acting on the armature voltage `U_a`, despite a load torque `C_r` applied suddenly.

## 1. Motor model

State variables: speed `Ω` and armature current `I_a`. Control input: `U_a`. Disturbance: `C_r`.

$$\dot\Omega = -\frac{f}{J}\,\Omega + \frac{k}{J}\,I_a - \frac{1}{J}\,C_r$$

$$\dot I_a = -\frac{k}{L_a}\,\Omega - \frac{R_a}{L_a}\,I_a + \frac{1}{L_a}\,U_a$$

Physical relations:

$$C_m = k\,I_a \qquad E = k\,\Omega \qquad J\,\dot\Omega = C_m - C_r - f\,\Omega$$

## 2. Parameters

| Parameter | Value |
|---|---|
| Motor constant `k` | 0.67 |
| Armature resistance `R_a` | 4.2 Ω |
| Armature inductance `L_a` | 0.032 H |
| Inertia `J` | 0.003 kg·m² |
| Friction `f` | 0 |
| Speed reference `Ω_ref` | 100 rad/s |
| Load torque `C_r` | 5 N·m, applied at t = 0.3 s |
| Surface slope `c` | 100 |
| Switching gain `η` | 50 V |

## 3. Sliding mode control law

**Tracking error**

$$e_1 = \Omega - \Omega_{ref}, \qquad e_2 = \dot e_1 = \dot\Omega$$

**Sliding surface**

$$S = c\,(\Omega - \Omega_{ref}) + \dot\Omega, \qquad c > 0$$

**Equivalent control** (obtained by solving `Ṡ = 0`)

$$U_{eq} = k\,\Omega + R_a\,I_a - \frac{L_a\,(c\,J - f)}{k}\,\dot\Omega$$

**Switching (nominal) control**

$$U_N = -\eta\,\mathrm{sign}(S), \qquad \eta > 0$$

**Final control law**

$$\boxed{U_a = U_{eq} + U_N}$$

## 4. Stability (Lyapunov analysis)

$$V = \tfrac{1}{2}\,S^2$$

With the control law above, the surface dynamics reduce to:

$$\dot S = \frac{k}{J\,L_a}\,U_N$$

so that:

$$\dot V = S\,\dot S = -\frac{k\,\eta}{J\,L_a}\,|S| < 0 \quad (S \neq 0)$$

The surface `S = 0` is therefore reached in finite time:

$$t_r = \frac{|S(0)|\;J\,L_a}{k\,\eta}$$

Once on the surface (`S = 0`), the speed error decays exponentially:

$$e_1(t) = e_1(0)\,e^{-c\,t}$$

## 5. Repository structure

```
├── README.md
├── README.fr.md
├── docs/developpement_mathematique.pdf
├── simulink/mcc_smc.slx
└── results/
```

The handwritten mathematical derivation (in French) is in `docs/developpement_mathematique.pdf`.

## 6. How to run

1. Open MATLAB (Simulink required) and go to the `matlab/` folder.
2. Run `build_mcc_smc`: the model `mcc_smc` is built automatically.
3. Start the simulation with `sim('mcc_smc')`, then open the Scope.

The Scope has 5 inputs: `Ω`, `I_a`, `S`, `U_a`, `U_N`. Parameters can be changed at the top of the script.

## 7. Results

- The speed reaches the 100 rad/s reference in about 0.05 s, with no overshoot.
- At t = 0.3 s the load torque causes a small speed dip (about 3 rad/s), recovered within a few milliseconds.
- The surface `S` returns to 0 about 5 ms after the disturbance.
- In steady state, `I_a = C_r / k` (about 7.46 A for `C_r` = 5 N·m).
- The `sign(S)` term causes **chattering** on `U_a` (expected with sliding mode control).

## 8. Limitations and future work

- Reduce chattering by replacing `sign(S)` with `sat(S/φ)` or `tanh(S/φ)`.
- Limit the start-up current (about 14.7 A).
- Add armature voltage saturation (±220 V).
- Test robustness to a variation of `R_a`.

## References

- Nonlinear Control course, Pr. A. Barra, FSAC, Hassan II University of Casablanca.
- A. Dahdouh, A. Boudia, *Commande en vitesse d'un moteur à courant continu par backstepping*, University of M'sila, 2013.

## Author

Bahija Hameras · [LinkedIn](https://www.linkedin.com/in/bahija-hameras-827002256) · [GitHub](https://github.com/LoopPrincess)
