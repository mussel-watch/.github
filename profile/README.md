<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mussel-watch/.github/main/profile/lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/mussel-watch/.github/main/profile/lockup-light.svg" alt="Mussel Watch" width="520">
  </picture>
</p>

**Automated larvae and HAB (harmful algal bloom) monitoring to improve yield reliability and food safety in Swedish mussel farming**

Swedish blue mussel farmers face two problems. The first is timing: spat collector ropes are put out by calendar and experience, but only larvae at the *pediveliger* stage can settle. The second is warning: weekly toxin monitoring often finds harmful algae (*Dinophysis*, *Alexandrium*, *Pseudo-nitzschia*) too late to save the harvest window.

This project puts open, 3D-printed microscopes ([PlanktoScope](https://github.com/fairscope/PlanktoScope), [OpenFlexure](https://openflexure.org/)) at a working mussel farm. AI classifiers count larvae and harmful algae in the images, and the results feed **PEARL** (*Phytoplankton Early-warning And Recruitment-of-Larvae*), a web service with two signals for farmers: *deploy ropes now* and *harvest soon / closure risk*.

The project runs from December 2026 to November 2029. Hardware files, code, model weights and annotated images are released openly.

## Work packages

| WP | Topic | Lead |
|---|---|---|
| 1 | Hardware development and field deployment | PKI Utveckling AB |
| 2 | Image data and AI models | SMHI |
| 3 | Data-driven spat deployment under fouling pressure | University of Gothenburg |
| 4 | Harmful algal bloom early warning | SMHI |
| 5 | PEARL platform and open release | SMHI |

## Partners

- [SMHI](https://www.smhi.se/), Swedish Meteorological and Hydrological Institute (coordinator)
- [University of Gothenburg](https://www.gu.se/en), Department of Marine Sciences
- PKI Utveckling AB
- Scanfjord Mollösund AB (operational testbed)

## Related tools

- [ClassiPyR](https://github.com/EuropeanIFCBGroup/ClassiPyR): image annotation and classification review
- [iRfcb](https://github.com/EuropeanIFCBGroup/iRfcb): R tools for Imaging FlowCytobot data
- [ifcb-pytorch-classify](https://github.com/nodc-sweden/ifcb-pytorch-classify): CNN training and classification for plankton images

Data are delivered to the Swedish national archive [SHARK](https://shark.smhi.se/) and from there to international databases.

## Funding

This work was funded by Formas – a Swedish Research Council for Sustainable Development (grant 2026-01214).

<sub>På svenska: *Automatiserad övervakning av larver och skadliga alger för förbättrad produktionspålitlighet och livsmedelssäkerhet i svensk musselodling.* Finansierat av Formas – Ett forskningsråd för hållbar utveckling.</sub>
