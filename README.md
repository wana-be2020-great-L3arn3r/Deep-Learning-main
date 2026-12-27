# Deep Learning Notebooks

A collection of hands-on deep learning notebooks covering neural networks, CNNs, sequence models, transfer learning, and Hugging Face Transformers. They were built while learning and experimenting in Jupyter and Google Colab, and some include saved outputs from earlier runs.

> These are learning exercises, not production-ready or benchmarked implementations.

## Notebook index

### Neural network fundamentals
| Notebook | Topic |
|---|---|
| `Neural Network Ex1.ipynb` | Basic neural network example with NumPy |
| `Neural Network Ex 2 Iris.ipynb` | Neural network classifier on the Iris dataset |

### Convolutional neural networks
| Notebook | Topic |
|---|---|
| `CNN Ex1.ipynb` | TensorFlow/Keras CNN basics |
| `CNN Ex2.ipynb` | CNN image classification walkthrough |

### Sequence models & time series
| Notebook | Topic |
|---|---|
| `LSTM Ex 1.ipynb` | LSTM network with TensorFlow/Keras |
| `GRU.ipynb` | GRU network with TensorFlow/Keras |
| `Time Series-Stock Predictions.ipynb` | LSTM time-series forecasting on stock data |

### Transfer learning & fine-tuning
| Notebook | Topic |
|---|---|
| `Transfer Learning EX1.ipynb` | Transfer learning with TensorFlow/Keras |
| `Transfer Learning EX 2.ipynb` | Transfer learning exercise |
| `Fine Tuning.ipynb` | Fine-tuning a Hugging Face model with `datasets` |
| `Fine Tuning Ex.ipynb` | Fine-tuning exercise with Hugging Face `datasets` |

### Hugging Face & Transformers
| Notebook | Topic |
|---|---|
| `Hugging Face Example.ipynb` | Loading pre-trained models and running inference with `transformers` pipelines |
| `Hugging Face Activity.ipynb` | Transformers pipeline activity |
| `Hugging Face Activity 2.ipynb` | Transformers pipeline activity (part 2) |
| `GPT-Hugging Face Ex2.ipynb` | GPT-style text generation with `transformers` |

## Running the notebooks

Use Jupyter Notebook/JupyterLab or open them in Google Colab:

```bash
pip install jupyter
jupyter notebook
```

Main libraries used across the notebooks: `tensorflow`, `transformers`, `datasets`, `peft`, `scikit-learn`, `numpy`, `pandas`, `matplotlib`, and `visualkeras`.

- A few notebooks use Colab-specific helpers (`google.colab`) or download models/datasets from the Hugging Face Hub, so they need an internet connection.
- Training cells run much faster on a GPU; saved outputs are included in several notebooks for reference.

## License

No license is currently specified for these practice notebooks.
