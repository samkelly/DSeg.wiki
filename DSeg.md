# DSeg: Invariant Superpixel Features for Object Detection
by Sam Kelly

## Introducing DSeg

DSeg is a novel superpixel-based feature designed to be useful in semantic
segmentation, object detection, and pose-estimation/localization tasks. DSeg
extracts the shape and color of object-positive and object-negative
superpixels, and encodes this information in a compact feature vector.

While this project is only in its infancy, DSeg has already should promising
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

### Superpixels

One "neat trick" that partially alleviates this issue is the superpixel segmentation
algorithm. Superpixels arise from a clever, *over*-segmentation of the original image.
Once the superpixel algorithm has been run, virtually all major and most minor edges
and boundaries in the image will fall on some boundary or another between two
superpixels. This fact exposes an intriguing trade-off: after running the superpixel
algorithm, we can rest assured that virtually all edges and boundaries of interest
have been found *somewhere* encoded in our superpixels. That said, we unfortunately
*also* have to deal with a large number of inconsequential or non-existent
boundaries and edges.