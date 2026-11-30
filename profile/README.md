<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mussel-watch/.github/main/profile/lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/mussel-watch/.github/main/profile/lockup-light.svg" alt="Mussel Watch" width="520">
  </picture>
</p>

**Automated larvae and HAB (harmful algal bloom) monitoring to improve yield reliability and food safety in Swedish mussel farming**

Swedish blue mussel farmers face two problems. The first is timing: spat collector ropes are put out by calendar and experience, but only larvae at the *pediveliger* stage can settle. The second is warning: weekly toxin monitoring often finds harmful algae (e.g. *Dinophysis*, *Alexandrium*, *Pseudo-nitzschia*) too late to save the harvest window.

This project puts open, 3D-printed microscopes ([PlanktoScope](https://github.com/fairscope/PlanktoScope), [OpenFlexure](https://openflexure.org/)) at a working mussel farm. AI classifiers count larvae and harmful algae in the images, and the results feed a web service with two signals for farmers: *deploy ropes now* and *harvest soon / closure risk*.

The project runs from December 2026 to November 2029. Hardware files, code, model weights and annotated images are released openly.

## Partners

- [SMHI](https://www.smhi.se/), Swedish Meteorological and Hydrological Institute (coordinator)
- [University of Gothenburg](https://www.gu.se/en), Department of Marine Sciences
- [PKI Utveckling AB](https://pkiw.github.io/)
- [Scanfjord Mollösund AB](https://www.scanfjord.se/) (operational testbed)

## Related tools

- [ClassiPyR](https://github.com/EuropeanIFCBGroup/ClassiPyR): image annotation and classification review
- [iRfcb](https://github.com/EuropeanIFCBGroup/iRfcb): R tools for Imaging FlowCytobot data
- [ifcb-pytorch-classify](https://github.com/nodc-sweden/ifcb-pytorch-classify): CNN training and classification for plankton images

Data are delivered to the Swedish national archive [SHARK](https://shark.smhi.se/) and from there to international databases.

## Funding

This work was funded by Formas – a Swedish Research Council for Sustainable Development (grant 2026-01214).
