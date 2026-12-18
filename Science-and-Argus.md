[Home](Home) · [Getting Started](Getting-Started) · [Development and Community](Development-and-Community)

![Argus architecture](https://github.com/Voyeger12/gaia-scanner/raw/main/docs/bilder/argus_architektur.webp)

## Scientific workflow / Wissenschaftliche Methodik

Gaia Scanner joins astrometric and photometric measurements from Gaia DR4, 2MASS and AllWISE, and makes them available for statistical analysis and 3D exploration. The local sample extends to 250 pc under the documented parallax-quality selection. Selection effects, missing data and cross-match contamination matter.

### Four statistical detectors

| Detector | What it examines |
|---|---|
| Infrared excess | Colours inconsistent with the reference population |
| Astrometric companions | Astrometric fit quality and orbital solutions |
| High velocity | Unusually large space or transverse velocities |
| HR diagram outliers | Rare locations or underluminosity in the colour–magnitude diagram |

### Argus 1.0

The self-supervised transformer ensemble models conditional measurement distributions. It uses masked features, Fourier embeddings, attention pooling, a four-layer encoder and Gaussian mixture density heads. Grouped training and out-of-fold pairs exclude shared infrared-source relatives from opposing splits. Five score views include rarity in the latent representation; the classical detectors remain complementary.

| Reported evaluation | Argus 1.0 |
|---|---:|
| Nine synthetic tasks (255,546 held-out stars) | 64.9% mean recall; gradient boosting 41.3% |
| Four-question catalogue reporting rate in the holdout | 0.385% |
| Selected real dust-disc references (47) | ROC-AUC 0.975 |
| Separate rare-star confirmation (90 CVs) | ROC-AUC 0.909 |

The synthetic benchmark is not a real-sky discovery rate. Dust references are selected using measured infrared excess; recall on weak signals and fast stars remains limited. The original software scoring discrepancy and brightness shortcut are documented; excluding the three dimming tasks gives 60.4% recall versus 42.7% for gradient boosting. A high score is not a probability of a physical cause. See the model card for uncertainty intervals, scope and caveats.

### Evidence and reproducibility

- [Model card](https://github.com/Voyeger12/gaia-scanner/blob/main/argus/MODELLKARTE.md) · [English model card](https://github.com/Voyeger12/gaia-scanner/blob/main/argus/MODELLKARTE.en.md)
- [Evaluation protocol](https://github.com/Voyeger12/gaia-scanner/blob/main/argus/PRUEFPLAN.md) · [Experiments and ablations](https://github.com/Voyeger12/gaia-scanner/blob/main/argus/README.md)
- [Frozen code](https://github.com/Voyeger12/gaia-scanner/tree/argus-1.0-eingefroren) · [Published model release](https://github.com/Voyeger12/gaia-scanner/releases/tag/argus-1.0)
- [Detector methodology and references](https://github.com/Voyeger12/gaia-scanner/blob/main/README.md#methodik-der-detektoren) · [Technical documentation](https://github.com/Voyeger12/gaia-scanner/blob/main/docs/technik.md)

**Deutsch:** Auffälligkeit, physikalische Ursache und bestätigte Entdeckung sind verschiedene Dinge. Hinweise und Gegenbeispiele sind im [Diskussionsforum](https://github.com/Voyeger12/gaia-scanner/discussions) willkommen.