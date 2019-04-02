### Semantic Segmentation Instructions:

We seek to identify four regions in our dataset consisting of slices of biological tissue:
 - **Nucleus** (*blue*) characterized by oval shaped enclosed regions with a distinctive texture
 - **Microvilli** (*purple*) Hairlike in appearance, always occuring on the outside of the tissue samples
 - **Goblet** (*yellow*) Region consisting of circular cells. Located close to microvilli. Please label boundary of this region.
 - **Basement** (*orange*) Region where features are oriented perpendicular to the longest axis of the nucleii. Border of basement region is characterized by a faint white trail

## A well-classified image:
![A well classified sample](https://github.com/aduenner/ImageSegmentation/blob/master/Training/labeled_categories.png)


## A poorly-segmented image:

![A poorly-segmented sample](https://github.com/aduenner/ImageSegmentation/blob/master/Training/BadExamples4.png)

## An unsegmented sample:
![Unsgemented sample](https://github.com/aduenner/ImageSegmentation/blob/master/Training/sem004.png)