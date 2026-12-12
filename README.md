# music-source-separation-subband-eval

Compare Open-Unmix (`umxl`) and Demucs v4 (`htdemucs`) on the 50 test tracks of MUSDB18. The notebooks compute SDR, SIR, and SAR per track for vocals, drums, bass, and other instruments.

## Notebooks

| Notebook | Evaluation | Output |
| --- | --- | --- |
| [`avaliacao_global_fullband.ipynb`](avaliacao_global_fullband.ipynb) | Full-band evaluation of the unfiltered signals | `backup_resultados_global.json` |
| [`execucao_colab_tcc_bss.ipynb`](execucao_colab_tcc_bss.ipynb) | Low (20–250 Hz), mid (250–4,000 Hz), and high (4,000–20,000 Hz) bands | `backup_resultados_tcc.json` |

## Run on Google Colab

1. Place the standard MUSDB18 dataset in Google Drive with the test tracks under `musdb18/test/`.
2. Open either notebook in Colab, select a GPU runtime, and set `DIR_PROJETO_DRIVE` to the Drive folder containing `musdb18/`.
3. Run the cells in order. The notebook installs its dependencies and saves a JSON checkpoint to the same Drive folder.

The notebooks run inference independently. The subband notebook applies the same Butterworth filters to the estimated and reference signals before computing the metrics.
