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
frustrating. A chicken-and-egg scenario quickly arises: How can you properly find the
outline of an object without knowing what it is? How too can you begin to understand
the context and identity of said object, before determining its extents?