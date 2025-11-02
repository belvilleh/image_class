# Image Classification Project - DATA5100

> This notebook contains code training ResNet34 to recognize images of cats and dogs and to identify the time displayed on an analog clock.

---

## Project Overview

Image datasets of pets and analog clocks were used to train FastAI's ResNet34 to predict and classify images.

- **Objective:** Train an existing neural network (ResNet34) to classify various images
- **Domain:** Image Classification
- **Key Techniques:** Used OpenCV to convert images to grayscale and search for straight lines to remove clocks without hands

---

## Project Structure

```
├── Data_Classification.ipynb  # Jupyter Notebook containing python scripts
└── README.md                  # Project documentation
```

---

## Data

- **Source:** [Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/)
-   [Kaggle](https://www.kaggle.com/datasets/gpiosenka/time-image-datasetclassification/data)
- **Description:** Images of cats and dogs, images of analog clock faces
- **License:** N/A

---

## Analysis

Data_Classification notebook should be executed in order.

---

## Results

Training the model over 8 epochs significantly increased predicition confidence and reduced error rate. The final model was able to predict times on an analog clock with a 0.6% error rate and a 2.3% valid loss rate.

---

## Authors

- Hannah Belville - [@belvilleh](https://github.com/belvilleh)

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

- Tools/libraries used:
        fastAI
        fastCORE
        matplotlib.pyplot
        seaborn
        cv2
        random
- Tutorials or papers referenced
        Data processing instructions from Dr. Fischer via Canvas
- Inspiration or collaborators
        Self completed

