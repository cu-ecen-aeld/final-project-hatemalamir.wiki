# Overview

This page provide's an overview of Hatem's contribution to the AESD Final Project.

# Video Outline
See [Image Streaming with Raspberry Pi](https://youtu.be/mgXkn2M6-fM)

The video demonstrates:
* Connection to target, Raspberry Pi.
* Verifying target environment.
* Watching application logs.
* Streaming text and images through socket server.
* Overview of development environment.

## Challenges
My most difficult challenge when implementing this project were:
* Porting existing code into Yocto.
* Working with kernel's low level APIs, V4L2.
* Partial builds of application components.
* Synchronizing development, build, and target environments, including networking challenges.

## Lessons Learned
The most important topics I learned from this project were:
* Yocto environment and basic setup.
* How to connect and quickly test a camera module on a Linux environment.
* Kernel's low-level facilities for capturing images.