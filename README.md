# Crop detection based on auto-decoder 

> [!NOTE]
> This `README.md` is written in 2026 after briefly reading the source code.

Master research project in 2020 with Colin Prieur and Mathias Réus students and Paul Vandame and Jocelyn Chanussot as supervisors.

An auto-decoder is train to predict the content of a hyperspectral pixel within dozens of days. Prediction should be fine for most of the pixels expect the pixel that has been cropped. The [notebook](./traitement.ipynb) trains a small autoencoder with L2 loss. The data are Sentinel1 data with important preprocessing made to remove clouds.

This approach and this code base have several limitations:

- Does not follow any correct coding practices.
- notebook has not been replicated and only outputs are preserved
- Lack of any image processing in order to understand the basic Sentinel images better
- inputs are not normalized (sic)
- data is not publicly available, you can email me and I can share them.
