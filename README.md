# Computer-Vision-Emotion-Detector
Analyzing images, processing face features to determine which features can predict the emotional state of a person.

Within each image in the dataset used, the individuals are expressing some form of emotion. The dataset contains annotations that indicates the image's valence - telling if it's positive or negative. 

Python's Py-feat detector library is used in analyzing the images within the dataset. I create a visualization of each image consising of face bounding boxes and the expressed emotion as detected by the Py-feat library.

Py-feat produces AU activations for each face detected within the images. 

For each valence for each image, and each AU activation, the mean value is calculated.

Deductions:

The Py-feat detector can sometimes make some misclassifications in its predictions when faces within the images are have low clarity in intensity. Thus blurred faces can sometimes predict a 'neutral' face when the features are not clearly defined within the image.

Libraries used: Python, Py-feat, Pandas, OpenCV, ImageIO
