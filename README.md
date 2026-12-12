# The Static Spin Illusion

This project introduces a novel method for transforming static two-dimensional images into captivating three-dimensional spinning motion illusions. By leveraging phase-shifted filters and AI-generated depth maps, we can create the perception of depth and movement in a static image.

This work has also been awarded first prize worldwide in the ”Illusion of the year” competition 2024 hosted
yearly by the Neural Correlate Society. The posting can be found here: https://illusionoftheyear.com/cat/top-10-finalists/2024/.

We published a research paper to explain the illusion and the methods to generate the effect in the Journal of Illusions https://journalofillusion.net/index.php/joi/article/view/13468

---

## Getting Started

The implementation is available as a Google Colab notebook. You can run the code and experiment with your own images here:

[**Static Spin Illusion Colab Notebook**](https://colab.research.google.com/drive/14vJOBuuu4xQWB9xKOuX6usLK859a9ksG?usp=sharing)

---

## How it Works

The core of this technique is the combination of several image processing and computer vision concepts:

1.  **Image Pre-processing**: The input image is rotated to a horizontal orientation and converted to grayscale to focus on luminance-based edge structures.
2.  **Depth Map Generation**: A zero-shot depth estimator, **Marigold**, is used to create an initial depth map. This map is then enhanced to improve the representation of near-field depth variations.
3.  **Quadrature Filter Implementation**: We use a pair of oriented quadrature filters—a second derivative Gaussian filter ($G_2$) and its Hilbert transform ($H_2$)—to isolate and manipulate the edges in the image. To prevent aliasing, a Sobel filter is applied before the Hilbert transformation.
4.  **Phase Modulation and Motion Synthesis**: The final illusion is created by temporally varying the phase of the filtered images. The perceived speed and direction of the spinning motion are dynamically altered for each pixel based on its depth value, which creates a compelling three-dimensional effect.

---

## Demonstration

Check out the video below to see the static spin illusion in action:

[http://www.youtube.com/watch?v=SPNykV3BV8E](http://www.youtube.com/watch?v=SPNykV3BV8E)

---
## Citation

If you use this code in a scientific context, please cite our publication

```bibtex
@article{Qadir_Egger_2026,
title={The static spin illusion},
volume={6},
url={https://journalofillusion.net/index.php/joi/article/view/13468},
DOI={10.47691/joi.v6.13468},
journal={Journal of Illusion},
author={Qadir , Saleeta and Egger , Bernhard},
year={2026},
month={Nov.}
}
```

