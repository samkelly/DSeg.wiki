# DSeg: Invariant Superpixel Features for Object Detection & Localization
by Sam Kelly

## Introducing DSeg

DSeg is a novel superpixel-based feature designed to be useful in semantic
segmentation, object detection, and pose-estimation/localization tasks. DSeg
extracts the shape and color of object-positive and object-negative
superpixels, and encodes this information in a compact feature vector.

While this project is only in its infancy, DSeg has already shown promising
results on superpixel-wise object detection (is superpixel A part of an instance
of object class B?). Below we derive, through demonstration, the basic form of
DSeg, present preliminary experimental results, and discuss future work,
additional enhancements, and alternate formulations that could help DSeg *make
feature extraction great again!*

## Motivation

Many who work or dabble in computer vision have noticed the intrinsic, deep coupling
between image *segmentation* and higher-level tasks, such as detection, classification,
localization, or more generally, whole-image *understanding*. The interdependence
between these crucial computer vision tasks and segmentation is undeniable, and often
frustrating. A chicken-and-egg scenario quickly arises:

> How can you properly find the outline of an object without knowing what it is?

> On the other hand, how can you begin to understand the context and identity of
an object, before determining its extents?

### Superpixel Segmentation

One "neat trick" that partially alleviates this issue is the superpixel segmentation
algorithm. Superpixels arise from a clever, *over*-segmentation of the original image.
Once the superpixel algorithm has been run, virtually all major and most minor edges
and boundaries in the image will fall on some boundary or another between two
superpixels. This fact exposes an intriguing trade-off: after running the superpixel
algorithm, we can rest assured that virtually all edges and boundaries of interest
have been found *somewhere* encoded in our superpixels. That said, we unfortunately
*also* have to deal with a large number of minor or imagined edges that are also
included in the superpixel segmentation.

### Properties of Superpixels

Superpixels are extremely powerful because they often fall on important boundaries
within the image, and tend to take on abnormal or unique shapes when they contain
salient object features. For example, in the superpixel segmentation of the below
aircraft carrier, notice that the most salient object features (the radar array,
anchor, and railing of the carrier) are almost perfectly segmented by highly
unique superpixels.

![](https://storage.googleapis.com/durosoft-shared/delvr/contours_235.png)
*A superpixel segmented aircraft carrier. Salient features are made obvious by the superpixels.*

From this example, several intuitions arise:
* In general, superpixels tend to hug salient features and edges in the image
* "Weird" superpixels that differ greatly from the standard hexagonal (or rectangular)
  shape are more likely to segment points of interest
* "Boring" superpixels are part of something larger than themselves, and can often
  be combined with adjacent superpixels

### Advantages of Synthetic Data

When writing object detectors, it helps to have images that fully describe the full
range of possible poses of the object in question. With real-world images, this is
seldom possible, however the advent of readily available, high quality 3D models,
and the maturity of modern 3D rendering pipelines has created ample opportunity to
use synthetic renderings of 3D models to generate training data that:

* Covers the full range of poses of the object in question, with the ability to render
  arbitrary poses on the fly
* Can be tuned to vary scale, rotation, translation, lighting settings, and even occlusion
* *Already segmented* (at every possible pose) without the need for human labeling
* Easy to generate, no humans required once a 3D model is made
* Fast to render -- much faster than manually taking pictures

![Hamina Missile Boat](http://i.imgur.com/xryMdTz.jpg?1)
*3D rendering of a Hamina-class missile boat, one of the models used to train DSeg*


## DSeg Feature Extraction

In this section we outline the details of the DSeg feature extraction pipeline and comment
on the major design decisions and possible future work and/or alterations.

### DSeg: Step 1

asdjfalk asjdflak jlk asdf