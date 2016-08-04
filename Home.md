Welcome to the Toolchain wiki!


Scanning rig
========
Photo turntable with Arduino controller: http://photopizza.org/

Analog to Digital
========

## SFM (Structure From Motion) Photogrammetry

1. OpenMVS: open Multi-View Stereo reconstruction library
1. OpenMVG:
1. ORB-SLAM: keyframe and feature-based Monocular SLAM
1. VisualSFM (FLOSS)
1. LSD-SLAM: Large-Scale Direct Monocular SLAM (FLOSS) http://vision.in.tum.de/research/vslam/lsdslam
1. Agisoft PhotoScan (proprietary, local)
1. Autodesk 123D, Autodesk Memento (proprietary, one-click-cloud-based)

## Point Cloud -> Mesh -> Isolated Bodies/Solids

FLOSS:

1. Blender
1. Meshlab

Proprietary:

1. Meshmixer
1. Memento
1. MODO: full 3d suite with good mesh tools
1. Maya
1. Cinema4D
1. ...

## Separate all the teeth with ease. No force please.

How to isolate a single tooth to make it easy to manipulate? The local contrast in the point cloud is fairly good, the transition from tooth enamel to flesh is a dent in the model with a change from convex to concave surface. Machine learning would be great as the parameters differ from model to model and are not trivial.