# Cortical Prosthetic Vision Simulator

A computational project exploring how images can be transformed into simplified phosphene representations using a cortical visual prosthesis simulation framework.

## Project Overview

Visual cortical prostheses aim to restore aspects of visual perception by electrically stimulating regions of the visual cortex. Rather than directly restoring natural vision, stimulation can produce perceived points of light known as *phosphenes*.

This project explores the computational process of translating visual images into simulated phosphene representations using [DynaPhos](https://github.com/neuralcodinglab/dynaphos/).

The goal is to build an image-to-phosphene simulation pipeline and visualize how image preprocessing and stimulation parameters influence the resulting representations.

## Computational Pipeline

The project follows four main stages:

1. **Image Input:** Load a visual image into the simulation pipeline.
2. **Image Preprocessing:** Apply image-processing techniques to extract and simplify visual information.
3. **Stimulation Generation:** Translate image information into stimulation inputs and generate phosphene coordinates.
4. **Phosphene Simulation:** Use DynaPhos to simulate the resulting phosphene representations.

## Technologies

- Python
- DynaPhos
- NumPy
- OpenCV
- Matplotlib
- PyTorch

## Results

### Image Preprocessing Comparison

![Image preprocessing comparison](outputs/preprocessing_comparison.png)

Comparison of image representations following preprocessing.

### Phosphene Simulation Comparison

![Phosphene comparison](outputs/phosphene_comparison.png)

Four simulated phosphene representations generated using the DynaPhos framework.

## Installation and Reproduction

### Requirements

- Python 3.9+
- DynaPhos
- Jupyter Notebook or VS Code with Jupyter support

### Setup

Install the required packages:

```bash
pip install dynaphos numpy opencv-python matplotlib torch pyyaml
```

Clone this project and open `cortical_vision_simulator.ipynb` in Jupyter Notebook or VS Code.

The notebook uses the configuration file at `config/params.yaml`. Make sure the notebook's working directory is set to the project root before running it, and update any relative paths accordingly.

Run the notebook sequentially from beginning to end to reproduce the simulations and visual outputs.

## Limitations

This project is a computational exploration of cortical prosthetic vision.

The generated phosphene representations are simulations and should not be interpreted as accurate predictions of an individual's subjective visual experience.

The project does not constitute a functioning visual prosthesis or a clinically validated model of restored vision.

## Acknowledgments and References

This project uses DynaPhos:

van der Grinten, M., et al. (2024). *Towards biologically plausible phosphene simulation for the differentiable optimization of visual cortical prostheses.* eLife, 13, e85812.

[https://doi.org/10.7554/eLife.85812](https://doi.org/10.7554/eLife.85812)

Original DynaPhos repository: [https://github.com/neuralcodinglab/dynaphos/](https://github.com/neuralcodinglab/dynaphos/)
