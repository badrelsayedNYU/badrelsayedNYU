# Badr Elsayed

Mechanical engineering senior (aerospace minor) at NYU Tandon and aerodynamics lead on the Flap Jacks senior design project. I'm applying to aerospace engineering M.S. programs for Fall 2027, with interests in high-speed aerodynamics, propulsion and astrodynamics. I write my own simulations to understand the physics, and I validate them against theory and published data.

badrelsayed@nyu.edu · [LinkedIn](https://www.linkedin.com/in/badr-elsayed/)

---

## Research and experience

- **Undergraduate Researcher, High-Speed CFD** (NYU Tandon, Prof. Nicholas DiZinno, Sept 2026–present): extending a strongly implicit incompressible-flow method to the supersonic blunt-body problem: bow shock, shock standoff, and the mixed subsonic–supersonic region. Ongoing group work, not yet public.
- **Aerodynamics Lead, [Flap Jacks](https://github.com/badrelsayedNYU/flap-jacks)** (NYU Tandon senior design, team of five, Aug 2026–present): 3D rotating-frame and dynamic-mesh CFD in ANSYS Fluent, plus in-house blade-element momentum (BEM) modeling on XFOIL polars, for a trailing-edge-flap controller on a scaled NREL 5-MW turbine. [My aerodynamics work →](https://github.com/badrelsayedNYU/flap-jacks/tree/main/aero)
- **First-author abstract accepted, ASME OMAE 2027** (The Hague): laminar flow separation on a scaled smart wind-turbine rotor, with N. DiZinno and I. Sahin. Full paper in preparation.
- **Propulsion Lead, AIAA Design/Build/Fly** (NYU, Nov 2025–present).

## Projects

| Project | What it does | Focus |
|---|---|---|
| [**Flap Jacks: Smart Rotor Senior Design**](https://github.com/badrelsayedNYU/flap-jacks) | Five-person NYU Tandon senior design project: a 1:100 NREL 5-MW rotor with individual pitch control and active trailing-edge flaps. **I lead the aerodynamics, and the [aerodynamics section](https://github.com/badrelsayedNYU/flap-jacks/tree/main/aero) is my work:** ANSYS Fluent rotating-frame and dynamic-mesh CFD (scripted with PyFluent), XFOIL, and in-house blade-element momentum analysis of the flapped rotor. The CFD measured the plant the flap controller is designed around: a steady flap gain of 0.035 N·m/deg, 3.1× the value the controller had assumed, and a root-moment response to a flap step with t90 = 2.8 ms. A 1P flap sinusoid shows the rotor's dynamic inflow raising the gain 29% above the steady slope and cancelling the 2D Theodorsen lag. | Rotor CFD (team capstone) |
| [**Euler & Navier–Stokes Solver: Shock Tubes & Blunt Bodies**](https://github.com/badrelsayedNYU/shock-tube-solver) · [Shock Tube Lab](https://badrelsayednyu.github.io/shock-tube-solver/) · [1D studies](https://badrelsayednyu.github.io/shock-tube-solver/studies.html) | Compares Rusanov, Roe, and HLLC fluxes with MUSCL limiters against the exact 1D Riemann solution. A 2D cylinder extension matches the exact pitot stagnation pressure within 0.2% and sits 1–8% above Billig’s standoff correlation (Mach 2–6), and demonstrates HLLC’s carbuncle instability at Mach 6. A laminar Navier–Stokes extension computes Mach 4 flow past a cylinder: drag and shock standoff agree with ANSYS Fluent within 1% on the same mesh. Order of accuracy is verified with manufactured solutions. | High-speed CFD |
| [**Liquid Rocket Engine Design Tool**](https://github.com/badrelsayedNYU/rocket-engine-design) · [Engine Design app](https://rocket-engine-design.streamlit.app/) | Designs a liquid bipropellant engine from top-level requirements: NASA CEA thermochemistry, isentropic nozzle theory, a Rao bell contour, divergence and efficiency losses, and Bartz heat flux with a regenerative-cooling capacity check. Validated against sourced RS-25 and RL10B-2 data: delivered vacuum Isp is within 2.7% and 1.7%, and ideal shifting-equilibrium Isp lies above both, as it must. The Merlin 1D is included as an illustrative gas-generator case. The app sizes an engine, plots its contour and heat flux, and compares it to real engines. 191 automated tests. | Propulsion system design |
| [**Cislunar Periodic Orbits & Manifolds**](https://github.com/badrelsayedNYU/cislunar-orbits) · [Orbit viewer](https://badrelsayednyu.github.io/cislunar-orbits/) | Computes Earth–Moon periodic orbits in the circular restricted three-body problem: 1,384 L1/L2 Lyapunov and halo orbits from differential correction and pseudo-arclength continuation, the 9:2 near-rectilinear halo orbit (NRHO) planned for the Gateway, and stable/unstable manifolds, including an L1-to-L2 heteroclinic connection. Validated against NASA JPL’s periodic-orbit catalog: periods match to 3.7e-12 across 360 catalog orbits. The 9:2 NRHO’s perilune shifts by 313 km (2,936 vs. 3,249 km) depending only on the unit convention used to define the model. 54 automated tests. | Astrodynamics |
| [**Reentry Heating & TPS Thermal Model**](https://github.com/badrelsayedNYU/reentry-tps) · [Heat Shield Sizer](https://badrelsayednyu.github.io/reentry-tps/) | Sizes a capsule heat shield from an entry trajectory, Sutton–Graves heating, and multi-layer conduction. For the baseline entry, 7.03 cm of LI-900 meets the bondline limit but exceeds the tile’s surface limit; FRCI-12 is the lightest of the three tiles studied that stays within both limits. The browser app re-sizes the shield, compares materials, plots temperature through the wall, and runs parameter studies. | Aerothermodynamics |
| [**Vortex Panel Method Airfoil Solver**](https://github.com/badrelsayedNYU/vortex-panel-solver) · [Airfoil app](https://vortex-panel-solver.streamlit.app/) | Linear-strength vortex panel solver for 2D airfoils with Kármán–Tsien critical-Mach analysis and an interactive airfoil analysis app, validated against an exact Kármán–Trefftz solution (lift within 0.03%), thin-airfoil theory, and XFOIL (lift within 0.2%). The app includes streamlines, pressure fields, panel convergence and validation comparisons. | Computational aerodynamics |

Course tools: [Concorde flight mechanics](https://github.com/badrelsayedNYU/concorde-flight-mechanics) (team project, AE 4653), [Truss FEM Stepper](https://badrelsayednyu.github.io/truss-fem/) and [FrameLab beam and frame FEM stepper](https://badrelsayednyu.github.io/beam-frame-fem/) (ME-UY 4214).

Hardware builds: [Level 1 high-power rocket](https://github.com/badrelsayedNYU/l1-rocket) · [3D-printed 5-inch quadcopter frame](https://github.com/badrelsayedNYU/printed-5in-quad) (in progress).

## Tools

Python (NumPy, SciPy, Matplotlib) · ANSYS Fluent (PyFluent) · XFOIL · MATLAB/Simulink · C++ · SolidWorks · CATIA · Git
