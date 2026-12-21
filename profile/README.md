# Vectigen

Causal inference + simulation for (exo)planetary science

**What can we learn about a distant world from the light we collect?**

A spectrum can change because of clouds in an atmosphere, light from an unseen companion, or a shift in the instrument’s response. We compare paired simulations of the same source under different observing conditions and modelling assumptions. Because we know what went into each simulated world, we can measure how far each change pushes our estimates of temperature and composition from the truth.

### [STAREL](https://github.com/Vectigen/starel)

The [Stellar and Atmospheric Retrieval Evaluation Library](https://starel.readthedocs.io/en/latest/) tests how reliably we can infer temperature and composition from spectra.

Two experiments illustrate why we test both the model and the observation.

- **Can a steadier estimate be less accurate?** In [simulated exoplanet spectra](https://github.com/Vectigen/starel/tree/main/examples/opacity_pairs), opacity and noise changed together. A model trained to give consistent answers across paired spectra shifted its carbon-to-oxygen estimate 22.7% less on average than a model trained on the pooled data. Its error increased in all four held-out groups.
- **Is a second view worth the photons?** In a [simulation of unresolved brown dwarf pairs](https://github.com/Vectigen/starel/blob/main/RESEARCH.md), rotating the field between exposures improved temperature estimates when the pair’s direction was known and the optics stayed stable. A change in the instrument’s response made single objects look like pairs.

### Research programme

[Noether Labs](https://github.com/noetherlabs) studies how to calibrate and control optical systems with limited light. Vectigen asks which measurements would most improve what we can infer about the source.

We plan to pursue three questions.

1. **Atmospheric composition.** Which molecular signatures survive changes in cloud physics, opacity data and contamination from nearby sources?
2. **Observing strategy.** Given a fixed photon budget, when should we repeat an exposure, change the viewing geometry or spend photons on calibration?
3. **Tests on the sky.** Can we predict when a retrieval will fail on real observations? We aim to start with known binaries, hiding the resolved measurements until we have estimated each component’s temperature from their combined light.

[Compare model predictions](https://github.com/Vectigen/starel/tree/main/examples/comparison) · [Reproduce the observing experiments](https://github.com/Vectigen/starel/blob/main/RESEARCH.md#reproduce-the-experiments)
