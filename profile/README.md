<p align="center">
  <a href="https://github.com/Vectigen/starel">
    <img src="https://raw.githubusercontent.com/Vectigen/.github/c5b789f4738ecdc32a490fdce5cf47005f55c60b/assets/vectigen.png" alt="Vectigen" width="100%">
  </a>
</p>

<p align="center"><strong>Causal inference and simulation for exoplanet science.</strong></p>

<p align="center">
  <a href="https://github.com/Vectigen/starel">STAREL</a> &nbsp;·&nbsp;
  <a href="https://starel.readthedocs.io/en/latest/">Documentation</a> &nbsp;·&nbsp;
  <a href="https://github.com/Vectigen/starel/blob/main/RESEARCH.md">Research&nbsp;report</a> &nbsp;·&nbsp;
  <a href="https://pypi.org/project/starel/">PyPI</a>
</p>

**What can we learn about a distant world from the light we collect?**

A cool companion hidden in the glare of a star can change the temperature we infer from its spectrum. At Vectigen, we simulate the same source twice, change what reaches the detector and track which conclusions survive.

## [STAREL](https://github.com/Vectigen/starel)

The [Stellar and Atmospheric Retrieval Evaluation Library](https://starel.readthedocs.io/en/latest/) is a Python toolkit for testing how reliably we can infer temperature and composition from spectra.

```bash
pip install starel
```

### Three experiments to explore

**When does a second view help?** In simulations of unresolved brown dwarfs, rotating the field reduced mean temperature error from **64.0 to 46.7 K** for the same photon budget. We knew the direction of the pair and held the optics stable. When the receiver’s response changed between views, the method flagged 1,112 of 1,152 single sources as pairs. [Explore field rotation](https://github.com/Vectigen/starel#field-rotation)

**Can a steadier estimate be less accurate?** We changed opacity and noise together in simulated exoplanet spectra. Paired training reduced the average change in the inferred carbon-to-oxygen ratio by **22.7%** compared with pooled training. Error rose in all four held-out groups. [Inspect the paired spectra](https://github.com/Vectigen/starel/tree/main/examples/opacity_pairs)

**Do the same trials succeed?** Adding a companion took one method from 914 successful temperature intervals to 913. Matching the same 1,152 simulated trials revealed **128 losses and 127 gains**. [Recount the trials with Second Look](https://github.com/Vectigen/starel/tree/main/examples/second_look)

## Research programme

We want to know which molecular signatures survive changes in cloud physics, how to split a fixed photon budget between observation and calibration, and when a retrieval will fail on the sky. Our proposed test uses known binaries. We would estimate each component’s temperature from their combined light, then unblind the resolved measurements.

[Noether Labs](https://github.com/noetherlabs) studies how to calibrate and control the optics. Vectigen studies what those measurements let us infer about the source.

[Compare predictions](https://github.com/Vectigen/starel#quick-start) · [Reproduce the observing experiments](https://github.com/Vectigen/starel/blob/main/RESEARCH.md#reproduce-the-experiments)
