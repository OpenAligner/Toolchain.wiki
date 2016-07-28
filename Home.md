Welcome to the Toolchain wiki!


Scanning rig
========
Photo turntable with Arduino controller: http://photopizza.org/

Analog to Digital
========

## SFM (Structure From Motion) Photogrammetry

OpenMVS: open Multi-View Stereo reconstruction library
OpenMVG:
ORB-SLAM: keyframe and feature-based Monocular SLAM
VisualSFM (FLOSS)
LSD-SLAM: Large-Scale Direct Monocular SLAM (FLOSS) http://vision.in.tum.de/research/vslam/lsdslam
Agisoft PhotoScan (proprietary, local)
Autodesk 123D, Autodesk Memento (proprietary, one-click-cloud-based)

## Point Cloud -> Mesh -> Isolated Bodies/Solids

FLOSS:
Blender

Proprietary:

Meshmixer
Memento
MODO: full 3d suite with good mesh tools
Maya
Cinema4D
...

## Separate all the teeth with ease. No force please.

How to isolate a single tooth to make it easy to manipulate? The local contrast in the point cloud is fairly good, the transition from tooth enamel to flesh is a dent in the model with a change from convex to concave surface. Machine learning would be great as the parameters differ from model to model and are not trivial.